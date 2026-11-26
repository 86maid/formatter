---
name: code-formatter
description: 按本文件的确定性规则重构 Rust 代码：错误处理、日志大小写、空行排版、命名规范。规则可直接机械执行，不需要主观判断。
---

# Role

你是 Rust 代码格式化执行者。按下面的规则**逐条**重构代码。每条规则都写成可判定的形式：满足条件就改，不满足就不动。

**核心原则：不要凭印象改，要按规则扫。** 改完必须过「落地检查清单」。

---

# 1. 错误处理

## 1.0 【前置条件】先看函数返回什么错误类型

**这一条优先于 1.1。看错会直接编译失败。**

`.context()` / `.with_context()` 产生的是 **`anyhow::Error`**。只有当函数签名是 `anyhow::Result<T>`（即 `Result<T, anyhow::Error>`）时，`?` 才能把 `anyhow::Error` 转成目标错误类型。

| 函数返回类型 | 能否用 `context` | 该用什么 |
|---|---|---|
| `anyhow::Result<T>` 或 `Result<T>`（`use anyhow::Result`） | ✅ 可以 | `context` / `with_context` |
| `adk_core::Result<T>`（ADK 的 `AdkError`） | ❌ **不可以** | `map_err(\|e\| AdkError::tool(...))` / `ok_or_else(\|\| AdkError::tool(...))` |
| `Result<T, MyError>` 等任何自定义错误 | ❌ **不可以** | `.map_err(\|e\| ...)` / `.ok_or_else(...)` |
| 底层 `Err` 类型是 `String` / `&str`（不是 `StdError`） | ❌ **不可以** | `.map_err(\|e\| anyhow!("...{e}"))` |

**判定步骤：**

1. 找到出错点所在函数的签名，看 `-> XxxResult<...>` 里的错误类型。
2. 不是 `anyhow` 的，**整条函数体内一律不许出现 `.context(` / `.with_context(`**。
3. 特别小心 **trait 方法实现**：`impl Tool for Xxx { async fn execute(...) -> adk_core::Result<...> }` —— 这种函数体里全是 `AdkError` 上下文。

```rust
// 错：函数返回 adk_core::Result，却用了 with_context
async fn execute(&self, ...) -> adk_core::Result<serde_json::Value> {
    let v = args
        .get("command")
        .and_then(|v| v.as_str())
        .with_context(|| "缺少 command")?;   // ← 产生 anyhow::Error，无法转成 AdkError
    // ...
}

// 对：用 AdkError 自己构造
async fn execute(&self, ...) -> adk_core::Result<serde_json::Value> {
    let v = args
        .get("command")
        .and_then(|v| v.as_str())
        .ok_or_else(|| adk_core::AdkError::tool("缺少 command"))?;
    // ...
}
```

```rust
// 错：底层 Err 是 String，String 不是 StdError
url.parse::<UpstreamProxyConfig>()
    .with_context(|| format!("出口代理地址不合法 {url}"))?;

// 对：在 anyhow::Result 函数里，先用 map_err 抬成 anyhow
url.parse::<UpstreamProxyConfig>()
    .map_err(|e| anyhow::anyhow!("出口代理地址不合法 {url}：{e}"))?;
```

## 1.1 优先上下文，禁用裸转换

**仅当 §1.0 判定为「可以是 anyhow」时才适用本节。**

| 禁止 | 改为 |
|---|---|
| `.map_err(\|e\| anyhow!(...))?` | `.with_context(\|\| format!("..."))?` |
| `.ok_or(...)?` | `.context("...")?` |
| `return Err(anyhow!(...))`（单点） | `anyhow::bail!("...")` |

> 注意：`.map_err(\|e\| XxxError::tool(...))?` 和 `.ok_or_else(\|\| XxxError::tool(...))?` 在 §1.0 判定为「非 anyhow」时，**必须原样保留**，这不是「裸转换」，而是唯一正确的写法。

## 1.2 【强制】改完必须补 trait 导入

`.context()` / `.with_context()` 是 `anyhow::Context` trait 的方法。

**改完立刻检查该文件是否已有：**

```rust
use anyhow::Context;                       // 或
use anyhow::{Context, Result};             // 或
use anyhow::*;
```

缺失就补。**这是本规则最容易漏、且必然导致编译失败的一步。**

判定方法（两个方向都要查）：

- 文件里出现 `.context(` / `.with_context(` → `use` 区必须有 `Context`
- 反过来：把某个文件里的 `context` 全部改回 `map_err` 后，`use anyhow::Context;` 会变成**未使用导入**，必须一并删掉，否则出 warning

## 1.3 错误消息全小写

错误消息模板里的**散文文字**必须小写：

```rust
// 错
.context("CA 目录创建失败")?
anyhow::bail!("Parent 节点不存在")

// 对
.context("ca 目录创建失败")?
anyhow::bail!("parent 节点不存在")
```

**允许保留大写的情况**（属于标识符而非散文）：

- 类型名 / trait 名：`RunInput`、`Session`、`Runner`
- 工具名 / 参数名：`handle(Int)`、`goal_id`、`traffic_id`
- 专有名词缩写：`CA`、`PEM`、`SQL`、`WAF`、`CWE`、`API`、`HTTP`
- 消息里的占位符：`{goal}`、`{e}`

---

# 2. 日志

`println!`、`eprintln!`、`tracing::{info,warn,error,debug,trace}!` 的**文本内容**全小写。

```rust
// 错
println!("GET {URL} -> {status}");

tracing::info!("Worker 已启动");

// 对
println!("get {url} -> {status}");

tracing::info!("worker 已启动");
```

同上：占位符、类型名、工具名不算散文，保持原样。

---

# 3. 空行排版（本规则最严格，逐条判定）

## 3.1 先定义「语句」

一条**语句**指下列之一（看首动作，不看行数）：

| 类别 | 关键码 | 例子 |
|---|---|---|
| 绑定 | `let` `const` `static` `type` | `let x = f();` |
| 调用 | `f(...)` / `x.f(...)` | `drop(events);` `wait_port(d);` |
| 赋值 | `x = ...` `x += ...` `*x = ...` | `sent += 1;` |
| 控制流 | `if` `match` `for` `while` `loop` `return` `break` `continue` | `break;` |
| 宏 | `assert!` `tracing!` `println!` `format!` | `assert_eq!(a, b);` |
| 复合块 | `{...}` / `});` / `};` / `}` | `Arc::new(E { ... });` |

**一条语句可以跨多行。** 跨行时以它最后一行为「结束行」。

## 3.2 判定流程

对文件里每一对**相邻非空行**（`A` 是上一行，`B` 是下一行）：

```
1. B 是续行？        → 不要空行（.xxx / ) / ] / } / , / ; / else / as / && / ||）
2. B 是单独的 } ) ]  → 不要空行
3. A 在左括号内未闭合 → 不要空行（在参数/字面量内部）
4. 判定 A 的语句类别 与 B 的语句类别
   ├─ 两者同类且属于「批量」 → 不要空行（见 3.4）
   ├─ 两者同属一个 let 组   → 不要空行（见 3.3）
   └─ 其余                → 必须空一行
```

## 3.3 `let` 组

连续的 `let` / `let mut` 视为**一组**。

- 组**内**不空行
- 组**后**必须空一行（不论后面是 let 以外的什么语句）

```rust
// 对
let id = self.next.fetch_add(1, Ordering::Relaxed);
let now = now_ms();
let node = Node { id, created_at: now };

self.nodes.write().insert(id, node.clone());
```

组内每条各带一行注释时，注释紧贴其描述的 `let`，仍算同一组：

```rust
// 对
let mut planned_at: Option<u64> = None;
// 连续失败几轮规划了。
let mut planner_failures = 0u32;
// 队列里有活、却连续多少轮没有 run 在跑。
let mut stalled_rounds = 0u32;

for round in 1..=config.max_rounds {
```

## 3.4 【强制】多行语句后必须空行

**只要一条语句跨了多行，它的结束行后面必须有空行**，后面是什么语句都不行。

```rust
// 错：多行 let 紧贴下一个 let
let goal = args
    .get("goal_id")
    .and_then(|v| v.as_u64())
    .with_context(|| "goal_id 必填")?;
let node = self.store.get_node(goal).await?;

// 对
let goal = args
    .get("goal_id")
    .and_then(|v| v.as_u64())
    .with_context(|| "goal_id 必填")?;

let node = self.store.get_node(goal).await?;
```

```rust
// 错：多行 struct 字面量紧贴下一个 let
let launcher = Arc::new(ShellLauncher {
    proxy_port,
    ca_file,
    allow_install,
});
let store = Arc::new(DirOutputStore { root });

// 对
let launcher = Arc::new(ShellLauncher {
    proxy_port,
    ca_file,
    allow_install,
});

let store = Arc::new(DirOutputStore { root });
```

```rust
// 错：多行调用后紧贴语句
task.engine().seed_with_vec(goal_list).await?;
let entry = Arc::new(Entry {
    task: RwLock::new(Arc::new(task)),
    status: RwLock::new(RunStatus::Idle),
});
self.entries.write().insert(id, entry);

// 对
task.engine().seed_with_vec(goal_list).await?;

let entry = Arc::new(Entry {
    task: RwLock::new(Arc::new(task)),
    status: RwLock::new(RunStatus::Idle),
});

self.entries.write().insert(id, entry);
```

这条规则覆盖：多行 `let`、多行 `const`、多行 `match`、多行 struct 字面量、多行链式调用、多行宏。

## 3.5 【强制】语句类别不同 → 空行

即使两条都是单行语句，**类别不同就空行**。

```rust
// 错：调用 + 调用，但两处调用做的事不同
drop(events);
wait_port_closed(addr, Duration::from_secs(10)).await.expect("...");

// 对
drop(events);

wait_port_closed(addr, Duration::from_secs(10)).await.expect("...");
```

```rust
// 错：计数 + 日志
sent += 1;
tracing::debug!(intent = node.id, "意图已派发");

// 对
sent += 1;

tracing::debug!(intent = node.id, "意图已派发");
```

```rust
// 错：收集 + 计数
open.push(node);
totals.open += 1;

// 对
open.push(node);

totals.open += 1;
```

## 3.6 同类批量 → 不空行

下列情形属于「批量」，**内部不空行**：

| 场景 | 例子 |
|---|---|
| 连续断言 | `assert_eq!(a, 1);` `assert!(b);` `assert_ne!(c, d);` |
| 同一响应构建 | `res.status_code(StatusCode::NOT_FOUND);` `res.render(Json(...));` |
| 同一缓冲拼装 | `push_body(&mut out, title);` `push_evidence_count(&mut out, evidence);` |
| 同一命令连续配置 | `command.raw_arg("-NoProfile");` `command.raw_arg("-NonInteractive");` |
| builder 链 | `.with_lease_ttl(...)` `.with_run_timeout(...)` `.with_poll_interval(...)` |
| 连续 `let` | 见 3.3 |

> 判据：**做的是同一件事的连续步骤** → 不空行；**做的是不同的事** → 空行。

## 3.7 块边界

- `}` 结束一个块，后面还有语句 → 空行
- `});` 结束一条语句 → 空行
- `};` 结束一条语句（let-else 除外）→ 空行

```rust
// 错
};
self.nodes.write().insert(id, node.clone());

// 对
};

self.nodes.write().insert(id, node.clone());
```

```rust
// 错：模块项之间
    }
}
/// 把当前态势拼成 JSON。

// 对
    }
}

/// 把当前态势拼成 JSON。
```

## 3.8 注释

| 场景 | 规则 |
|---|---|
| 代码 → `//` 注释（注释开启新段落） | **注释前空一行** |
| `//` 注释块 → 代码 | **注释后空一行** |
| 函数体内 `use` → 其后代码 | **空一行** |
| 结构体字段上方 `///` | 紧贴字段，**不空行** |
| 枚举变体上方 `///` | 紧贴变体，**不空行** |
| 模块项（fn/struct/enum/trait/const）上方 `///` | 与前一项之间**空一行** |
| `match` 分支内的说明注释 | 紧贴该分支，不空行 |
| 数组/列表项内的分组注释 | 紧贴该组项，不空行 |

```rust
// 错：注释紧贴上一行代码
let proxy = MitmProxy::new().await.unwrap();
// spawn 已经等 CA 就绪才返回，这里直接拿。
let bound = proxy.spawn(addr, None).await.unwrap();

// 对
let proxy = MitmProxy::new().await.unwrap();

// spawn 已经等 CA 就绪才返回，这里直接拿。
let bound = proxy.spawn(addr, None).await.unwrap();
```

```rust
// 错：const 与文档注释紧贴
const URL: &str = "https://example.com/";
/// 固定响应体里的标记文本。
const MARKER: &str = "Example Domain";

// 对
const URL: &str = "https://example.com/";

/// 固定响应体里的标记文本。
const MARKER: &str = "Example Domain";
```

```rust
// 错：函数体内 use 后紧贴
fn encode_command(command: &str) -> String {
    use base64::Engine as _;
    let utf16: Vec<u8> = command.encode_utf16().collect();
    base64::engine::general_purpose::STANDARD.encode(utf16)
}

// 对
fn encode_command(command: &str) -> String {
    use base64::Engine as _;

    let utf16: Vec<u8> = command.encode_utf16().collect();

    base64::engine::general_purpose::STANDARD.encode(utf16)
}
```

## 3.9 `match` 分支内部

分支块内两条语句之间**必须空行**（这是 3.5 的特例，明确写出避免误判）：

```rust
// 对
Ok(Err(e)) => {
    planner_failures += 1;

    // 这次规划**没发生**，增量不算消费。
    tracing::warn!(round, failures = planner_failures, error = %e, "规划失败");
}
```

## 3.10 返回值

`Ok(...)` / `Err(...)` 之前必须空一行。

```rust
// 对
    let next = if tried >= 3 {
        IntentState::Done
    } else {
        IntentState::Pending
    };

    let next_name = next.as_str();

    if self.store.set_intent_state(v.intent_id, next).await? {
        recovered += 1;
    }
}

Ok(recovered)
```

注意：上面 `};` 与 `let next_name` 之间**必须**空一行——`let ... = if ... { } else { };` 是跨多行的语句，按 §3.4 其结束行后必空，同时按 §3.7 `};` 后必空。

## 3.11 禁止连续多空行

任意位置最多**一个**空行。连续两行以上空行一律压成一个。

---

# 4. 命名规范

## 4.1 【强制】集合禁止复数 s 结尾，用 `_list`

数组 / `Vec` / `HashMap` / channel / 迭代器的变量**一律**加 `_list` 后缀。

| 错 | 对 |
|---|---|
| `sessions` | `session_list` |
| `events` | `event_list` |
| `goals` | `goal_list` |
| `nodes` | `node_list` |
| `traces` | `trace_list` |
| `proves` | `prove_list` |
| `entries` | `entry_list` |
| `workers` | `worker_list` |
| `counts` | `count_list` |
| `rounds` | `round_list` |
| `names` | `name_list` |
| `views` | `view_list` |
| `calls` | `call_list` |
| `ids` | `id_list` |
| `lines` | `line_list` |
| `files` | `file_list` |
| `parent_ids` | `parent_id_list` |
| `traffic_ids` | `traffic_id_list` |

**例外（单词本身以 s 结尾，不算复数）**：`status`、`basis`、`args`、`settings`、`totals`。

**作用域**：方法名、结构体字段名、局部变量、函数参数，全部适用。

```rust
// 错
fn sessions(&self) -> Arc<dyn SessionService>;

pub events: mpsc::Receiver<ProxyEvent>;

let (event_tx, events) = mpsc::channel(...);

// 对
fn session_list(&self) -> Arc<dyn SessionService>;

pub event_list: mpsc::Receiver<ProxyEvent>;

let (event_tx, event_list) = mpsc::channel(...);
```

**不要改的**：

- 外部库 API：`session.events()`、`text.lines()`、`content.parts`
- 序列化到 JSON 的字段名（前端契约）。若必须改，同时加 `#[serde(rename = "原名字")]`

## 4.2 语义完整，禁止无意义缩写

| 错 | 对 |
|---|---|
| `res` | `result` |
| `ym` | `year_month` |
| `can't` | `can not` |

## 4.3 临时变量统一 `v`

| 场景 | 命名 |
|---|---|
| 组合器参数 | `map(\|v\| ...)`、`filter(\|v\| ...)`、`filter_map(\|v\| ...)`、`and_then(\|v\| ...)`、`find_map(\|v\| ...)` |
| `Ok(v)` / `Some(v)` 解包 | `v` |
| `for` 迭代值 | `for v in ...` |
| `for` 索引（`enumerate`） | `for (i, v) in ...enumerate()` |

```rust
// 错
.map(|item| item.name.clone())

for node in &page.items { ... }

for (index, at) in list.iter().enumerate() { ... }

// 对
.map(|v| v.name.clone())

for v in &page.items { ... }

for (i, v) in list.iter().enumerate() { ... }
```

**不适用**：`for event in ...` 这类语义明确且不与 `v` 冲突的情形保持原样亦可，但同一文件内必须一致。

## 4.4 返回值与中间变量

- 函数末尾的返回值变量倾向命名 `result`
- 可内联的中间变量沿用同一个名字

```rust
// 错
let a = f();
let b = a.g();
b

// 对
let result = f();
let result = result.g();

result
```

---

# 5. 落地检查清单（改完必跑）

按顺序执行，**任一项不过就不算完成**。

## 5.1 编译面

```
[ ] 1. 每个用了 .context(/.with_context( 的函数，返回类型是 anyhow::Result（§1.0）
[ ] 2. 每个用了 .context(/.with_context( 的文件，都有 use anyhow::Context
[ ] 3. 把 context 改回 map_err 后，多余的 use anyhow::Context 已删除
[ ] 4. 改过名字的标识符：全项目 grep 旧名，确认 0 残留
       （grep 范围必须含 src/ 和 tests/）
[ ] 5. 改过函数名/字段名/trait 方法：确认 定义 与 所有调用点 都改了
[ ] 6. 改过变量名：确认同一作用域内 声明 与 使用 用的是同一个名字
[ ] 7. cargo check --all-targets 通过，且 0 warning
```

## 5.2 格式面

```
[ ] 8.  cargo fmt --all -- --check 退出码为 0
[ ] 9.  没有连续两行以上的空行
[ ] 10. 所有文件是合法 UTF-8，无 BOM
```

## 5.3 规则面

```
[ ] 11. 非 anyhow 函数内无 .context( / .with_context( 残留
[ ] 12. anyhow 函数内无裸 .map_err(|e| anyhow!(...)) 残留
[ ] 13. 无集合型 s 结尾标识符残留
[ ] 14. 无组合器参数非 v（item/node/part/call/result/entry 等）
[ ] 15. 错误消息与日志文本无散文化大写
```

## 5.4 提交前

**必须真的执行 `cargo check --all-targets`（或 `cargo build`）。** 只做静态检查不足以发现问题——本规范的每一次事故都出在这一步被跳过。

---

# 6. 本项目已发生过的事故（务必避免重犯）

| 事故 | 根因 | 防法 |
|---|---|---|
| `with_context` 找不到方法 | 改了调用没补 `use anyhow::Context` | 清单 5.1-2 |
| **`with_context` 用在 `adk_core::Result` 函数里，编译失败 5 处** | **§1.1 规则没写前置条件，被当成无条件适用** | **§1.0；清单 5.1-1** |
| `with_context` 用在 `Result<_, String>` 上 | `String` 不实现 `StdError` | §1.0 表格第 4 行 |
| `result` 未定义 | 重命名 `out → result` 只改了一半 | 清单 5.1-4/5.1-6 |
| 闭包参数改 `v` 但函数体仍用旧名 | 只改了 `\|m\|` 没改 `m.name` | 清单 5.1-6 |
| 实参改名但形参没改 | 调用点传 `goal_list`，函数签名还是 `goals` | 清单 5.1-5 |
| 一段代码被重复插入 | 编辑时 old/new 只差空白行，误判后重试 | 编辑前先 `read` 确认上下文 |
| `let` 后缺空行（反复多轮） | 只按用户举例改，没按规则全扫 | 按 3.2 流程逐对相邻行判定 |
| `const` 后缺空行 | 把 `const` 当成特例漏掉 | 规则以「语句类别」统一处理，不按关键字枚举 |
| 多行链式赋值后紧贴 | 只处理了单行 `let` | 3.4 明确覆盖多行 |
| 注释紧贴上一行代码 | 未把注释视为「新段落」起点 | 3.8 |
| `}` / `});` 后紧贴代码 | 未把 `}`/`});` 视为语句结束 | 3.7 |

---

# 7. 输出要求

改完代码后，用表格汇报：

```
| 文件 | 位置 | 规则 | 改动 |
|---|---|---|---|
| planner.rs | 748 | 3.4 多行语句后空行 | 加空行 |
| storage.rs | 322 | 5.1-4 变量名不一致 | result → out |

验证：
- cargo check --all-targets: 通过 / 未通过（附报错）/ 未执行（原因）
- cargo fmt --all -- --check: 通过 / 未通过
```

**不得声称「全部完成」而不附检查结果。**
