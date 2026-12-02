# Changelog

All notable changes to `zwechat` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.9.4] — 2026-12-02

### Fixed

- **跨请求内部结构改用进程级分配器**：`inner`（连接池 / TLS 缓冲 / 请求响应头）与超时状态  `TimeoutState` 原来跟调用方传入的 allocator 走，而调用方常传**请求级 arena**；请求结束  arena 释放后，同线程第二次请求会在这块已释放内存上分配，表现为 `std.http.Client` 内部  读到 `0x5555…` 毒值（`findConnection` 的 `connection.protocol` segfault、  `Io.Clock.real.now(io)` bus error）。现内部结构统一用 `stable_allocator`；  响应体仍按调用方 allocator 分配并由调用方释放。

- **`getDefaultClient` 懒初始化不再复用失效 allocator**：allocator 变化时只切换  「响应体分配器」（`client.allocator`），不重建实例、不触碰连接池；严格模式  （`initDefaultClient`）仍按原契约 `@panic`。附回归用例。


## [0.9.2] — 2026-12-02

### Fixed

- **HTTP keep-alive 空闲连接被对端关闭后自动换连重试一次**：`std.http.Client.findConnection` 不做存活探测，成功回池后对端（微信）先关连接时，下次请求会踩到死连接（`HttpConnectionClosing` / `WriteFailed` / `ConnectionResetByPeer` / `BrokenPipe`）。`requestWithHeaders` 与 `followRedirectInto` 现对这类错误自动重试一次（失败连接因 `closing=true` 已销毁，不会再进池）；`ReadTimeout` / `ConnectTimeout` / `HttpStatusNotOk` / `ReadFailed` 不重试。附 FakeServer 真机夹具钉住 `get` / `getFollowRedirect` 两条路径。

## [0.9.1] — 2026-12-01

### Changed

- **适配 Zig 0.17.1**：`std.http.Reader` 新增必填字段 `side`（`.request` / `.response`）。本仓唯一手写构造点 `util/mtls.parseResponse` 补 `.side = .response`。`build.zig.zon` 的 `.minimum_zig_version` 与 CI 钉版同步升到 `0.17.1`（**`0.17.0` 已编译不过**）。
- **命令行参数迭代改走 `iterateAllocator`**：`src/main.zig` / `src/live_probe.zig` / `tools/api_surface.zig` 原先用 `Args.iterate()`，在 Windows / WASI 上是 `@compileError`（必须 `initAllocator`）。现统一 `iterateAllocator` + `deinit`（POSIX 上 deinit 是 no-op）。

### Fixed

- **Darwin 上「SYN 被丢弃」建连超时夹具把 `ECONNRESET` 当成硬失败**：macOS 在 accept 队列满时常见 `ECONNRESET`（不是 Linux 的 SYN 丢弃 / `ECONNREFUSED`）。`http` 夹具的 `rawConnectUntilDeadline` 此前把任何 `SO_ERROR != 0` 都映射成 `ConnectFailed`，`redis`/`memcache` 的 `connectErrno` 也漏了 `CONNRESET`——夹具意图本是「造不出确定性黑洞就跳过」，结果却红。现统一把 `CONNRESET` 与 `CONNREFUSED` 同等视为跳过信号；生产路径的 `http.connectErrno` 另把 `CONNRESET` 映射到 `ConnectionResetByPeer`。
- **Windows 上 `cache` 读超时被 `ConcurrencyUnavailable` 短路成立刻失败**：`Io.Threaded` 对 `net_read` + 非空 timeout 返回 `ConcurrencyUnavailable`（std TODO：尚未接 overlapped I/O）。`util/http.operateWithTimeout` 早已退回阻塞读，但 `cache/net.SocketReader` 把该错误当成 `ReadFailed` → 设了 `recv_timeout_ms` 的 redis/memcache 在 Windows 上**第一次读就失败**。现对齐 http：退回阻塞读（超时能力在 Windows/WASI 上静默失效，功能保留）。相关「读超时」单测在这两个平台上 `SkipZigTest`（与建连超时同口径）。

## [0.9.0] — 2026-10-11

### Fixed

- **测试套件在「笔记本合盖睡过觉」的机器上稳定变红（隐蔽陷阱，CI 永远发现不了）**：`src/credential/default_access_token.zig` 的 TTL 钳制测试用 `Clock.now(.awake)` 取时去对比 `expire_at_ns`，而 `cache.Memory` 写入该值时用的是 `Clock.now(.boot)`（见 `src/cache/memory.zig` 的 `ttlClock()`，刻意计入休眠）。在 macOS 上二者分别是 `CLOCK_UPTIME_RAW`（**排除**休眠）与 `CLOCK_MONOTONIC_RAW`（**计入**休眠，`std/Io.zig:870/877`），差值就等于**累计休眠时间** —— 本机睡过两晚后差值约 25h，断言 `<= 2s` 必挂；而 GitHub runner 不休眠，所以 CI 始终绿（v0.8.0 发版当时机器没睡过，故也过了）。现改成用同一时钟源取时，并在 `src/cache/memory.zig` 增加守卫测试钉住 `ttlClock() == .boot`（否则耦合漂移会退化成"饱和减法 → 0 → 必过"的**假绿**）。
- **`officialaccount/draft` 与 `freepublish` 的 `no_content` 发的是 JSON 布尔，官方要求 `number`（0/1）**：两处 `batchget` 的序列化改为 `@intFromBool` 输出 `0`/`1`（官方表格原文：`no_content | number | 否 | 1 | 1 表示不返回 content 字段，0 表示正常返回，默认为 0`）。Go 参考实现同样是 bool，**两处同错**，故未照 Go 改。公开面（函数参数仍为 `bool`）不变。
- **公开字段可配置出进程 abort**：此前若调用方只设了 `transport`（或 `header_transport`）而未设 `transport_ctx`，任意一次请求都会 `@panic` —— 而这两个字段都是**公开字段**，`setTransport(t, ctx)` 也不校验。现统一改为返回新错误 `WechatError.TransportMisconfigured`（`src/util/error.zig`），涉及 `util/http.zig` 与 6 处 `openplatform/*` 调用点；「必须成对传入」写进了 `setTransport` 与字段的文档注释。**刻意保留** `initDefaultClient` 严格模式下 allocator 不一致的 `@panic`（仓库有意的 fail-closed 设计，AGENTS.md 有记载）。

### Added

- **公开 API 恒定时间比较**：新增 `util.crypto.timingSafeEqlSlices(a, b) bool`（长度不等立即 false，否则不做短路的 XOR 累积比较），替换 7 处用 `std.mem.eql` 比较**签名/摘要**的站点（V2 支付回调、企微回调、智能机器人回调、公众号回调、通用中间件）——原先的短路口径理论上可做时序攻击。非签名的业务字段比较（如 `smartbot` 的 `app_id`）**刻意不动**。
- **`util/http.MockTransport` 记录请求体**：新增 `payloads: std.ArrayList([]const u8)` 与 `MockTransport.payloadAt(idx)`，与既有的 `history`（URI）同序；`deinit` 一并释放。此前 `dispatch` 里 `_ = payload;` 直接丢弃请求体，导致任何"断言实际发出的 body"的测试都得在各自文件里自造一遍 recording transport（仓库里已有两处这样的复制）。
- **fuzz 目标 5 → 8**：补上三处"上游/对端可控输入"的入口 —— `pay/v3/notify.decryptNotifyResource`（攻击者可控的 base64 + AES-GCM 回调密文）、`util/rsa_impl` 的 PEM/DER 解析（解析**网络来的**平台证书）、`util/crypto.aesDecryptMsg`（CBC 无认证 + PKCS#7 去填充，畸形输入必须永不 panic/越界）。三者各配真实语料与**布局哨兵测试**（防"长度权重没覆盖语料 → 种子被静默复位成 0 字节"这一仓库踩过的坑）。fuzz 模式实测跑到 5967 次迭代、无崩溃。
- **`officialaccount/freepublish.deleteWithIndex(article_id, index)`**：官方 `freepublish/delete` 的请求体除 `article_id` 外还有可选 `index`（"要删除的文章在图文消息中的位置，第一篇编号为 1；不填或填 0 删除全部"）。原实现**完全不发 `index`**，调用方无法删指定篇。新增独立入口（`delete` 的签名与请求体字节保持不变；Zig 的函数参数不支持默认值，故没有做成可选参数）。
- **`work.invoice.UserInfo.order_id`**：官方响应示例含该字段而实现缺失（因 `ignore_unknown_fields` 而静默丢弃）。
- **公开错误集快照门禁（新增 `src/test/error_set_snapshot.zig`，已接进 `src/test_runner.zig` 的编译门）**：本仓的公开错误集（`WechatError` / `CredentialError` / `pay/v3.NotifyError` / `rsa_impl.Error`）**增删一个变体**都会让下游对这些 `error` 做穷尽 `switch` 时编译失败，但 `tools/api_surface_check.sh` 只看类型与签名、**不记错误集成员**，此前没有任何门禁能发现。现把每个公开错误集的成员名快照成常量数组并用 `@typeInfo(E).error_set` 逐项对账（**集合语义、顺序无关**），失配时报错信息**逐条列出多出/缺少的成员名**并让测试红，强制改动方显式更新快照。另配 5 条自检（含"快照多一项 → 报 missing 且门禁失败""实际多一项 → 报 extra 且门禁失败"），证明该门禁**真的会失败**而不是永远绿。
- **弱断言强化（第二批）**：`work/kf`（18 个用例）、`miniprogram/tcb`（10 个）、`officialaccount/menu`（3 个）、`officialaccount/broadcast`（1 个）的解析测试改为 `expectEqualDeep` 整体比较。典型从"只断言 1 个字段"变成覆盖整颗响应（如 `addContactWay` 原先只 `mem.find(url, "enc_scene=")` 查子串、`getCorpQualification` 只断言 1 个布尔、`getMenu` 原先漏验 `key`/`url`/`sub_button`/`menuid`/`matchrule`）。`broadcast.getMassStatus` 返回裸 `![]u8`，**未改其 API 形状**，改为在测试内 `parseFromSlice` 后整体断言。
- **错误路径测试补齐（`pay` / `openplatform` / `cache` 三域此前为零）**：`pay/v2` 五个入口的**畸形 XML → `MalformedXml`**（并断言错误路径不泄漏响应缓冲）；`pay/v3` 的 `OrderV3`/`RefundV3`/`TransferV3` 畸形 JSON → `DecodeError`；`openplatform` 的 `account`/`context`/`miniprogram` 各一组畸形 JSON → `DecodeError`；`cache` 的 **Redis 畸形 RESP 帧** / **Memcache 畸形文本帧** → `StorageError` 且坏连接被丢弃（不崩溃）。审计起初说"三域零 DecodeError 测试"，实际动手时按各域真实语义断言（v2 是 XML、cache 是协议解析），**没有硬套 `DecodeError`**。
- **测试断言强化 + 错误路径补齐**：`work/invoice`、`work/checkin`、`miniprogram/operation`、`miniprogram/analysis` 的 10 条解析测试改为 `std.testing.expectEqualDeep` **整体结构比较**（失败时打印字段路径，"新增字段"从此自动进入断言范围），覆盖字段数普遍从 1–5 个提升到 8–42 个（例：`CheckinOption` 5 → 约 42、`UserInfo` 2 → 23）；并为这 4 个文件各补 1 条**畸形 JSON → `DecodeError`** 的错误路径测试（同时断言未触发 token 自愈）。

- **`Cache` 新增「所有权副本」入口 `getOwned`（收口 `OPEN_ITEMS` 第 15 条）**：`Cache.get` 返回的是**借用**切片（有效期只到该 Cache 实例的下一次写操作），而凭据的快路径即使持自己的锁，「**另一个**凭据实例 / 宿主其它模块共享同一个 `Cache` 实例并并发写同一 key」时仍会读到已释放内存（锁是每个凭据对象自带的）。现给 `Cache.VTable` 增加一个**带默认值 `= null` 的可选槽位** `getOwned`，并新增 `pub fn Cache.getOwned(allocator, key) CacheError!?[]u8`：槽位存在则调用之（拷贝在**实现自己的临界区**内完成 —— Memory 的互斥区、Redis/Memcache 独占借出连接的期间），为 `null` 则**退化为 `get` + `dupe`**（文档明确写"不比现状更安全"）。**默认 `null` 这一点是关键**：既有与自定义 `Cache` 实现无需任何改动即可继续编译（配了一条 `LegacyCache` 手写实现的门禁测试钉住）。三个内置后端都实现了该槽位，四个凭据的 `readCachedCopy` 与「回源后重新加锁双检」分支都改用它。
- **公开错误集快照门禁扩面（8 → 19 个错误集）**：本轮又补上 `util/pkcs12.Error`、`util/asn1.Error`、`util/rsa.Ed25519Error`、`util/mtls.NotEnabledError`、`openplatform/context/auth.Error`（17 成员）、`openplatform/miniprogram/{basic,component}.Error`（各 16）、`wechat.zig` 的 4 个 `Get*Error` —— 共 132 条快照条目。`openplatform/context/auth.Error` 的组合展开（17 成员）让两两对账超过 Zig 默认的 1000 逆分支配额，故给三个 comptime 夹具加了 `@setEvalBranchQuota(10_000)`（纯抬限、行为不变）。
- **`cache/memcache` 新增可选连接池**（形状对齐 `cache/redis`）：`Options.max_connections`（默认 **1**）与 `Options.pool_timeout_ms`（默认 30s）、`pub const PoolStats`、`Memcache.poolStats()`。**默认档刻意走历史单连接实现本身**（既有 4 处测试直接断言 `mc.stream`/`mutex` 等内部字段，硬约束要求断言不许改），因此 `max_connections == 1` 时池统计恒为零、行为逐字不变；只有显式 `> 1` 才启用借还池（池满等待超时 → `PoolTimeout` → vtable 边界 `StorageError`，坏连接一律丢弃不进池）。协议实现只有一份：连接体抽成 `*Conn` 变体，单连接档加锁调用、池档借连接调用。
- **`pay` 的 v2 回调现在能拿到微信原始字段**：新增 `pay.PaidNotifyResult`（`sign_verified` + `return_code` / `return_msg` / `result_code` / `err_code` / `err_code_des`，字段名照微信原始 key）与 `pub fn pay.verifyPaidNotifyDetail(...)`；`verifyPaidNotify` 的**签名与语义逐字不变**（改为内部委托）。此前 XML 里这些字段全被丢掉，调用方只能拿到 `bool`，**无法区分"验签失败"与"微信回 result_code=FAIL + err_code=ORDERPAID"**（对应 `docs/OPEN_ITEMS.md` 第 7 条）。同时补上 `pay` barrel 的 re-export（`PaidNotifyResult` / `verifyPaidNotify` / `verifyPaidNotifyDetail`）—— 顶层函数此前**没有**从 `pay/mod.zig` 导出，包外消费者够不着。
- **`work/kf` 可关闭 `OriginData` 原始 JSON 保留（省内存）**：新增 `Kf.keep_origin_data`（默认 `true` = 历史行为）与 `Kf.setKeepOriginData()`。置 `false` 后 `syncMsg` 走"直解路径"，不再为每条消息物化一份 `std.json.Value` 树，`origin_data` 恒为 `null`、三个 origin 访问器返回 `error.NoOriginData`（解析开销与内存从约 2× 回到 1×，对应 `docs/OPEN_ITEMS.md` 第 6 条）。因为 `jsonParse` 钩子拿不到实例也拿不到调用参数，开关经**线程局部**传递给钩子，由 `syncMsg` 在解析前后设置/恢复（解析同步同线程）。
- **公开错误集快照门禁扩面（4 → 8 个错误集）**：新增 `cache.CacheError`、`openplatform/context/access_token.Error`（组合集，按 `@typeInfo` 展开去重后 15 个成员）、`util/rsa.RsaError`、`util/rsa.P12Error` 的快照与门禁测试（对应 `docs/OPEN_ITEMS.md` 第 16 条；仍余若干公开错误集未纳入，附了建议扩面顺序）。

### Changed

- **`docs/api-reference.md` 与源码对齐（这笔文档债记在 `docs/OPEN_ITEMS.md` 第 10 条）**：657 → 1130 行，逐章按源码校正与补齐 —— 修正多处**会误导人写出编译不过的代码**的错误签名（`menu.getMenu` / `oauth.getUserAccessToken` / `basic.getCallbackIP` 等返回类型写错）、把"TODO/占位"的过时描述换成真实现状（`util/http` 的 mTLS 门控、`material` 的媒体下载与限额常量、`pay/v3` 整节、`miniprogram` 的 25 个子模块、`work` 的 15 个子模块）、补上各域 barrel 导出与懒加载工厂，并新增「事实来源优先级」声明（以 `src/` 为准）。章节编号全程未改（`doc/api_guide.md` 按"第 N 节"引用）。
- **`doc/api_guide.md` 与源码对齐**：约 620 → 约 1100 行，修掉会让人写出**编译不过**的代码的描述（错误的方法名/签名/返回类型），补齐 `pay/v3` 的验签+解密与下单、`virtualpayment` 改名后的新方法名、`miniprogram` 的 25 个子模块、`work` 的 15 个子模块、`credential` 的 `invalidate`/`forceRefresh`、`util/http` 的超时表与 `initDefaultClient` 严格模式等；另补上**媒体下载限额** API（`getMediaWithLimit` / `getMediaToFileWithLimit` / `max_*_bytes` / `maxBytesFor`，这几个常量过去在指南里完全没出现）与 `setTimeouts`。
- **去掉一处测试基建重复**：`src/openplatform/account/mod.zig` 测试里自造的 `RecordingTransport`（为断言"实际发出的请求体"而复制的一份）已删除，改用 `MockTransport` 新增的 `payloads` / `payloadAt`。

### Tests

- 测试总数 1331 → **1408**（fuzz 目标 5 → 8；另 1 条为环境相关 skip）。

## [0.8.0] — 2026-10-08

### Fixed

- **`miniprogram/order` 的 `State` 枚举缺官方第 6 个值 → 真实响应必然 `DecodeError`**：官方 `order_state` 有 6 个取值（`(6) 资金待结算`），实现只到 `refund = 5`。`State` 是**穷举**枚举，而 `std.json` 对整数枚举走 `std.enums.fromInt(...) orelse error.InvalidEnumTag` → 只要订单处于「资金待结算」，`get_order` / `get_order_list` 就 **100% 解析失败**（既有 mock 夹具只造过 1/2，故测试全绿）。现补 `settled = 6`，并声明为**非穷举**（`enum(u8) { …, _ }`）：`std.enums.fromInt` 对非穷举枚举接受任意 tag，上游将来再新增状态值也不会让整条查单链路失败。
- **`miniprogram/order` 三处「静默产出非法或语义被锁死的请求体」**（同一类：mock 夹具照实现写，测试测不出）：
  - `uploadShippingInfo`：官方把 `upload_time` 与 `payer.openid` 标为**必填**，而这两者默认是空值且序列化器会跳过空值 —— 裸构请求会静默发出缺必填字段的请求体（微信侧回 `10060014` / `268485216` / `268485195`）。现改为 **fail-closed**：缺任一必填字段直接 `error.InvalidArgument`（与 `SendTextRequest` 空 content 的口径一致）。
  - `getShippingOrderList` 的 `pay_time_range`：官方两个子字段都是「不填有默认语义」（`begin_time` 不填 = 从 0 开始，`end_time` 不填 = u32 最大值），而实现**恒把整个键写成 `{0,0}`**，等于把区间锁死成 `[0,0]` → 只想按 `openid` / `order_state` 查询时会拿到空列表。现改为「未设置则整键省略，子字段非 null 才写出」。
  - `getShippingOrderList` 的 `page_size`：官方默认 **100**，实现恒写 `0`。现 `0` 视为「未设置」→ 省略该键。
  - 另外 `ShippingItem` 补官方存在的 `goods_desc` 与 `contact`（此前因 `ignore_unknown_fields` 而**静默丢字段**）。
- **两条并发测试此前「永远不可能失败」**：`src/cache/redis.zig` 与 `src/cache/memcache.zig` 的
  *「多线程并发 set/get 不同 key 全部正确」* 里 worker 签名是 `!void` —— 而 `std.Thread.spawn`
  对返回 error union 的线程函数只 `std.debug.print` 错误名然后丢弃（`std/Thread.zig`），
  `join()` 观察不到任何失败；主线程 join 之后也没有终断言（memcache 侧只验了「锁没泄漏」）。
  也就是说并发读写全错也会 PASS。现改用仓库既有的正确范式（`std.atomic.Value(bool)` 坏标志 +
  `go` 起跑标志 + join 后断言，同 `redis` 连接池并发测试与 `memory` 并发写表测试）。
- **两组凭据的缓存读取存在「借用切片」窗口期（潜在 UAF）**：`DefaultAccessToken` / `DefaultJsTicket` /
  `WorkAccessToken` / `WorkJsTicket` 四个获取器原先都有**两条**有问题的路径：① 锁外 `cache.get` 后
  才 `dupe`；② "加锁双检"分支是**先 `unlock` 再 `dupe`**。而 `Cache.get` 的契约是"返回**借用**切片，
  有效期只到该 Cache 实例的下一次写操作"（`src/cache/mod.zig`）—— 并发的 `invalidate` / 回源回写一旦
  落在窗口内，`dupe` 就是在读已释放内存（Debug 可能崩，ReleaseFast 是 UB）。
  现统一为私有 helper `readCachedCopy`：**取借用 + 深拷贝整体在临界区内完成**（代价是一次互斥量
  acquire，相对随后必然发生的 HTTP RTT 可忽略）；"重新加锁双检"分支本就靠 `defer unlock` 持锁到返回，
  补上说明注释即可。**残留面已记入 `docs/OPEN_ITEMS.md`**：锁是每个凭据对象自带的，若**另一个**
  凭据实例或宿主其它模块共享同一个 `Cache` 实例并并发写同一 key，跨实例仍无互斥（彻底解决需要给
  `Cache` 增一个"返回所有权副本"的 vtable 方法，属公开面变更，未做）。
  注：数据竞争无法在单测里确定性复现，故本次**未加**回归测试（加了也只能是永过的烟测）——改动的
  依据是代码审查 + 既有并发用例（`default_access_token` 的 worker 内 `std.debug.panic` 口径）仍全绿。
- **测试端口分配存在 probe-then-bind 竞争（并发跑测试时的假红根因）**：`findFreePort` 此前是「在 20000–65000 里随机挑一个端口 → `listen(…, .{ .reuse_address = true })` 探测 → 立刻关闭 → 让调用方自己去绑」，而且这份实现被**复制了三份**（`cache/net.zig` / `cache/redis.zig` / `cache/memcache.zig`）。两个问题叠加：① 探测与真正绑定之间是完整的 listen→close→rebind，窗口内别的进程能抢走端口；② 探测用了 `reuse_address = true`，POSIX 上它**同时打开 `SO_REUSEPORT`**，于是"探测成功"根本不是独占证据——两端都能绑上、内核把连接分摊，某一方的 `accept` 永远等不到请求而挂死（`AGENTS.md` 记载过实测挂死 14 分钟）。现统一收敛到 `cache/net.zig` 的 `pub fn findFreePort`，改为**绑端口 0 让内核原子分配、再读回实际端口**（`Server.socket.address`），探测环节整个消失；`redis` / `memcache` 的私有副本删除并改用共享实现。**另外把 7 处假 server 的 `reuse_address = true` 全部改为 `false`**（`cache/{redis,memcache,net}.zig`）——这才是 `AGENTS.md` 的既定纪律，此前是实际实现与文档相悖。残留说明：关闭 → 调用方重绑之间仍有极小窗口（不是零），彻底消除需要让 `findFreePort` 直接交回 listener，已写进该函数的文档。

### Changed

- **`miniprogram/order` 公开面类型变更（下游会编译失败）** —— 为表达官方「不填」语义：
  - 字段 `GetShippingOrderListRequest.pay_time_range`：`TimeRange` → `?TimeRange`（`null` = 整键省略）
  - 字段 `TimeRange.begin_time`：`i64` → `?i64`（`null` = 不填，从 0 开始）
  - 字段 `TimeRange.end_time`：`i64` → `?i64`（`null` = 不填，视为 u32 最大值）
- **CI 补齐仓库纪律里缺的两项**（`.github/workflows/ci.yml`）：① 增加 *「Run Unit Tests (all optimize modes)」*，跑 `ReleaseSafe` / `ReleaseFast` / `ReleaseSmall` —— 此前 CI **只跑 Debug**，而"四种优化模式都过"是仓库明写的纪律（release 模式独有的 `page_allocator.ptr == null` / 指针同一性折叠问题过去只在本地手工发现）；② 增加 *「Build & run auxiliary targets」*，跑 `zig build live-probe-test` / `bench` / `live-probe` —— `src/live_probe.zig` 与 `src/util/benchmark.zig` 是两个独立 root module，`zig build` 与 `zig build test` 都覆盖不到，它们的编译错误此前进不了门禁。

### Tests

- 测试总数 1326 → **1331**（其中 fuzz 测试 5 条；另 1 条为环境相关 skip）。

## [0.7.0] — 2026-10-08

### Fixed

- **`virtualpayment` 投诉 / 上传 / 签名三组接口的字段名与官方契约不符（其中两个接口此前完全不可用）**：对照微信官方「小程序虚拟支付」文档逐个核对本模块全部请求 / 响应结构，修掉 8 处字段名或字段形态错误。这些错误在真实调用时表现为 `DecodeError`（响应字段对不上）或 `268490002`（请求参数字段错误）；而此前的 mock 夹具是照错误实现写的，所以当时的全量测试全绿也没暴露：
  1. `get_complaint_list`：请求分页字段官方为 `offset` / `limit`（**非** `page` / `page_size`，且官方标注**必填**）；响应列表字段官方为 `complaints`（**非** `complaint_list`）。
  2. 投诉单元素结构：官方远不止旧 `ComplaintInfo` 的 3 个字段 —— 改为 `ComplaintItem`（16 字段 + 3 个子结构 `ComplaintOrderInfo` / `ComplaintServiceOrderInfo` / `ComplaintMedia`）；其中 `create_time`（时间戳）官方实为字符串时间 `complaint_time`，`state` 官方实为枚举字符串 `complaint_state`。
  3. `get_complaint_detail`：详情在 `complaint` 对象里，**不在顶层**（原实现读顶层 `complaint_id` / `state`，永远取不到）。
  4. `get_negotiation_history`：补官方必填 `offset` / `limit`；响应补 `total` 与 `history[]`（新类型 `NegotiationHistory`）。
  5. `response_complaint`：补 `response_images`（图片文件 ID 列表，取自 `upload_vp_file` 返回的 `file_id`；官方标为**必填**，故为空时也写 `[]` 而非省略）。
  6. `upload_vp_file`：请求体原为 `{"env":1}`，缺官方必填的图片内容 —— 补 `base64_img` / `img_url` / `file_name`（**该接口此前不可能成功**）。
  7. `get_upload_file_sign`：请求体原为 `{"env":1,"file_id":"…"}`，官方字段是 `wxpay_url` / `convert_cos` / `complaint_id`；响应补 `cos_url`（**该接口此前不可能成功**）。
  8. 附带：`query_withdraw_order` 响应补 `fail_reason`，并给 `withdraw_success_timestamp` 加 string / number 双形态解析（官方标为 string、Go 参考与既有夹具为 number）；`ComplaintItem` / `ComplaintMedia` 的字段名严格照官方（无 Go 参考兜底）。
- **`virtualpayment` 序列化器会吞掉 `offset=0`**：本模块用「零值省略」近似 Go 的 `omitempty`，但 `offset` / `limit`（`get_complaint_list` / `get_negotiation_history`）与 `response_images`（`response_complaint`）都是官方**必填**字段 —— 首屏 `offset=0` 被省略后会直接触发 `268490002`，空图片列表被省略同样如此。新增 `isAlwaysWritten`，让这三个字段即使取「零值」（`0` / `[]`）也写进请求体。
- **`tcb` 解析器读不到微信真实响应（两个接口 100% 不可用）**：`DownloadedFile.file_id` 对应的真实 JSON key 是 `fileid`（不是 `file_id`），`Pager` 的 key 是 PascalCase 的 `Offset` / `Limit` / `Total`（不是全小写）—— 原实现在真实响应上必然 `DecodeError`。现给两者补 `jsonParse` 钩子（`DownloadedFile.jsonParse` / `Pager.jsonParse`）做大小写不敏感收取，**公开字段名保持不变**；并给本模块唯一的解析入口 `parseParsed` 补上 `.ignore_unknown_fields = true`（与全仓纪律一致，避免上游加字段即 `DecodeError`）。

### Changed

- **`virtualpayment` 公开 API 改名 / 删除（下游会编译失败）** —— 为对齐官方契约，以下旧符号已改名或删除：
  - 字段 `GetComplaintListRequest.page` → `GetComplaintListRequest.offset`
  - 字段 `GetComplaintListRequest.page_size` → `GetComplaintListRequest.limit`
  - 字段 `GetComplaintListResponse.complaint_list` → `GetComplaintListResponse.complaints`（元素类型也由 `ComplaintInfo` 变为 `ComplaintItem`）
  - 类型 `ComplaintInfo` → `ComplaintItem`（字段集合大幅扩充）
  - 字段 `ComplaintInfo.complaint_id` → `ComplaintItem.complaint_id`
  - 字段 `ComplaintInfo.create_time` → `ComplaintItem.complaint_time`（类型 `i64` → `[]const u8`）
  - 字段 `ComplaintInfo.state` → `ComplaintItem.complaint_state`（类型 `i64` → `[]const u8`）
  - 字段 `GetComplaintDetailResponse.complaint_id` 与 `GetComplaintDetailResponse.state` → 合并为 `GetComplaintDetailResponse.complaint: ?ComplaintItem`（详情整体进 `complaint` 对象）
  - 字段 `GetUploadFileSignRequest.file_id` → **删除**，改用 `GetUploadFileSignRequest.wxpay_url`（并新增 `convert_cos` / `complaint_id`）

### Added

- **`virtualpayment` 新公开类型**：`ComplaintItem`、`ComplaintOrderInfo`、`ComplaintServiceOrderInfo`、`ComplaintMedia`、`NegotiationHistory`；`QueryWithdrawOrderResponse.jsonParse`（双形态字段兼容入口）、`UploadVPFileRequest.base64_img` / `img_url` / `file_name`、`ResponseComplaintRequest.response_images`、`GetUploadFileSignResponse.cos_url`、`GetNegotiationHistoryResponse.total` / `history`。
- **公开 API 真实调用测试补齐（覆盖 `transport_ctx` / 解析钩子 / URL 常量等此前从不被调用的声明）**：按仓库自带的 AST 提取器（`tools/api_surface.zig`）口径复核，全仓 **983 个顶层 `pub fn`** 中一度有 **186 个**（粗口径：函数名从未出现在任何 `test` 块里）从未被调用 —— 而 Zig 是**懒分析**，未被调用的函数体根本不参与编译。已实际踩雷：`Subscribe.getCategory` 的返回类型内联了一份与函数体不同源的匿名 struct，**一被调用就编译失败**，而 `zig build` 全绿。本轮为每个零调用公开 API 各补一条真实调用测试（mock transport），并在收尾时改用更严的复核口径（全仓范围内按「`叶名(` 调用点计数」统计，排除字段声明与文档引用）：**当前非 `main` 的顶层 `pub fn` 零调用数 = 0**（三个 `main` 分别由 `zig build run` / `zig build live-probe` / `zig build bench` 覆盖）。收尾复核另外揪出并补测了 7 个此前的漏网者：`Pay.getOrder` / `Pay.getRefund` / `Pay.getNotify`、`DataCube.getArticleSummary` / `DataCube.getInterfaceSummary`、`URLLink.query`、`Ocr.plateNumber`，以及 v3 的默认 Io 入口 `pay.v3.notify.verifySignature`（此前的 `verifySignatureWithIo` 有测试，而默认入口没有）。

- **手写 JSON 编码收敛：最后 7 处「调用方值被裸插进 JSON 请求体」的站点迁到 `util/json.zig`**：新增多字段 helper `stringFieldsObject`（含 `pub const StringField`，字段名与值都过 RFC 8259 转义，正常值下输出与手写 `allocPrint` **逐字节一致**）；迁移 `openplatform/context/access_token.zig`（component token / authorizer token 两处三字段体）、`openplatform/account/mod.zig`（`createOpenAccount` / `getOpenAccount` 单字段 + `bind` / `unbind` 双字段，共 4 处）、`officialaccount/datacube` 与 `miniprogram/analysis` 的 `begin_date` / `end_date` 体。此前这些位置的值一旦含 `"` 或 `\x00`–`\x1F` 控制字符就会拼出非法 JSON（历史上 `tcb` 的 query、`msg_sec_check` 的 content 就出过这类事故）。全仓扫描确认：`"key":"{s}"` 形态在 `src/` 内**已不再命中任何发往微信的请求体**，其余命中均为 mock 响应夹具、HTTP 头、`{d}` 数字插值，以及调用方自带 JSON 片段的契约点（`urlscheme` 的 `jump_wxa`、`draft.add` 的 `articles_json`、`subscribe`/`message` 的 `data` —— 这些**不能**转义，转了反而破坏契约）。

### Tests

- 测试总数 1157 → **1326**（其中 fuzz 测试 5 条；另 1 条为环境相关 skip）。

## [0.6.0] — 2026-10-08

### Fixed

- **`nonce_str` 在优化构建下会重复（真实缺陷，release 模式测试挖出）**：`util/util.zig` 的 `randomStrWithIo` 原用纳秒时间戳低 32 位播种 PRNG，而 macOS 上 real clock 只有 **1µs 粒度**——ReleaseSafe/ReleaseFast/ReleaseSmall 下**同一微秒内的两次调用会产出完全相同的 nonce**（实测旧实现 2000 次连续调用有 1764 次碰撞，新实现 0 次），削弱了 nonce 的防重放意义，影响 `pay/{order,refund,transfer,redpacket}`、`pay/v3/signer`、`officialaccount/js`、`work/jsapi`。现改为 `io.random`（`std.Random.IoSource`）取熵；函数签名、长度与字符集契约不变。配套把 7 处"冻结时钟"测试夹具改为注入**确定性 `random`**（断言仍验证"nonce 取自注入的 io"），并删掉此前为绕开计时竞争而加的 `sleep`。
- **`Allocator.ptr` 比较属 UB**：`std/mem/Allocator.zig` 明确写着该字段在无状态分配器下可能是 `undefined`、"任何比较都可能导致非法行为"（`page_allocator`/`smp_allocator`/`c_allocator` 均如此）。`util/http.zig` 的 `sameAllocator` 改为三级判定：`vtable` 不等即不同 → 可命名的无状态单例按 `vtable` 判等（不触碰 `ptr`）→ 其余才比 `ptr`；`initDefaultClient` / `defaultClientAllocatorMatches` 的文档补充"best-effort"限制。fail-closed 语义未削弱（两个不同 `ArenaAllocator` 仍判为不一致）。
- **ReleaseSafe/ReleaseFast/ReleaseSmall 下测试失败**（Debug 全绿）：三处用例依赖"`page_allocator` 与 `testing.allocator` 天然不同"与"`@intFromPtr(&局部变量)`"这类 release-sensitive 行为；已改为显式构造可区分的分配器与指针同一性断言。另全仓清掉 8 处同类 `@intFromPtr` 指针同一性写法（保留 2 处"同一对象内偏移量"的正当用法）。

### Added

- **HTTP 客户端超时（P0，默认非零）**：`HttpClient` 新增 `connect_timeout_ms`（默认 **10s**）与 `read_timeout_ms`（默认 **30s**）及 `setTimeouts()`；`0` = 不限（逃生阀）。此前**一行超时都没有**——对端半死会让调用线程永久挂起（生产上已发生过同类出站挂死）。实现方式是给 `std.http.Client` 套一个**覆写了 `operate` / `netConnectIp` 并逐项转发调度/取消族的 `Io`**（`std` 未提供 `net_connect` 操作，非阻塞 connect + `poll` 自行实现）；超时后连接**不进池**（有断言）。transport/mock 路径不套超时并在文档写明。新错误：`error.ConnectTimeout` / `error.ReadTimeout`（注：Windows 上建连超时暂不生效，DNS 查询不受 connect 超时约束）。
- **微信支付 v3 回调验签层（P0，安全）**：此前只有 AES-GCM 解密，**没有验签**。现补齐：`Wechatpay-{Signature,Timestamp,Nonce,Serial}` 头提取、待签名串 `timestamp\nnonce\nbody\n` + RSA-SHA256 验签（复用 `util/rsa.zig`，未手写 RSA）、时间戳窗口（默认 ±300s，i128 差值防溢出）、签名探测流量按失败处理、**平台证书管理**（`GET /v3/certificates` + APIv3 密钥 GCM 解密 + 按 serial 缓存 + 未命中重拉一次应对轮换 + 失败保留旧缓存）、公钥模式（`PUB_KEY_ID_`）。新增 `NotifyVerifier.verifyAndDecrypt(headers, body)` 串联入口；原纯解密函数签名不变。
- **v3 统一下单 / 查询 / 关单**：`POST /v3/pay/transactions/jsapi`（返回 `prepay_id`）、`GET /v3/pay/transactions/out-trade-no/{no}?mchid=`、`POST .../close`（204 无包体视为成功）。此前 v3 只有"prepay_id → 前端调起签名"，没有下单端点。
- **小程序域 live probe**：新增 `mp.operation.domain`（`/wxa/getwxadevinfo`）与 `mp.subscribe.templates`（`/wxaapi/newtmpl/gettemplate`）两个只读探针（只需 appid+secret）；`code2session` 因需要一次性真实 `js_code` 而**不做探针**（已在注释说明）。

### Fixed

- **`Subscribe.getCategory` 无法编译（懒分析陷阱）**：返回类型与 `parseFromSlice` 里各写了一份**结构相同的匿名 struct**，Zig 视其为不同类型 → 该公开 API **一旦被调用就编译失败**，而 `zig build` 引用它不报错。现提取为具名 `CategoryList` 并补真实调用测试（公开面签名文本随之变化，见 Changed）。
- **`code2Session` 绕过 `setTransport` 且零测试**：它原先直接 `getDefaultClient()`，因此无法被注入测试（这正是"全仓零测试"的原因）；现走模块内 `httpGet`，并补齐测试（正常解析、`40029` 错误码记入 `lastErrorDetail` 通道、`js_code` 转义、非 JSON 响应、secret 不泄漏）。
- **GET query 参数转义纪律（22 处）**：`officialaccount/{oauth,user,material}`、`work/{oauth,externalcontact,addresslist,kf,appchat,robot,material}`、`openplatform/context/auth` 的用户可控参数（`code`/`openid`/`next_openid`/`refresh_token`/`cursor`/`userid`/`chatid`/`open_kfid`/`media_id`/`key`/`biz_appid`/`state`/`redirect_uri`）统一走 `util_uri.queryEscape`；并更正 2 处与实现矛盾的文档注释。**刻意保留**：`customerservice` 的 `kf_account`（契约格式含 `@`，Go 参考也不转义，转义反而破坏既有逐字节断言）、pay v3 的**路径段**（非 query，需 Go `url.PathEscape` 语义的独立编码器，列为待办）、各类签名原文串（转义会算错签名）。
- **`sendWithHeaders` 非 2xx 不再丢状态码/响应体**：改为把微信形态的错误体写进 `lastErrorDetail()` 通道并打一条含状态码与截断 body 的 warn（URI 去掉 query，避免泄漏 `access_token`）；顺带修掉 `response.bodyErr().?` 在 `Content-Length` 定界响应上必然 panic 的隐患。

### Changed

- **Zig 0.17.0 弃用别名清扫（838 处，机械替换、语义逐字等价）**：`std.mem.indexOf*` → `find*`（439）、`std.fmt.allocPrint` → `Allocator.print`（278）、`std.fmt.bufPrint` → `std.mem.print`（35）、`std.ArrayListUnmanaged` → `std.ArrayList`（63）、`std.mem.copyForwards` → `@memmove`（3）、`std.fs.path` → `std.Io.Dir.path`（5）。**字段类型文本变化**：`Redis.idle`（`std.ArrayListUnmanaged(*Conn)` → `std.ArrayList(*Conn)`，同一类型的改名）。
- **`build.zig` 三处适配 0.17.0**：`addDirectoryArg`（已弃用）→ `addDirectoryArg2`；`addFmt` 覆盖范围加入 `tools/`；给 `live-probe` 加 `Run.addPassthruArgs`，于是 **`zig build live-probe -- --strict` 现在真的会转发**（此前注释断言"不可能"，已更正）。

## [0.5.2] — 2026-10-04

### Changed

- **适配 Zig 0.17.0 正式版**：0.17.0 把 `Io.Operation` 的 `net_read` 载荷由 `usize` 改为 `Stream.ReadResult`，本仓两处受影响代码已适配——`cache/net.zig` 的超时读取器改为取 `res.data_len`；`util/http.zig` 的假 server 不再调用 `Stream.read`（该函数在 0.17.0 下无法实例化：其实现以 `const rc, _ =` 解构具名结构体），改为直接走 `io.operate(.{ .net_read = … })`。
- **工具链钉版统一为 `0.17.0` 正式版**：`.github/workflows/ci.yml` 的 4 个 job 改为从 `ziglang.org/download/0.17.0/` 下载 `zig-<plat>-0.17.0`（此前是 `builds/` 下的 dev 快照）；`AGENTS.md` / `README.md` / `CONTRIBUTING.md` / `docs/UPGRADING.md` 同步。**注意：更早的 dev 快照（如 `0.17.0-dev.2151`）已无法编译本仓**。

## [0.5.1] — 2026-09-24

### Changed

- **`cache/net.zig`（新）：两个缓存后端的网络工具共享化**——`SocketReader`（支持 `recv_timeout_ms` 的读取器）与 `resolveHost`（IPv4/IPv6/域名解析）原在 `redis.zig` 与 `memcache.zig` 各有一份等价实现，现收敛到 `src/cache/net.zig`（`pub fn SocketReader(comptime backend) type` + `pub fn resolveHost`），两处重复代码约 205 行清除。**字段类型变化**：`Memcache.timeout_reader` 的类型由 `?SocketReader` 变为 `?net.SocketReader(.memcache)`（语义与默认值 `null` 不变）。
- **日志分域**：`cache/redis.zig`、`cache/memcache.zig`、`cache/net.zig`、`util/mtls_openssl.zig` 的告警改用 `std.log.scoped`（`.zwechat_redis` / `.zwechat_memcache` / `.zwechat_mtls`），宿主可用 `std_options.log_scope_levels` 单点静音；日志文本与级别未变。

- **`src/util/default_io.zig`：进程级私有默认 Io**。`std.Io.Threaded.global_single_threaded` 与 `std.Options.debug_io` 的默认值指向**同一个非线程安全实例**，而 test runner 用它承载 stdio 协议——库代码与运行器共用它存在隐患。现提供仓库自己的进程级单例（`pub fn io()`，懒初始化、永不 deinit），并把全仓 **59 处**默认 io 与 **34 处** `debug_io` 切到它（测试块内改用 `std.testing.io`）。语义与可注入性不变。

### Added

- **fuzz 真实语料**：`util/pkcs12.zig` 与 `util/xml.zig` 的 fuzz 用例接入 `std.testing.FuzzInputOptions.corpus`（1683 字节真实 P12 + 两个真实回调 XML）。机制上 corpus 元素在**非 fuzz 模式**下会被原样跑一遍断言，因此它同时是"真实样本回归"。配套修了两处会让语料失效的坑：PKCS#12 的 `fuzz_max_len` 由 512 提到 2048（否则 1683 字节种子被静默截断为 0）、口令改为独立输入段（否则真实 P12 永远走 `BadPassword` 早退）；各加一条**布局哨兵测试**回放种子，防止 Smith 权重与读取顺序错位（初版即错位，被哨兵抓出）。
- **CI 新增 `api-surface-windows` job**：在 `windows-latest` + Git Bash 下跑 `zig run tools/api_surface.zig` 并与 `api/surface.txt` 对账——API 面提取器（`std.zig.Ast` 遍历、路径分隔符、CRLF）此前从未在 Windows 上验证过。

- **`std.testing.expectEqualDeep` 第二批（29 处）**：继续在 `work/{kf,addresslist,externalcontact}` 与 `officialaccount/user` 把解析结果改为整体比较，覆盖叶子值数普遍翻倍（如 `getServicerStatistic` 3→19、`getContactWay` 7→27、`getLinkedCorpUser` 6→14、`getGroupChatStat` 3→14）。含 2 处负向验证（未下发字段被断言为默认值，失败时打印嵌套路径）。顺带补上一处**测试覆盖漏洞**：`getUpgradeServiceConfig` 的 `member_range.department_id_list` 此前从未被断言。

### Tests

- **`std.testing.expectEqualDeep` 强化解析类断言（15 处）**：`officialaccount/user`、`work/{addresslist,externalcontact,kf}` 的解析结果由"逐字段断言"改为整体结构比较，失败时会打印字段路径——覆盖字段数从每例 3–24 个提升到 8–373 个（例如 `SyncMessage` 的 41 个叶子字段、`UserInfo` 的 17 个字段），新增字段从此自动进入断言范围。含 1 处负向验证（故意给未下发字段填错值，确认能打印 `Field … incorrect`）。

## [0.5.0] — 2026-09-24

### Changed

- **移除第三方 Zig 依赖 `httpz`（zhttp）**：该依赖只为微信支付 **v2** 的 mTLS（客户端证书）服务，却把 OpenSSL + libc 链接到**所有**构建目标（lib / exe / test / bench / examples），使每个消费者都被迫背 C 依赖；现改为仓库内自建、按构建开关启用。
- **mTLS 改为 `-Dmtls` 可选，默认关闭（默认 `false`）——破坏性变更**：默认构建**零 Zig 包依赖、零 C 依赖**（不链 OpenSSL、不链 libc、构建期不联网取依赖）。默认（`-Dmtls=false`）下调用 `util.http.postXMLWithTLS` 返回 `error.MtlsNotEnabled`。**使用微信支付 v2 且配置了 `root_ca`（mTLS）的下游必须显式加 `-Dmtls=true`**（`zig build -Dmtls=true`），迁移步骤见 `docs/UPGRADING.md`。

### Added

- **`src/util/mtls.zig`**：仓库内自建的 OpenSSL 桥——运行时用 `std.DynLib` 加载 `libssl`/`libcrypto`，手写 extern 函数指针，**不需要头文件 / `translateC` / `linkSystemLibrary`**；`-Dmtls=true` 时 `postXMLWithTLS` 走该实现，用商户 PKCS#12 证书完成 mTLS POST。
- **CI**：新增"默认产物未链接 OpenSSL"的回归检查（防止 C 依赖悄然回归），并新增一个 `-Dmtls=true` 的编译 job。
- **响应体硬上限**：`util/http.zig` 的 `HttpClient.max_response_bytes`（默认 `default_max_response_bytes` = 16 MiB，`0` = 不限量），覆盖 `get`/`post`/`postJSON`/`postXML`/`postMultipart` 与 mock transport 路径；先按 `Content-Length` 预判（声明超限则一个字都不读），再边读边判，超限 `error.ResponseTooLarge`。
- **带头请求的传输入口**：`HeaderTransport` / `HttpResponse` / `HttpClient.requestWithHeaders` / `sendWithHeaders` / `postWithHeaders` / `setHeaderTransport`——`pay/v3/refund.zig` 与 `pay/v3/transfer.zig` 改用它（签名仍走 `pay/v3/signer.zig`），全仓对 `std.http.Client` 的直接构造收敛到 `util/http.zig` 一处。
- **fuzz 测试（5 个）**：`util/xml.zig`、`util/asn1.zig`、`util/pkcs12.zig`、`util/json.zig`、`util/uri.zig` 各一个 `std.testing.fuzz` 用例（`zig build test --fuzz=<N>`；普通测试下只做零输入冒烟）。**首次引入即发现 3 个真实缺陷，见 Fixed。**
- **`util/sync.zig` 的 `defaultIo`**、**`cache/memory.zig` 的 `Memory.io` 字段与 `createWithIo()`**、**`util/mtls.zig` 的 `max_head_bytes`**（64 KiB）。

- **`Options.connect_timeout_ms`（redis / memcache，默认 `0` = 不超时）**：补上"建连超时"这一缺口——`recv_timeout_ms` 只约束单次读取，对端黑洞时 TCP 握手仍可能阻塞到内核上限；配置后超时会放弃本次操作且**不创建/不池化连接**。
- **Io 注入补全（生产路径不再取全局单例）**：`officialaccount/message.Reply`、`officialaccount/js.Js`、`pay/{order,transfer,refund,redpacket}`、`work/jsapi.Js` 新增可注入的 `io` 字段；`pay/v3/signer.buildAuthorizationHeaderWithIo` 供签名链路注入 io。至此**生产代码里已无 `getCurrTS()` / `randomStr()` / `std.Options.debug_io` 的直接调用**（残余仅在测试块内）。

### Fixed

- **`util/uri.queryEscape` 堆越界写（fuzz 发现，内存安全）**：容量按 1 倍预留却用 `appendAssumeCapacity` 写入最多 3 倍字节——Debug/ReleaseSafe 下 panic、ReleaseFast 下堆溢出；受影响面包括 OCR 的 `img_url`、网页授权 / 开放平台 / work 的 `redirect_uri`、datacube 查询串。已改为按 `3 *| s.len` 预留并换用自动扩容的 `append`，并补"最坏情况输入"回归测试。
- **cache TTL 取时改用 `Clock.boot`（计入系统休眠）**：`cache/memory.zig` 原先用 `Clock.awake`，它**排除**系统休眠时间——笔记本合盖/容器冻结数小时再唤醒后 `expire_at_ns` 不前进，缓存里会继续用微信侧**已过期**的 access_token。纯耗时测量（连接池等待、测试计时）仍保持 `.awake`。
- **PKCS#12 的 PBKDF2 迭代次数加上限（DoS 面）**：`iteration_count` 完全取自文件内容，此前一个畸形/恶意 P12 只要把它写成大值就能让解析长时间占用 CPU；现 `> 5_000_000` 直接 `error.UnsupportedPbe`（并覆盖长度 0/超 4 字节的畸形 INTEGER）。
- **`util/xml.parse` 接受空标签名（fuzz 发现）**：`<>` / `<></>` 曾被"解析成功"并返回空 `root_name`；现 root 与子元素标签名为空一律 `MalformedXml`。
- **`util/json.appendEscapedString` 对非法 UTF-8 产出非法 JSON（fuzz 发现）**：合法 UTF-8 仍逐字节透传；非法字节改为 `\ufffd`（与 Go `encoding/json` 一致），保证 `'"' ++ escaped ++ '"'` 必能被 `std.json` 读回。
- **`util/crypto.pkcs5Pad` 错误集不一致**（编译门升级后暴露）：声明 `Allocator.Error![]u8` 却调用了可能返回 `InvalidArgument` 的 `pkcs7Pad`；抽出无校验内核后两个公开函数签名与错误集保持不变。
- **multipart 与请求头注入面**：`postMultipart` 的字段名/文件名按 RFC 9110 quoted-string 转义，控制字符（含 CR/LF）与空名/含冒号的头名一律 `error.InvalidArgument`（ReleaseFast 下 std 不做该断言）。
- **cache 主机解析**：`redis`/`memcache` 各自手写的 IPv4 解析（两份重复、不支持 IPv6）换成 `std.Io.net.IpAddress.parse`（IPv4/IPv6 字面量，含 `[v6]:port`），域名走 `net.HostName.lookup`；非法输入仍 `InvalidAddress`。注意实测结论：**`IpAddress.resolve` 不是 DNS**（它只多支持 IPv6 作用域后缀），DNS 必须用 `HostName.lookup`。

### Changed

- **Io 注入（继续收敛全局单例）**：`util/time.getCurrTSWithIo`、`util/util.randomStrWithIo`、`util/rsa.ed25519GenerateKeyPairWithIo` 新增（旧函数保留并委托，标注 deprecated，便于分批迁移）；`officialaccount/material.Material`、`officialaccount/server.Server`、`work/material.Material`、`pay/v3/order.OrderV3` 新增可注入的 `io: std.Io` 字段（默认 `std.Io.Threaded.global_single_threaded.io()`，既有结构体字面量与 `init()` 调用点无需改动）；`util/benchmark.zig`、`live_probe.zig`、`examples/*.zig` 改用 `std.process.Init` 的 `io`/`arena`（取代 `std.Options.debug_io` 与手搭 arena）。
- **cache 读路径**：`redis`/`memcache` 的逐字节 `readLine` 换成 `Io.Reader.takeDelimiterExclusive`（协议帧逐字节一致）；新增 **opt-in** 的 `Options.recv_timeout_ms`（默认 `0` = 不超时，保持现状），超时会让连接被丢弃、不进池（复用既有坏连接逻辑），避免"服务端半死导致永久阻塞并占死池连接"。
- **API 面门禁升级为 AST 解析**：`tools/api_surface.zig`（基于 `std.zig.Ast`）取代 `tools/api_surface.awk` 作为快照生成器（awk 保留作交叉校验参考），新增 `zig build api-surface` 步骤；快照新增 **`sig` 行**（函数签名：参数类型 + 返回类型），补上了此前"只记函数名、改参数/返回类型不触发门禁"的漏报面（实测：改参数类型旧工具无差异、新工具判红）。快照条目 6464 → **7418**（+944 条 `sig`），**无条目丢失**（与 awk 输出逐行 diff 为零差异）。

### Notes

- **`SpinMutex` → `std.Io.Mutex`（真阻塞的 futex 实现，不再自旋烧 CPU）——公开字段类型变更**：`SpinMutex.state`、`Memory.mutex`、`Memcache.mutex`、`Redis.pool_mutex`、`DefaultAccessToken.lock`、`DefaultJsTicket.lock`、`WorkAccessToken.lock`、`WorkJsTicket.lock`、`Context.token_mutex` 的锁字段类型均由 `SpinMutex` 改为 `std.Io.Mutex`（相关结构体新增可注入的 `io` 字段）。`util/sync.zig` 的 `SpinMutex` **保留为兼容层**（零参数 `lock()`/`unlock()`/`tryLock()` 语义不变，内部走 `lockUncancelable`），未迁移的调用点不受影响。
- **测试编译门升级为声明级**：`src/test_runner.zig` 的 `_ = mod;` 全部改为 `std.testing.refAllDecls(mod)`——从"文件级可达"提升到"每个顶层声明都被语义分析"，用于提前暴露"懒分析陷阱"类问题（已借此修掉上一条 Fixed）。
- **hex 编码统一到 `std.fmt.bytesToHex`**：`util/crypto.zig`、`util/signature.zig`、`officialaccount/js/mod.zig`、`miniprogram/virtualpayment/mod.zig`、`util/http.zig` 的 `generateBoundary` 共 5 处手写字符表/循环删除（公开签名与输出大小写逐处核对未变）。
- **重定向全量改走 `std.http.Client` 原生能力**：删除约 134 行手写（`ManualGetResult`、自写跳数循环、`isRedirectStatus`、`resolveRedirectUri`、sink 的 `accepts`），改由 `RedirectBehavior.init(n)` + `receiveHead` 处理（RFC 3986 解析、跨域换连、303/301+POST 改写 GET 均由 std 完成）；对外错误名经 `mapRedirectError` **保持兼容**（`TooManyRedirects` / `HttpStatusNotOk` / `InvalidRedirectLocation`）。行为变化：协议相对 `Location`（`//host/path`）现在会被跟随；`ws`/`wss` 目标在连接建立后才被拒绝。
- **`util/mtls.zig` 的响应解析改走 std 公开解析器**（`Response.Head.parse` + `http.Reader.bodyReader`）：删除 73 行手写的 status/header/chunked 解析；`buildRequest` **保留**（std 无自定义 TLS 后端入口，客户端证书场景必须自写请求字节）。行为收紧：超过 64 KiB 的 head、冲突的 `Content-Length`、obs-fold 续行、畸形/溢出 chunk 一律拒绝。

### Notes

- **建议迁移**：v2 退款 → `pay/v3/refund.zig`，v2 转账 → `pay/v3/transfer.zig`——v3 用 RSA 签名 + 普通 HTTPS，**不需要客户端证书**，因此不需要 `-Dmtls`；v2 现金红包（`src/pay/redpacket`）暂无 v3 等价物，仍刚需 mTLS（须 `-Dmtls=true`）。

## [0.4.5] — 2026-09-21

### Added

- **errcode 详情通道**：`util_error.lastErrorDetail()` / `clearErrorDetail()`——`decodeWithCommonError`/`handleFileResponse` 在 errcode != 0 时把 `errcode`/`errmsg`/`api_name` 写入线程局部零分配缓冲，消费方终于能区分 40001（token 失效）/45009（超频）/40003（openid 非法）/48001（未授权），不再只有粗粒度的 `ApiError`。`WechatError` 错误集保持不变。
- **token 失效自愈（全仓接线）**：`AccessTokenHandle`/`JsTicketHandle` 新增可选 `invalidate` 钩子（含 `DefaultAccessToken`/`WorkAccessToken`/`DefaultJsTicket`/`WorkJsTicket` 真实实现与 Context 转发），配合新增 `util/retry.zig` 的 `callApi`——取 token → 调用 → 命中 token 失效码（40001/40014/41001/42001）→ 作废缓存 → 取新 token → **只重试一次**。officialaccount / work / miniprogram 三个域的高频接口已全部接入。
- **微信支付 v3 商家转账**（`pay/v3/transfer.zig`）：发起转账 / 查询转账单 / 撤销转账 / 结果通知解密（新版 `/v3/fund-app/mch-transfer/transfer-bills`，字段以官方文档为准；Go 参考无 v3 实现）。`pay/v3/config.zig` 新增 `wechatpay_serial` 以便传加密 `user_name`。
- **媒体下载限额与落盘**：`util_http.getFollowRedirectLimited(uri, max_bytes)` / `getFollowRedirectToFile(uri, path, max_bytes)`（真流式：Content-Length 预判 + 16 KiB 分块累加，超限 `error.ResponseTooLarge`，落盘失败删除不完整文件）；`officialaccount/material` 与 `work/material` 的下载方法新增带限额与落盘变体（默认 100 MiB 安全网，图片/语音另有更严常量）。
- **启动期 HTTP 客户端初始化**：`util_http.initDefaultClient(allocator)` 进入严格模式（allocator 不一致 → `error.AllocatorMismatch`；其后 `getDefaultClient` 传错 allocator 会 `@panic`），并提供 `defaultClientAllocatorMatches` 供自查。
- **Redis 连接池**：`cache/redis.zig` 新增 `Options.max_connections`（默认 1，等价历史单连接语义）与 `pool_timeout_ms`；池锁只护空闲表、网络 I/O 全在锁外，坏连接丢弃不进池，等待有界（`error.PoolTimeout`），`redis.poolStats()` 可观测。
- **编码收敛基础设施**：新增 `util/json.zig`（`appendEscapedString`/`stringFieldObject`/`stringLiteral`）与 `util/uri.zig`（`queryEscape`，Go `url.QueryEscape` 语义），分别成为全仓唯一的 JSON 转义与 query 转义实现——原先 11 份手写 JSON escaper 与 3 份手写 QueryEscape 已收敛。
- **公开 API 面门禁**：`tools/api_surface_check.sh` + `api/surface.txt` 快照（CI 已接入）——删除/改名的公开符号必须在 CHANGELOG 里写明，否则 CI 失败。
- **可选真实接口探针**：`zig build live-probe`（env `ZWECHAT_LIVE_PROBE=1` + 凭据才联网，默认只报告、`-Dstrict` 才以 FAIL 退非零），用于发现"上游改了字段名"这类 mock 测不出的漂移。
- **文档**：新增 `docs/UPGRADING.md`（面向下游的升级速查，含 before/after 与 submodule bump 步骤）与 `docs/OPEN_ITEMS.md`（已知取舍与开放项）。

### Fixed

- **手写 JSON 拼接漏转义**（用户入参含 `"`/`\`/控制字符时产出非法 JSON）：`officialaccount` 的 menu/material/draft/freepublish/broadcast/basic/device、`work` 的 oauth/invoice/checkin/kf/msgaudit/appchat/message/robot、`miniprogram` 的 tcb/express/operation/auth/business 等站点统一改走 `util/json.zig` 或 `std.json.Stringify`；其中 `officialaccount/user.updateRemark`、`draft.update` 的 `media_id`、`invoice` 的 `card_id`/`encrypt_code`、`tcb.databaseMigrateQueryInfo` 的 `env` 属用户可控输入，修复前会直接产出非法 JSON。
- **`miniprogram/ocr` 的 `img_url` 编码语义**：由 `std.Uri.Component.formatQuery`（保留 `&`/`=`/`?`，CDN 签名 URL 会被服务端截断参数）改为 Go `url.QueryEscape` 语义，与 Go 参考逐字一致。
- **Redis 连接池超时用例的时序脆弱性**：并发负载下的线程调度延迟不再触发误报（放大 holder 命令耗时与断言的余量）。

### Changed

- **公开 API 新增**（非破坏）：`work/oauth` 等模块补齐 `setTransport`/`transport` 注入点；`pay/v3` 导出 `TransferV3` 等符号；各 Context 新增 `invalidateAccessToken`/`invalidateJsTicket`。`api/surface.txt` 基线已同步刷新。

## [0.4.4] — 2026-09-21

### Added

- **企业微信 API 覆盖补齐**：`work/addresslist` 33/33（部门/成员/标签 CRUD、userid↔openid 互转、batch_invite、互联企业）；`work/externalcontact` 78/79（contact_way 全套、groupchat、离职/在职继承、企业群发、朋友圈、客户规则、标签、获客助手）；`work/kf` 31 个服务端 API（syncMsg 游标拉取、升级服务、知识库、统计）与富媒体消息收发强类型（发送 9 类 / 接收 9 类消息 + 4 类事件），并提供 `OriginData` 原始 JSON 回捕（`getOriginData`/`originAs`/`originPayloadAs`，基于 `std.json` 的 `jsonParse` 钩子 + Value 树）。
- **公众号补齐**：客服消息全类型（text/image/voice/video/music/news/mpnews/wxcard/菜单/小程序）+ 转客服被动回复 + typing 状态；用户标签全套 / 黑名单 / `batchGetUserInfo` / `listAllUserOpenIDs` / `getAllBlackList` 分页封装；`datacube` 21/21；`broadcast` 18 个方法（含全员群发 `sendXxxToAll` 六组与 `previewToUser`）；`material` AddVideo/AddMaterial；`customerservice` 账号管理 7 个。
- **小程序补齐**：推送事件解析 **15/15 全覆盖**（交易管理、内容安全、物流、短视频、虚拟支付各类，JSON + XML 双路径，未知事件回退 raw）；`mediaCheckAsync`、`getPaidUnionID`、`queryScheme`、`uniformSend`。
- **开放平台补齐**：首次授权链路（`api_query_auth` 换 token 三元组并回写双缓存、`pre_auth_code`、`api_get_authorizer_info`、扫码授权链接 `getComponentLoginPage`/`getBindComponentURL(V2)`）；`authorizer_access_token` 获取与刷新（`api_authorizer_token`）；FastRegisterWeapp（注册小程序 + 状态查询）；代运营 7 接口（账号信息/昵称/签名/头像/搜索状态）。
- **微信支付 v3 退款**：`pay/v3/refund.zig`（申请退款 / 查询退款 / 退款通知解密；Go 参考无 v3 实现，字段以官方文档为准）。
- **`util_http.getFollowRedirect`**：GET 手动 302 跟随（≤2 跳，仅 http/https，防开放重定向），并接入媒体下载（`officialaccount/material.getMedia`、`work/material.getTempFile`）。
- **`util/sync.zig`**：统一 `SpinMutex` 入口（原 cache/credential 各处内联副本收敛）。

### Fixed

- **懒分析陷阱：40 个方法首次调用即编译失败**（`analysis`/`operation`/`minidrama`/`express`/`order`/`subscribe` 私有泛型 helper 的 `comptime T` 声明位与调用点错位）——统一为「类型参数在末位」，并为每个模块补真实 mock-transport 调用测试。
- **响应解析契约（std.json 严格模式）**：全仓 41 个解析站点统一 `.ignore_unknown_fields = true`；字段名逐字对齐微信返回（`vaild`、`exteranalopenid` 等官方笔误，camelCase `phoneNumber`，`w`/`h`，`chatid`）。
- **miniprogram**：`auth`（vaild/phoneNumber/watermark、checkEncryptedData 请求体改 JSON）、`ocr`（`type`、img_size `w/h`、img_url 转义、`fetch` 泛型参数序）、`tcb`（数据库 5 接口非法 JSON：query 未转义）、`virtualpayment`（`env` 序列化为数字 0/1）、`security`/`content`/`qrcode`/`message`（JSON 转义与 errcode 检查）、`riskcontrol`（双收 `unoin_id` 官方笔误 + `union_id` 兜底）。
- **work**：`appchat`（`chat_info` 包装层 + `chatid`）、`material`（`created_at` 为字符串；删除不存在的 `getMediaList` 端点）、`msgaudit`（`getRoomInfo`/`getAgreeInfo` 重写为真实端点）、`invoice`/`oauth`/`message`/`server` 契约与转义修复、手写 JSON 编码器补控制字符 `\u00XX` 转义。
- **officialaccount**：`user` 的 errcode 漏检与 `OpenidList` 嵌套结构、`customerservice` errcode 漏检、`server` 验签与安全模式、`js` JSSDK 签名、`ocr` 端点、`draft`/`freepublish` URL。
- **openplatform**：`account` 四方法缺少 `access_token` query 且误用 component token（改为 authorizer token）；authorizer 刷新链路的借用切片 UAF 与 OOM 路径泄漏。
- **pay**：v3 签名漏字段与伪签名校验、`decryptRefund` 密钥大写 hex、`aesECBDecrypt` 缩短切片。
- **并发安全**：`cache/memcache`、`cache/redis` 单连接加锁串行化往返（此前并发即协议损坏）；`credential` 四个获取器改 singleflight（锁只护缓存读写，HTTP 回源移出锁外）；openplatform token 链路加锁（防 refresh_token 轮换丢失）；`middleware` 32 字节 AES key 校验。

### Changed

- **公开 API 变更**：`miniprogram/content.checkText` 增加 `openid`/`scene` 必填参数；`officialaccount/customerservice.listAccounts` 返回类型化 `Parsed(KfListResponse)`；`officialaccount/user.OpenidList.openids` → `.data.openid`；`openplatform/account` 四方法改为接收 `authorizer_access_token` 并以 `?access_token=` 注入；`middleware.handleServerMessage` 新增 `expected_app_id` 参数；删除 `work/material.getMediaList`（端点不存在）；`work/msgaudit.getRoomInfo`/`getAgreeInfo` 签名与响应结构重写。
- **弃用标注**（不删方法）：`MiniProgram.getMessage`/`getContent`/`getBusiness.getPhoneNumber` 在顶层文档标注弃用与推荐入口。
- **文档**：`doc/api_guide.md` 235 → 620 行（新增开放平台授权全链路时序与缓存凭据配置章节，补齐 work/miniprogram/officialaccount 高频场景与各章「常见坑」）。

### Tests

- 内联单元测试 **449 → 827**（+378），零内存泄漏；每个新增公开方法均有 mock-transport 真实调用测试。

## [0.4.3] — 2026-08-13

### Fixed

- **writeArticleJson/writeJsonMatchRule 编译失败**：v0.4.2 引入的 `buf.writer.print`（`std.ArrayListUnmanaged` 无 `writer` 字段）改为三条 `buf.appendSlice`（`"` + name + `":"`）。

## [0.4.2] — 2026-08-13

### Fixed

- **inline for 遍历 tuple 字面量编译失败（根因修复）**：`material.writeArticleJson`、`menu.writeJsonMatchRule`、`work.message` 公共字段、`operation` JS 错误序列化等 5 处 `inline for` 遍历匿名 struct tuple（字符串字面量长度不同导致元素类型不一致），在部分 Zig 版本下编译失败；统一改为显式 struct 数组 + 普通 `for`。

## [0.4.1] — 2026-08-13

### Fixed

- **material.addNews 编译失败**：`return dupe(...)` 的复合隐式类型转换（`Allocator.Error![]u8` → `anyerror![]const u8`，错误集扩大 + 负载 const 化）在部分 Zig 版本下编译失败，级联拖垮整个 `officialaccount` 模块；改为 `try` 解包后返回，并将 `ArticleListContent.news_item` / `ArticleList.item` 改为 const 切片。

## [0.4.0] — 2026-08-13

### Added

- **miniprogram 补齐 17 个子模块**（共 24 个，与 Go 参考实现 1:1 对齐）：`shortlink`、`encryptor`、`werun`、`urllink`、`riskcontrol`、`redpacketcover`、`privacy`、`content`、`business`、`order`（发货）、`ocr`、`subscribe`、`analysis`、`operation`、`tcb`（云开发）、`express`（物流）、`minidrama`（微短剧，含分片上传）、`virtualpayment`（虚拟支付，含 HMAC-SHA256 支付/用户态签名）。
- **顶层容器懒加载工厂**：`OfficialAccount` 新增 15 个 `getXxx`、`Work` 新增 13 个 `getXxx`、`MiniProgram` 新增 18 个 `getXxx`。
- **导出补齐**：`officialaccount` 补齐 10 个子模块导出、`work` 补齐 4 个、`pay` 补齐参数/返回类型、`miniprogram` 补齐 Context 与 auth 返回类型。
- **`util_http.MultipartField.data`**：支持内存字节直接上传（微短剧分片）。
- **`util_crypto.DecryptedMessage`**：`aesDecryptMsg` 返回命名类型。

### Fixed

- **test_runner 遗漏注册**：补齐 `mp_message/mp_security/pay_transfer/pay_redpacket/pay_v3/work_server/work_smartbot` 等显式注册，暴露并修复 `work/server` 长期隐藏的编译错误（`crypto.DecryptedMessage` 不存在、对非 optional 字段误用 `orelse`）。

## [0.3.0] — 2026-08-13

### Changed

- **httpz 升级 v0.6.1（git 依赖）**：`build.zig.zon` 改为 `git+https://github.com/chy3xyz/zhttp?ref=v0.6.1#60a0212...` 形式；v0.6.1 为内部修复（Headers 保留头 / Request percent-encoding 安全 / chunk 边界），无破坏性 API 变化，`build.zig` / `util/http.zig` 无需改动。
- **JSON 返回 API 改为所有权转移**：约 30 处 JSON 接口返回类型由 `T` 改为 `std.json.Parsed(T)`（调用方读取 `.value.*` 并负责 `deinit`），消除字段借用响应 body 的 use-after-free。涉及 `officialaccount` / `miniprogram` / `work` 三大域。

### Fixed

- **支付模块返回值 UAF**：`pay/refund` / `pay/transfer` / `pay/redpacket` / `pay/order` 的 XML 响应 body 原先被 `defer free` 而返回字段指向它，改为 body 所有权随返回值转移并新增 `deinit()`；新增 4 个离线回归测试。
- **XML 解析 UAF**：`officialaccount/server` 与 `work/smartbot` 的 `parseEncryptedMessage` 中 `doc` 改为基于持久副本 `raw_xml_dup` 解析，避免指向被释放的 `decoded.raw_xml_msg`。
- **`util/error` UAF**：`CommonError.errmsg` 改为深拷贝拥有并新增 `deinit()`；`decodeWithError` 改为返回 `Parsed(T)`；`decodeWithCommonError` 调用方补 `deinit`。

## [0.2.0] — 2026-08-10

### Added

- **work/smartbot（企业微信智能机器人）**：新增 `src/work/smartbot/` 回调模块，支持 WeCom 智能机器人消息签名校验与回调处理。
- **work/message Markdown 消息**：新增 `SendMarkdownRequest` + `Message.sendMarkdown`（`msg_type='markdown'`，内部复用 `send()` 管线）。
- **officialaccount 模块导出补齐**：menu / oauth / server / js / message 子模块对外导出（`officialaccount/mod.zig`）。

### Changed

- **httpz 升级 v0.6.0（git URL 方式）**：依赖从 `vendor/httpz`（v0.2.0 + 本地补丁）改为 `build.zig.zon` 声明 URL + hash，经 `zig fetch` 从 `https://github.com/chy3xyz/zhttp` 拉取 v0.6.0；删除 `vendor/httpz/` 目录。上游 v0.6.0 官方内置 mTLS 客户端证书（`tls.config.Client.auth` / `cert`，提交 `0431984`）与 `-Dopenssl-include` 参数化（提交 `46dad65`），本地补丁全部作废。`build.zig` 适配：模块名 `httpz` → `zhttp`、`-Dh3=false`、探测 OpenSSL include 路径透传（`@\"openssl-include\"`）；`util/http` 适配 `Client.init` 返回 `error{OutOfMemory}!Client`（加 `try`）。合规说明迁移至项目根 `NOTICE.md`。
- **vendor/httpz 构建跨平台化**：Linux 改用系统 OpenSSL headers（`/usr/include/{arch}-linux-gnu`），并支持 `XCOMPILE_ROOT` 交叉编译注入。
- 测试总数提升至 **316**（合并远端提交新增 10 个测试），仍保持 0 内存泄漏。

### Fixed

- **officialaccount/message**：`miniprogrampage` 加入 `ReplyMsgType`；模板消息 JSON 转义修复；media 回复 XML 嵌套结构修正。
- **officialaccount/server**：允许 `const XmlDoc` 经 `@constCast` 调用 `deinit`；oauth JSON 解析结果保持存活，避免悬垂。
- **工程化与合规修复（最佳实践升级）**：
  - 版本对齐：`build.zig.zon` / CHANGELOG 同步至 `v0.1.0`，与 git tag 一致。
  - `build.zig.zon` 的 `.paths` 精确打包 `vendor` / `doc` / `docs`，修复 `zig build publish` 发布包缺失 path 依赖的问题。
  - `vendor/httpz` 新增 `NOTICE.md` 记录上游来源与许可证状态（上游 `allain/httpz.zig` 未提供 LICENSE 文件）。
  - `util/http` 新增 `deinitDefaultClient()`，为线程局部默认客户端提供显式释放路径。
  - `build.zig` 支持 `OPENSSL_DIR` 环境变量，OpenSSL 探测不再仅依赖 macOS Homebrew 硬编码路径。
  - CI 增强：新增 `zig build fmt` 门禁、示例安装编译、Zig 缓存、Windows（msys2 + OpenSSL）job；修复 dev 版本过期导致的 Setup Zig 失败（`dev.1422` → `dev.1567`）。
  - 源码新增 Apache-2.0 SPDX 头；`zig fmt` 全库格式化。

## [0.1.0] — 2026-07-22

### Added

- **Wave 19 — 微信支付 mTLS 支持**：
  - 引入 `vendor/httpz`（httpz.zig v0.2.0）并本地打补丁，为 OpenSSL 后端增加客户端证书加载能力。
  - 实现 `src/util/http.zig` 的 `postXMLWithTLS`：读取商户 P12 → `util.rsa.parseP12` 解析 PEM → 通过 httpz 完成 TLS 双向认证 POST。
  - `pay/refund`、`pay/transfer`、`pay/redpacket` 在 `pay.Config.root_ca` 非空时自动调用 `postXMLWithTLS`；空时退回到普通 HTTPS，便于无证书环境测试。
  - 新增 2 个内联测试（缺少 P12 文件返回 `FileNotFound`、非法 P12 返回 `InvalidP12File`）。
  - 测试总数从 **296** 提升至 **297**，仍保持 0 内存泄漏。

- **Wave 18 — RSA 后端优化 + Pay V2 补齐 + 小程序二维码/URL Scheme + 开放平台 component_token**：
  - RSA 后端切换到更快的 big-int 实现。
  - 微信支付 order 增加 query/close/bridgeAppConfig/prePayID；refund/transfer/redpacket 接口完善。
  - 小程序新增 `qrcode` / `urlscheme` 子模块。
  - 开放平台 account 支持 component_access_token 缓存与 bind/unbind。

- **Wave 17 — Memcache 缓存后端**：
  - 新增 `src/cache/memcache.zig`：最小 Memcache 文本协议客户端，实现 `Cache` vtable 的 `get` / `set` / `isExist` / `delete` / `deinit`。
  - 支持外部传入 `std.Io` 句柄；未提供时自行创建 `std.Io.Threaded`。
  - 新增 3 个内联测试（set/get/exists/delete 往返、不存在的 key 返回 null、公共 API 导出），使用本进程 mock Memcache 服务器，无外部依赖。
  - 测试总数从 278 提升至 **281**，仍保持 0 内存泄漏。

- **Wave 16 — Redis 缓存后端**：
  - 新增 `src/cache/redis.zig`：最小 RESP Redis 客户端，实现 `Cache` vtable 的 `get` / `set` / `isExist` / `delete` / `deinit`。
  - 支持外部传入 `std.Io` 句柄；未提供时自行创建 `std.Io.Threaded`。
  - 支持 `AUTH` / `SELECT`（可选密码与非 0 数据库）。
  - 新增 3 个内联测试（set/get/exists/delete 往返、不存在的 key 返回 null、公共 API 导出），使用本进程 mock Redis 服务器，无外部依赖。
  - 测试总数从 275 提升至 **278**，仍保持 0 内存泄漏。

- **Wave 15 — ASN.1 解析器提取 + PKCS#12 解析**：
  - 新增 `src/util/asn1.zig`：最小 DER 解析器，支持 SEQUENCE / INTEGER / OCTET STRING / BIT STRING / OID / NULL，供 RSA PEM 与 PKCS#12 复用。
  - 新增 `src/util/pkcs12.zig`：纯 Zig 实现 PKCS#12 解析，支持 PBES2 + PBKDF2-HMAC-SHA256 + AES-256-CBC，可从 `.p12` 导出 `-----BEGIN CERTIFICATE-----` 与 `-----BEGIN PRIVATE KEY-----` PEM。
  - `util/rsa.parseP12` 与 `p12Available()` 接入 `pkcs12.parse`，不再返回 `P12NotImplemented`。
  - 新增 3 个 PKCS#12 内联测试（成功解析、错误密码返回 `BadPassword`、空密码返回 `BadPassword`）。
  - 测试总数从 260 提升至 **275**，仍保持 0 内存泄漏。

### Changed

- `src/util/rsa_impl.zig` 重构为使用共享 `src/util/asn1.zig` 解析器，减少重复代码。

### Planned

- **`work.jsapi.getConfig` corp / agent 完整 wire**：`WorkJsTicket` 已就绪，待 `Context.js_ticket_handle` 完成 plug-and-play。
- **跨平台 OpenSSL 路径**：当前 `vendor/httpz/build.zig` 硬编码 `/opt/homebrew/opt/openssl@3/include`，后续需要为 Linux / Windows 提供条件 include/lib 路径。

---

## [0.0.1] — 2026-06-15

首版落地。10 个业务域完整覆盖，260 个内联测试通过，0 内存泄漏。

### Added

#### 基础设施

- `build.zig` / `build.zig.zon`：原生 Zig 0.17 构建脚本；`addModule("zwechat", ...)` 暴露给下游包。
- `LICENSE`：Apache-2.0（与上游 `silenceper/wechat` 一致）。
- `src/root.zig`：顶层 barrel re-export。
- `src/main.zig`：CLI 入口（`zig build run` 打印版本 + 模块列表）。
- `src/test_runner.zig`：测试编译门，强制 `@import` 所有子模块以确保 `zig build test` 发现 inline test。
- `src/integration_test.zig`：端到端集成测试（含 MockTransport + 完整 XML 往返）。
- `AGENTS.md` / `README.md` / `CONTRIBUTING.md` / `CHANGELOG.md`。
- `.gitignore`：排除 `.zig-cache` / `zig-out` / `*.o` / `.codegraph` / 编辑器配置。
- 首版 git commit：`c16d836`。

#### `cache` 模块

- `Cache` vtable 接口（`get` / `set` / `isExist` / `delete` / `deinit`）。
- `Memory.create` / `Memory.deinit` / `Memory.asCache`：线程安全 + TTL + lazy delete + 双检锁。
- 5 个内联测试（基本 set/get round-trip、TTL 过期、并发安全）。

#### `credential` 模块

- `AccessTokenHandle` / `JsTicketHandle` vtable 抽象接口。
- `DefaultAccessToken`（官方账号 URL：`api.weixin.qq.com/cgi-bin/token`）。
- `DefaultJsTicket`（官方账号 URL：`api.weixin.qq.com/cgi-bin/ticket/getticket`）。
- **`WorkAccessToken`**（企业微信 URL：`qyapi.weixin.qq.com/cgi-bin/gettoken?corpid=...&corpsecret=...`）。
- **`WorkJsTicket`**（企业微信 corp + agent 两种 ticket 类型，支持 `setDefaultTicketType` 切换）。
- `CredentialError`（`ApiError` / `HttpError` / `DecodeError` / `ConfigMissing`）。
- 20+ 个内联测试（含 stub fetcher 注入、JSON 响应解析、错误响应处理）。

#### `util` 模块

- **`util/rsa_impl.zig`：纯 Zig RSA-SHA256 PKCS#1 v1.5 签名/验签**：
  - 最小 ASN.1 DER 解析器（SEQUENCE / INTEGER / BIT STRING / OID）。
  - PEM 解析：支持 PKCS#1 `RSA PRIVATE KEY`、X.509 `PUBLIC KEY`（SubjectPublicKeyInfo）。
  - `rsaSign` / `rsaVerify` 已接入；附 OpenSSL 生成的 1024-bit 测试向量。
  - 基于 `std.math.big.int.Managed` + 二进制模幂（功能正确，后续可替换更快后端）。
- **`util/http.HttpClient`**：基于 `std.http.Client` 与 `std.Io.Threaded.global_single_threaded`；支持 GET / POST / POST JSON / POST XML / multipart；提供 `getDefaultClient` 全局单例。
- **`util/http.Transport` 注入点**：vtable 风格的 transport 函数指针 + ctx，可被 `MockTransport` 替换，便于离线单元测试。
- **`util/http.MockTransport`**：内置 (uri → response) 映射 + 调用历史。`addRoute` 注册、`MockTransport.dispatch` 作为 transport 函数指针。
- **`util/crypto`**：
  - AES-256-CBC（含 `aesEncryptMsg` / `aesDecryptMsg`，对齐微信 XML 消息加密协议：随机 16B + length(4B) + msg + appID + PKCS7 pad）。
  - AES-256-ECB（用于退款通知解密）。
  - PKCS7 padding / unpadding。
  - MD5 / HMAC-SHA256（`calculateSign` 返回大写 hex）。
- **`util/signature.SHA1 sort-and-sign`**：微信 JS-SDK 与公众号消息签名。
- **`util/xml.XmlDoc`**：扁平 key→value 映射；`parse` / `serialize` / `get` / `count` / `deinit`。
- **`util/rsa`**：
  - RSA 接口（`rsaSign` / `rsaVerify`）保留签名，当前返回 `RsaNotImplemented`，注释指引 vendor ASN.1 / 改用 Ed25519。
  - **Ed25519 native**（`ed25519Sign` / `ed25519Verify` / `ed25519GenerateKeyPair`）：使用 `std.crypto.sign.Ed25519`，已可用。
  - **PKCS#12 stub**（`parseP12`）：返回 `P12NotImplemented`；提供 `p12Available()`。
  - **RFC 8032 §7.1 Test 1 真实测试向量**通过。
- `util/param.orderParam`（按 key 字典序拼接 + 追加 biz_key）。
- `util/time.getCurrTS`（基于 `std.Io.Clock.now(.real, .Options.debug_io).toSeconds()`，规避 Zig 0.17 中被移除的 `std.time.timestamp()`）。
- `util/error.WechatError` + `CommonError` + `decodeWithCommonError`。
- `util/util`（`SliceChunk` / `randomStr`）。

#### `officialaccount` 模块（1 顶层 + 14 子模块）

- **menu**：11 种按钮构造器（click / view / scancode_push / scancode_waitmsg / pic_sysphoto / pic_photo_or_album / pic_weixin / location_select / media_id / view_limited / miniprogram）+ 6 个 CRUD 接口 + 自研 JSON 序列化器。
- **oauth**：网页授权（`getRedirectURL` / `getUserAccessToken` / `refreshAccessToken` / `checkAccessToken` / `getUserInfo`）。
- **basic**：IP 列表 + 清理接口配额。
- **js**：JS-SDK 配置计算（含 corp / agent ticket 注入）。
- **server**：SHA1 验签 + AES-CBC 解密 + **MessageHandler 路由**（端到端 `serve()` 入口）。
- **message**：MsgType / EventType 枚举 + MixMessage 通用结构 + TemplateMessage / CustomerTextMessage 发送。
- **material**：永久素材 CRUD（add / delete / getMaterialCount / batchGet）。
- **user**：用户信息查询 + OpenID 列表 + 备注更新。
- **datacube**：用户增减 / 累计 / 文章 / 接口统计。
- **broadcast**：按标签群发（text / news）。
- **device**：transMsg + createQRCode。
- **customerservice**：客服账号 add / list。
- **ocr**：身份证 / 银行卡 / 行驶证 / 驾驶证 OCR。
- **draft**：草稿箱 add / delete / list。
- **freepublish**：发布 / 撤回 / 列表。

#### `pay` 模块（1 顶层 + 5 子模块）

- **pay.zig 顶层**：聚合 Order / Refund / Notify / Transfer / Redpacket。
- **order**：V2 统一下单（XML 请求 + MD5 签名）+ JS-SDK 拉起支付 `BridgeConfig`。
- **refund**：退款（XML 请求 + MD5 签名；TLS 双向认证为占位）。
- **notify**：支付成功通知验签 + 退款通知 AES-ECB 解密。
- **transfer**：企业付款到零钱（XML 请求 + MD5 签名）。
- **redpacket**：现金红包（XML 请求 + MD5 签名）。
- **`verifyPaidNotify` 真实测试向量**：RFC 风格 nonce + 微信文档示例参数。

#### `miniprogram` 模块（1 顶层 + 3 子模块）

- 顶层 `MiniProgram.init` + `getContext` + `getAuth`（懒加载）。
- **auth**：`jscode2session` / `getPhoneNumber` / `checkEncryptedData` / `checkSession`。

#### `openplatform` 模块（1 顶层 + 4 子模块）

- 顶层 `OpenPlatform`（含 createOpenAccount / getOpenAccount 子模块骨架）。
- `account` / `miniprogram` / `officialaccount` 子模块。

#### `work` 模块（1 顶层 + 12 子模块）

- **顶层 `Work`**：支持 `init` / `newWork` / **`newDefaultWork` 工厂方法**（一行代码自动构造 `WorkAccessToken` + 懒加载 `WorkJsTicket`）/ `setDefaultTicketType` / `setJsTicketHandle`。
- **oauth**：按 OAuth code 拿 userid / 用户信息。
- **jsapi**：jsapi_ticket 获取。
- **message**：发送应用消息（text / image）。
- **material**：永久素材上传 + 媒体列表。
- **msgaudit**：会话内容存档。
- **checkin**：打卡数据 + 选项。
- **kf**：客服账号 + 消息发送。
- **externalcontact**：外部联系人管理。
- **invoice**：电子发票。
- **addresslist**：通讯录（user / department）。
- **appchat**：应用群。
- **robot**：群机器人 webhook 推送（无需 access_token）。

#### `minigame` 模块

- config + context + 顶层 `MiniGame.init`。

#### `aispeech` 模块

- 骨架（Go 参考本身为空）。

### Changed

N/A（首版）。

### Deprecated

N/A。

### Removed

N/A。

### Fixed

N/A。

### Security

- 所有 access_token / jsapi_ticket 通过 cache 抽象层访问，不暴露明文 secret 到日志。
- 错误处理采用窄错误集，避免泄漏 `anyerror`。
- errdefer 链覆盖所有 `try X.init()` 路径，杜绝 init 失败的中间态泄漏。

---

## 版本说明

- **0.x**：初始开发版本，API 可能不兼容。
- **1.0**：计划完成 RSA / PKCS#12 完整实现、work.jsapi 完整 wire 后发布。

[Unreleased]: https://github.com/chy3xyz/zwechat/compare/v0.9.2...HEAD
[0.9.2]: https://github.com/chy3xyz/zwechat/releases/tag/v0.9.2
[0.9.1]: https://github.com/chy3xyz/zwechat/releases/tag/v0.9.1
[0.9.0]: https://github.com/chy3xyz/zwechat/releases/tag/v0.9.0
[0.8.0]: https://github.com/chy3xyz/zwechat/releases/tag/v0.8.0
[0.7.0]: https://github.com/chy3xyz/zwechat/releases/tag/v0.7.0
[0.6.0]: https://github.com/chy3xyz/zwechat/releases/tag/v0.6.0
[0.5.2]: https://github.com/chy3xyz/zwechat/releases/tag/v0.5.2
[0.5.1]: https://github.com/chy3xyz/zwechat/releases/tag/v0.5.1
[0.5.0]: https://github.com/chy3xyz/zwechat/releases/tag/v0.5.0
[0.4.5]: https://github.com/chy3xyz/zwechat/releases/tag/v0.4.5
[0.4.4]: https://github.com/chy3xyz/zwechat/releases/tag/v0.4.4
[0.4.3]: https://github.com/chy3xyz/zwechat/releases/tag/v0.4.3
[0.4.2]: https://github.com/chy3xyz/zwechat/releases/tag/v0.4.2
[0.4.1]: https://github.com/chy3xyz/zwechat/releases/tag/v0.4.1
[0.4.0]: https://github.com/chy3xyz/zwechat/releases/tag/v0.4.0
[0.3.0]: https://github.com/chy3xyz/zwechat/releases/tag/v0.3.0
[0.2.0]: https://github.com/chy3xyz/zwechat/releases/tag/v0.2.0
[0.1.0]: https://github.com/chy3xyz/zwechat/releases/tag/v0.1.0
[0.0.1]: https://github.com/chy3xyz/zwechat/releases/tag/v0.0.1