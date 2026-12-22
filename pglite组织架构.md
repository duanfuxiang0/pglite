## PGlite 组织架构分析

### 整体架构概述

PGlite 是一个将 PostgreSQL 17.5 编译成 WebAssembly (WASM) 的项目，使 PostgreSQL 能够在浏览器和 Node.js 环境中运行。项目分为两个主要部分：

```
pglite/
├── postgres-pglite/          # PostgreSQL 源码 + pglite 修改（C/C++）
│   ├── src/                  # PostgreSQL 17.5 核心源码（2367个 C/H 文件）
│   ├── pglite/               # pglite 特定扩展和配置
│   ├── pglite-wasm/          # pglite WASM 包装层（核心修改）
│   └── contrib/              # PostgreSQL 标准扩展
│
└── packages/
    └── pglite/               # TypeScript/JavaScript 接口层
        ├── src/              # TypeScript 源码
        ├── release/          # 编译好的 WASM 文件
        └── dist/             # 构建输出（ES + CJS）
```
---

### 1. PostgreSQL 源码修改部分 (`postgres-pglite/`)

#### 1.1 核心修改：`pglite-wasm/` 目录

这是 pglite 对 PostgreSQL 的主要修改，包含：

**关键文件：**

- **`pg_main.c`** - pglite 的主入口点
  - 定义全局状态（PGDATA、PGUSER 等）
  - 实现 initdb 和 backend 启动逻辑
  - 使用 `__attribute__((export_name()))` 导出函数给 WASM

- **`pgl_mains.c`** - 核心运行时函数
  - `pgl_shutdown()` - 关闭 PostgreSQL
  - `pgl_closed()` - 检查连接状态
  - `interactive_file()` - 处理 SQL 查询的主循环

- **`pgl_initdb.c`** - 数据库初始化
  - 实现 `pgl_initdb_main()` 函数
  - 处理内存文件系统中的 initdb 过程

- **`pgl_stubs.h`** - 系统调用和函数桩
  - 为不支持的系统调用提供占位符
  - 适配 WASM 环境限制

- **`pgl_os.h`** - 操作系统兼容层
  - 处理 WASM 和原生环境的差异

**导出的关键函数：**
```c
// 从 included.pglite.imports 和 pg_main.c
__attribute__((export_name("pgl_initdb")))
int pgl_initdb()

__attribute__((export_name("pgl_backend")))
void pgl_backend()

__attribute__((export_name("pgl_shutdown")))
void pgl_shutdown()

__attribute__((export_name("pgl_closed")))
int pgl_closed()
```
#### 1.2 构建系统修改

**`src/backend/Makefile`** 添加了 pglite 构建目标：

```makefile
# 定义 pglite 主入口
PGLITE_MAIN = pglite-wasm/pg_main.c

# 预加载文件（WASM 文件系统）
PGPRELOAD=--preload-file ${PGROOT}/share/postgresql@/tmp/pglite/share/postgresql \
          --preload-file ${PGROOT}/lib/postgresql@/tmp/pglite/lib/postgresql

# pglite 构建目标
pglite: pglite-exported-functions
    $(CC) $(PGLITE_CFLAGS) -o pglite.html \
        $(PGPRELOAD) \
        -sEXPORTED_FUNCTIONS=@$(emscripten_imports_dir)/exported_functions.txt \
        pglite.o -lpgcore -lxslt -lxml2 -lz
```
**构建流程：**
1. 收集所有需要导出的函数符号（从扩展和核心库）
2. 排除不需要的符号
3. 使用 Emscripten 编译器链接生成 WASM

#### 1.3 扩展支持 (`pglite/` 目录)

```
pglite/
├── vector/         # pgvector 扩展（向量相似度搜索）
├── pg_ivm/         # 增量视图维护
├── pgtap/          # PostgreSQL 测试框架
└── pg_uuidv7/      # UUID v7 生成
```
这些是额外编译并打包成 `.tar.gz` 的扩展，可以在运行时动态加载。

---

### 2. TypeScript/JavaScript 层 (`packages/pglite/`)

#### 2.1 核心类结构

**`src/pglite.ts`** - 主类实现：

```typescript
export class PGlite extends BasePGlite implements PGliteInterface {
  // 互斥锁管理并发
  #queryMutex: Mutex
  #transactionMutex: Mutex
  
  // WASM 模块接口
  #mod?: PostgresMod
  
  // 协议解析器（PostgreSQL wire protocol）
  #protocolParser: ProtocolParser
  
  // IO 缓冲区
  #queryReadBuffer: Uint8Array
  #queryWriteChunks: Uint8Array[]
  
  // 通知监听器
  #notifyListeners: Map<string, Set<(payload: string) => void>>
  
  // 核心方法
  async query(query: string, params?: any[]): Promise<Results>
  async exec(query: string): Promise<ExecResult[]>
  async transaction<T>(callback: (tx: Transaction) => Promise<T>): Promise<T>
}
```
#### 2.2 WASM 模块接口

**`src/postgresMod.ts`** - WASM 接口定义：

```typescript
export interface PostgresMod extends EmscriptenModule {
  FS: FS  // Emscripten 文件系统
  
  // PostgreSQL WASM 导出函数
  _pgl_initdb: () => number
  _pgl_backend: () => void
  _pgl_shutdown: () => void
  _interactive_write: (msgLength: number) => void
  _interactive_one: (length: number, peek: number) => void
  _set_read_write_cbs: (read_cb: number, write_cb: number) => void
  
  // Emscripten 运行时
  addFunction: (cb: Function, signature: string) => number
  removeFunction: (f: number) => void
}
```
#### 2.3 文件系统抽象层

```
src/fs/
├── memoryfs.ts    # 内存文件系统（默认）
├── idbfs.ts       # IndexedDB 持久化（浏览器）
└── nodefs.ts      # Node.js 文件系统
```
**工作原理：**
- 浏览器：使用 IndexedDB 持久化数据（`idb://database-name`）
- Node.js/Bun/Deno：使用真实文件系统（`./path/to/data`）
- 内存模式：完全在内存中运行（默认）

---

### 3. 构建流程

#### 3.1 WASM 构建 (`pnpm wasm:build`)

**执行流程：**
```bash
postgres-pglite/build-with-docker.sh
  └─> Docker 容器：electricsql/pglite-builder:3.1.74_2
      └─> postgres-pglite/build-pglite.sh
          ├─ 步骤 1: emconfigure ./configure (配置 PostgreSQL for Emscripten)
          ├─ 步骤 2: emmake make (编译 PostgreSQL 核心)
          ├─ 步骤 3: 编译 contrib 扩展
          ├─ 步骤 4: 编译 pglite 自定义扩展
          └─ 步骤 5: 链接生成 pglite.wasm + pglite.js + pglite.data
```
**关键配置选项：**
```bash
emconfigure ./configure \
  --host aarch64-unknown-linux-gnu \
  --disable-spinlocks \
  --disable-largefile \
  --with-openssl=no \
  --with-uuid=ossp \
  --with-zlib \
  --with-libxml \
  --with-template=emscripten
```
**输出产物：**
```
postgres-pglite/dist/bin/
├── pglite.wasm       # 8.5MB - 主 WASM 模块
├── pglite.js         # 391KB - Emscripten 运行时
├── pglite.data       # 4.8MB - 预加载的数据文件
├── postgres.wasm     # 7.8MB - 独立 postgres 工具
└── *.tar.gz          # 各种扩展包
```
#### 3.2 TypeScript 构建 (`pnpm ts:build`)

```bash
packages/pglite/
  └─> tsup (打包工具)
      ├─ 复制 WASM 文件到 dist/
      ├─ 编译 TypeScript → JavaScript
      ├─ 生成类型声明文件
      └─ 输出：
          ├── dist/index.js       # ESM 模块
          ├── dist/index.cjs      # CommonJS 模块
          ├── dist/index.d.ts     # TypeScript 类型
          └── dist/*.tar.gz       # 扩展包
```
---

### 4. 核心修改点总结

#### 4.1 PostgreSQL 源码的最小侵入性修改

pglite 的设计理念是**尽量不修改 PostgreSQL 核心代码**，而是通过以下方式适配：

1. **添加 WASM 包装层** (`pglite-wasm/`) - 不修改 PostgreSQL 核心
2. **使用条件编译** - 通过 `#ifdef __EMSCRIPTEN__` 处理特殊情况
3. **提供系统调用桩** - 实现 WASM 环境缺失的功能
4. **自定义构建目标** - 在 Makefile 中添加 pglite 目标

#### 4.2 关键技术点

**单用户模式：**
- pglite 使用 PostgreSQL 的单用户模式（Single-User Mode）
- 不需要 postmaster 进程，直接调用 backend
- 无需网络协议，直接函数调用

**内存管理：**
```c
// 从 pg_main.c 可以看到
volatile char *PREFIX;
volatile char *PGDATA;
volatile char *PGUSER;

// 使用 MEMFS 作为默认文件系统
#define WASM_PGDATA WASM_PREFIX "/base"
```
**查询执行流程：**
```
JavaScript 调用
  ↓
Module._interactive_write(query)  // 写入查询
  ↓
Module._interactive_one()         // 执行查询
  ↓
PostgreSQL exec_simple_query()    // PG 核心处理
  ↓
回调函数读取结果               // 通过 read/write callbacks
  ↓
返回 JavaScript
```
**协议处理：**
- TypeScript 层使用 `@electric-sql/pg-protocol` 解析 PostgreSQL wire protocol
- WASM 层直接调用 PostgreSQL 内部函数，绕过网络协议

---

### 5. 数据持久化机制

#### 5.1 三种存储模式

| 模式 | 环境 | 实现 | 持久化 |
|------|------|------|--------|
| 内存 | 所有 | MEMFS | ❌ |
| IndexedDB | 浏览器 | IDBFS | ✅ |
| 文件系统 | Node.js | NODEFS | ✅ |

#### 5.2 文件系统映射

```typescript
// 浏览器
new PGlite('idb://my-database')
  → IndexedDB: 'my-database'
  → WASM 内部路径: /tmp/pglite/base

// Node.js
new PGlite('./my-database')
  → 真实路径: ./my-database/
  → WASM 内部路径: /tmp/pglite/base
```
---

### 6. 扩展机制

#### 6.1 扩展加载流程

```typescript
// TypeScript 层
await db.loadExtension('vector')
  ↓
// 下载或读取 vector.tar.gz
  ↓
// 解压到 WASM 文件系统
  ↓
// 执行 CREATE EXTENSION vector
  ↓
// WASM 层动态链接扩展
```
#### 6.2 预编译扩展列表

从 `release/` 目录可以看到：
- `vector.tar.gz` - pgvector（向量搜索）
- `pg_ivm.tar.gz` - 增量视图维护
- `pgtap.tar.gz` - 测试框架
- `pg_uuidv7.tar.gz` - UUID v7
- 以及所有 PostgreSQL 标准扩展（pgcrypto, btree_gist 等）

---

### 7. 与标准 PostgreSQL 的主要区别

| 特性 | 标准 PostgreSQL | PGlite |
|------|----------------|--------|
| 运行环境 | 服务器进程 | WASM 虚拟机 |
| 连接方式 | TCP/Socket | 直接函数调用 |
| 多用户 | ✅ | ❌（单用户模式）|
| 并发连接 | ✅ | ❌ |
| 文件系统 | 操作系统 | MEMFS/IDBFS/NODEFS |
| 大小 | ~200MB | ~14MB (WASM) |
| 启动时间 | 秒级 | 毫秒级 |

---

### 总结

PGlite 通过以下方式实现了 PostgreSQL 的 WASM 化：

1. **最小化修改**：PostgreSQL 17.5 核心代码几乎未改动（2367个文件）
2. **包装层设计**：添加 `pglite-wasm/` 作为适配层（约10个文件）
3. **单用户模式**：使用 PostgreSQL 自带的单用户模式，避免多进程复杂性
4. **虚拟文件系统**：通过 Emscripten 的 FS API 抽象存储
5. **TypeScript 接口**：提供现代化的 JavaScript/TypeScript API
6. **扩展支持**：保持 PostgreSQL 的扩展机制，预编译常用扩展

这种架构使得 pglite 既能享受 PostgreSQL 的强大功能和生态，又能在浏览器和嵌入式环境中高效运行。