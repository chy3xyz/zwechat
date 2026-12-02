# 升级指南（Upgrading zwechat）

面向**下游消费者**：把 `zwechat` 作为 submodule / git tag 依赖、跟着 tag 走的项目
（例如 `heysen_saas` 的 `api/zwechat`）。

本文只回答一个问题：**从 vA 拉到 vB，我需要改哪几行？**
不改代码会不会炸（编译失败）、或者更糟——不炸但行为悄悄变了（静默）。

版本演进的完整叙述见 [`../CHANGELOG.md`](../CHANGELOG.md)；
接口的当前形状见 [`api-reference.md`](api-reference.md)、[`../doc/api_guide.md`](../doc/api_guide.md)
与源码（本文每条都给出 `src/...:行号`，源码是唯一权威）。

> **版本锚点**：本文的"当前"= **v0.4.5**（`build.zig.zon` 的 `.version = "0.4.5"`，
> 对应 `CHANGELOG.md` 的 `[0.4.5] — 2026-09-21`）。所有 `after` 代码块都已逐个 `grep` 比对源码签名，
> 并标出 `src/...:行号`。
>
> ⚠️ **行号会随并行改动漂移**：撰写期间仓库里正有若干重构落地
> （`util/uri.zig` / `util/json.zig` 的编码收敛、`cache/redis` 可选连接池等），
> 它们**可能不在 v0.4.4 tag 里**。因此本文给的 `src/...:行号` 是"查找锚点"，
> 不是"契约"——行号对不上时请用 `grep` 按符号名定位；
> 判断某个新能力是否存在于你的 checkout，也一律以 `grep` 为准
> （例：`grep -n "max_connections" src/cache/redis.zig`）。

---

## 0. 先看这里：我要改多少行？

| 升级路径 | 是否必须改调用方代码 | 说明 |
|---|---|---|
| v0.4.5 → **下一版**（未发布） | 通常否；**仅 v2 mTLS 用户是** | 只动构建与依赖：mTLS 改 `-Dmtls` 可选（默认关闭）。不用 v2 客户端证书则一行代码都不改，见 §1.0 |
| v0.4.3 → **v0.4.4** | **是**（约 6~8 处调用点） | 见 §1.1，12 条变更中有 9 条会编译失败 |
| v0.3.0 → v0.4.4 | 是（在上一行基础上叠加） | 另需处理 v0.4.0 之后新增的 `Parsed(T)` 迁移，见 §1.4 |
| v0.4.2 → v0.4.3 | 否 | v0.4.3 只修了库内部的编译错误 |
| v0.2.0 → v0.4.4 | 是 | 中间跨越 0.3.0 的所有权变更（`Parsed(T)`），见 §1.4 |

**判断成本的最快方法**：拉完新 tag 后直接 `zig build test`（或你自己的入口构建）。
Zig 是编译期检查语言，**签名变更全部会变成编译错误**，编译器会把要改的点一个个指给你。
真正危险的是 §1.2 那几条"不改也能编译过"的条目——请务必读完。

---

## 1. 版本升级速查

### 1.0.7 v0.9.1 → v0.9.2（**HTTP keep-alive 死连接自动重试；公开 API 无破坏**）

线程局部 `HttpClient` 连接池在微信侧先关空闲 keep-alive 后，下次请求会踩到死连接
（`HttpConnectionClosing` / `WriteFailed` 等）。现 `requestWithHeaders` /
`followRedirectInto` 对连接类错误**自动换连重试一次**；公开符号无删除或改名，
下游通常**一行都不用改**。不要再为规避此问题而每次新建短寿命 `HttpClient`
（会丢掉池化收益）。详见 [`OPEN_ITEMS.md` 第 17 条](OPEN_ITEMS.md)。

### 1.0.6 v0.9.0 → v0.9.1（**工具链 bump；公开 API 无破坏**）

这一版主要是**适配 Zig 0.17.1**，并修掉 Windows / Darwin 上几处超时相关缺陷。
公开符号没有删除或改名。

#### ① 必须使用 Zig ≥ 0.17.1

`build.zig.zon` 的 `.minimum_zig_version = "0.17.1"`，CI 钉 `0.17.1`。
0.17.1 给 `std.http.Reader` 加了必填字段 `side`；本仓 `util/mtls.parseResponse`
已补 `.side = .response`，因此 **`0.17.0` 已编译不过本仓库**。

```bash
zig version  # 应 >= 0.17.1
```

#### ② Windows 上 `recv_timeout_ms` 行为变化（更正确，但仍无真正超时）

此前 `cache/net.SocketReader` 把 std 的 `ConcurrencyUnavailable` 当成读失败 ——
在 Windows 上**只要设了 `recv_timeout_ms`，第一次读就会立刻 `StorageError`**。
现对齐 `util/http`：退回阻塞读。结果是：

- 功能恢复（不会立刻失败）；
- **超时能力在 Windows / WASI 上仍然静默失效**（std `Io.Threaded` 尚未接
  overlapped I/O；建连超时同口径）。需要有界超时请在进程外加 supervisor / 反代。

详见 [`OPEN_ITEMS.md` 第 14 条](OPEN_ITEMS.md)。

#### ③ 其它修复（对使用方无感）

- Darwin 建连超时夹具把 backlog 满时的 `ECONNRESET` 与 `ECONNREFUSED` 同等视为跳过；
- CLI / 工具入口统一 `Args.iterateAllocator`（Windows 上裸 `iterate()` 是 `@compileError`）。

### 1.0.5 v0.8.0 → v0.9.0（**纯新增，默认行为不变**）

这一版**没有删除或改名任何公开符号，也没有改变任何默认行为** —— 升级通常**一行都不用改**。
唯一会让人「编译不过」的地方是**错误集多了一个成员**（见下）。

#### ① 会对 `WechatError` 做穷尽 `switch` 的下游需要补一个分支

```zig
// WechatError 新增了 TransportMisconfigured（原先这种配置错误是直接 @panic 进程）
switch (err) {
    error.ApiError => ...,
    // ... 其余分支
    error.TransportMisconfigured => ...,   // ← 新增，必须补上（否则编译失败）
    // 或直接加 else => ...
}
```
触发条件是「只设了 `HttpClient.transport`（或 `header_transport`）而没设 `transport_ctx`」——
以前只要有请求就会 abort 整个进程，现在返回这个错误（`setTransport(t, ctx)` 请成对传入）。

#### ② 纯新增能力（想用就用，不用则零影响）

| 新增 | 用途 | 默认行为 |
|---|---|---|
| `Cache.getOwned(allocator, key)` + `Cache.VTable.getOwned`（**可选槽位，默认 `null`**） | 拿到**调用方拥有所有权**的缓存副本，拷贝在实现自己的临界区内完成；跨对象共享同一 `Cache` 也安全 | 自定义 `Cache` 实现**无需改动**即可编译（省略该字段即可），`getOwned` 会退化为 `get`+`dupe` |
| `cache/memcache.Options.max_connections` / `pool_timeout_ms` / `PoolStats` / `poolStats()` | memcache 可选连接池（形状同 redis） | `max_connections = 1`（= 历史单连接实现，池统计恒零） |
| `pay.PaidNotifyResult` + `pay.verifyPaidNotifyDetail(...)` | v2 支付回调能拿到 `return_code` / `return_msg` / `result_code` / `err_code` / `err_code_des`（此前全被丢掉，**无法区分"验签失败"与"微信说 result_code=FAIL"**） | `verifyPaidNotify` 的签名与语义**逐字不变** |
| `work/kf.Kf.keep_origin_data` + `setKeepOriginData()` | 关掉"每条消息物化一份 `std.json.Value` 树"，解析开销与内存从约 2× 回到 1× | `true`（= 历史行为） |
| `officialaccount/freepublish.FreePublish.deleteWithIndex(article_id, index)` | 删除指定篇（官方 `index` 参数，此前完全没发） | 原 `delete` 的签名与请求体**逐字不变** |
| `util.crypto.timingSafeEqlSlices` | 恒定时间比较签名/摘要（7 处内部调用点已改；只是把它公开出来） | — |
| `cache/net.findFreePort`（公开出来，测试用） | 让内核原子分配空闲端口 | — |

#### ③ 顺带修掉的**契约**问题（不改也能编译过，但行为更正确了）

- `draft` / `freepublish` 的 `batchget` 请求里 `no_content` 现在发 **`0`/`1`（number）**而非 JSON 布尔——
  官方文档是 `number`（Go 参考实现同样发 bool，是错的）。
- `work/invoice` 的 `UserInfo` 增加 `order_id`（官方响应示例有，此前因宽松解析被静默丢弃）。

#### ④ 内部质量（对使用方无感）

- 公开错误集快照门禁（新增 `src/test/error_set_snapshot.zig`，覆盖全部 19 个公开错误集）；
  fuzz 目标 5 → 8；修掉"笔记本睡过觉的机器上测试稳定变红"的跨时钟源缺陷；
  测试端口分配的 probe-then-bind 竞争（并发跑测试会假红）。

### 1.0.4 v0.7.0 → v0.8.0（**破坏性**）：`miniprogram/order` 契约与类型修正

只影响小程序**发货信息管理**（`miniprogram/order`）的使用方。

#### ① 需要改的行：3 个字段的类型变了

| 旧 | 新 | 说明 |
|---|---|---|
| `GetShippingOrderListRequest.pay_time_range: TimeRange` | `?TimeRange` | `null` = 整个键省略（不按支付时间过滤） |
| `TimeRange.begin_time: i64` | `?i64` | `null` = 不填（官方语义：从 0 开始） |
| `TimeRange.end_time: i64` | `?i64` | `null` = 不填（官方语义：32 位无符号整型最大值） |

```zig
// ❌ 旧（且会把查询区间锁死成 [0, 0]，只想按 openid 查时拿到空列表）
var req = order.GetShippingOrderListRequest{
    .pay_time_range = .{}, .page_size = 0,
};
```
```zig
// ✅ 新：不按时间过滤就整个不给
var req = order.GetShippingOrderListRequest{ .openid = "o-1" };

// ✅ 新：要过滤就给区间（end_time 可省）
var req2 = order.GetShippingOrderListRequest{
    .pay_time_range = .{ .begin_time = 1727000000 },
    .page_size = 50,
};
```

#### ② 行为变化（**不改也能编译过，但会开始报错**）

- `uploadShippingInfo` 现在做**必填校验**：`upload_time` 为空、或 `payer` 为 `null`、或
  `payer.openid` 为空 → 返回 `error.InvalidArgument`。官方把这两个字段标为必填，此前会静默发出
  缺字段的请求体（微信侧回 `10060014` / `268485216` / `268485195`）。**请补上**
  `upload_time`（RFC 3339，如 `2022-12-15T13:29:35.120+08:00`）与 `payer.openid`。
- `getShippingOrderList` 的 `page_size = 0` 现在表示「未设置」→ 省略该键，由服务端用官方默认值
  **100**（此前恒发 `page_size: 0`）。想要 0 条以外的行为请显式传值。

#### ③ 纯新增（无需改动）

- `State` 增加 `settled = 6`（资金待结算），并改为**非穷举**枚举 —— 该值此前会让
  `get_order` / `get_order_list` 直接 `DecodeError`；非穷举后上游再新增状态值也不会让解析失败。
- `ShippingItem` 增加 `goods_desc` 与 `contact`（原先静默丢弃）。

### 1.0 v0.6.0 → v0.7.0（**破坏性**）：`virtualpayment` 投诉 / 上传 / 签名三组接口契约修正

这一版只影响 **`virtualpayment`（小程序虚拟支付）** 的使用方。两组接口此前
**在真实调用下不可能成功**（请求体缺官方必填字段），另有一组字段名与官方不符。
如果你不用 `virtualpayment`，可以跳过本节。

#### ① 需要改的行：10 个旧符号的对照表

```zig
// ❌ 旧（v0.6.0 及以前）
var req = virtualpayment.GetComplaintListRequest{
    .page = 0, .page_size = 20, .begin_date = "2024-01-01", .end_date = "2024-01-31",
};
```
```zig
// ✅ 新（官方字段名是 offset / limit；两者官方必填，会被强制写进请求体）
var req = virtualpayment.GetComplaintListRequest{
    .offset = 0, .limit = 20, .begin_date = "2024-01-01", .end_date = "2024-01-31",
};
```

| 旧符号 | 新符号 | 说明 |
|---|---|---|
| `GetComplaintListRequest.page` | `GetComplaintListRequest.offset` | 官方字段名 |
| `GetComplaintListRequest.page_size` | `GetComplaintListRequest.limit` | 官方字段名 |
| `GetComplaintListResponse.complaint_list` | `GetComplaintListResponse.complaints` | 元素类型也变（见下） |
| `ComplaintInfo` | `ComplaintItem` | 3 字段 → 16 字段 + 3 子结构 |
| `ComplaintInfo.complaint_id` | `ComplaintItem.complaint_id` | `[]const u8` 不变 |
| `ComplaintInfo.create_time` | `ComplaintItem.complaint_time` | 类型 `i64` → `[]const u8`（官方是 RFC3339 字符串） |
| `ComplaintInfo.state` | `ComplaintItem.complaint_state` | 类型 `i64` → `[]const u8`（官方是枚举字符串） |
| `GetComplaintDetailResponse.complaint_id` | `GetComplaintDetailResponse.complaint`（`?ComplaintItem`） | 详情整体进 `complaint` 对象，不在顶层 |
| `GetComplaintDetailResponse.state` | 同上 | 合并进 `complaint` |
| `GetUploadFileSignRequest.file_id` | `GetUploadFileSignRequest.wxpay_url` | 官方字段名；另新增 `convert_cos` / `complaint_id` |

新增类型：`ComplaintItem` / `ComplaintOrderInfo` / `ComplaintServiceOrderInfo` /
`ComplaintMedia` / `NegotiationHistory`；新增字段：`UploadVPFileRequest.base64_img` /
`.img_url` / `.file_name`、`ResponseComplaintRequest.response_images`、
`GetUploadFileSignResponse.cos_url`、`GetNegotiationHistoryResponse.total` / `.history`、
`QueryWithdrawOrderResponse.fail_reason`。

#### ② 行为变化：三个官方必填字段现在「零值也写出」

`virtualpayment` 的请求体序列化用「零值省略」近似 Go 的 `omitempty`，但官方把
`offset` / `limit`（`get_complaint_list` / `get_negotiation_history`）与
`response_images`（`response_complaint`）标为**必填**。现在这三个字段即使取 `0` / `[]`
也会写进请求体（此前省略 → 服务端返回 `268490002`）。

**你要做的事**：`limit` 默认值是 `0`，而 `0` 不是有效取值 —— 调用方**必须**显式给正数
（如 `10` / `20`）。`offset` 从 `0` 开始（首屏就是 `0`）。`response_images` 为空时无需处理，
库会写 `[]`。

#### ③ 两处「此前必然失败」的接口（现在才真的能用）

- `upload_vp_file`：旧请求体只有 `{"env":…}`，缺 `base64_img` / `img_url` / `file_name`；
- `get_upload_file_sign`：旧请求体是 `{"env":…,"file_id":"…"}`，官方字段是
  `wxpay_url` / `convert_cos` / `complaint_id`。

如果你的代码此前"调不通、绕过去了"，现在可以直接用。

#### ④ `tcb` 的变化（**不改也能编译过**，且公开字段名不变）

- `DownloadedFile` / `Pager` 新增 `jsonParse` 钩子，收取微信真实返回的 `fileid` 与
  PascalCase 的 `Offset` / `Limit` / `Total`；**公开字段名仍是 `file_id` 等**，调用点无需改。
- `tcb` 的解析入口 `parseParsed` 现在带 `.ignore_unknown_fields = true`（与全仓纪律一致）：
  上游新增字段不再导致 `DecodeError`，代价是字段名写错会**静默变零值**（详见
  [`OPEN_ITEMS.md` 第 2 条](OPEN_ITEMS.md)）。

### 1.0.2 v0.5.2 → v0.6.0（已发布）：HTTP 超时 / v3 回调验签 / 0.17 弃用别名清扫

大多数下游**一行都不用改**，但有三处可能让你「编译不过」或「`switch` 漏分支」：

- **`HttpClient` 新增两个错误变体** `error.ConnectTimeout` / `error.ReadTimeout`
  （默认 connect 10s / read 30s；`0` = 不限）。若你的调用点对 HTTP 错误做了穷尽 `switch`，
  需要补这两个分支。**新增 HTTP 调用不要绕过 `HttpClient`**（否则失去超时保护）。
- **v3 回调必须走 `NotifyVerifier.verifyAndDecrypt(headers, body)`**：原纯解密
  `decryptNotifyResource` 仍在且签名不变，但它**只保证密文完整性、不保证来源**。
  生产回调请改用 `verifyAndDecrypt`（含平台证书拉取/缓存/轮换、时间戳窗口、公钥模式）。
- **`Subscribe.getCategory` 的返回类型具名化为 `CategoryList`**：此前它返回一个匿名 struct，
  该函数**一旦被调用就编译失败**（懒分析陷阱）。若你已有调用点，返回值类型名从匿名 struct
  变成 `CategoryList`，字段不变。
- **`Redis.idle` 字段类型**：`std.ArrayListUnmanaged(*Conn)` → `std.ArrayList(*Conn)`
  （0.17 的**同一类型改名**，不是语义变化）。直接访问该字段的代码需跟随改名。

### 1.0.1 v0.4.5 → v0.5.0（已发布）：默认零依赖，mTLS 改为 `-Dmtls` 可选

这一版**只动构建与依赖**，不改任何业务 API 签名。影响面只有一类人：
**用微信支付 v2 + 客户端证书（mTLS）的下游**。其余项目大概率一行代码都不用改。

#### ① 构建依赖变化：不再需要 OpenSSL / 不再取 zhttp

- **变更**：移除第三方 Zig 依赖 `httpz`（zhttp）。此前它只为微信支付 **v2** 的 mTLS 服务，
  却把 OpenSSL + libc 链接到**所有**构建目标（lib / exe / test / bench / examples）。
  现在 `build.zig.zon` 的 `.dependencies` 为**空**。
- **后果**：
  - `zig build` **不再需要** `libssl-dev`（Linux）/ `openssl@3`（macOS Homebrew）/ `pkg-config`；
  - 构建期**不再从 GitHub 拉取 zhttp**（离线 / 受限网络、CI 依赖缓存都会更简单）；
  - 默认产物**不链接 OpenSSL、不链接 libc**。

```bash
# ❌ 之前（Linux CI 需装 C 依赖）
sudo apt-get install -y libssl-dev pkg-config
zig build

# ✅ 之后（默认零依赖）
zig build
```

#### ② 行为变化（破坏性）：v2 mTLS 需显式 `-Dmtls=true`

- **变更**：mTLS 改为仓库内自建（新增 `src/util/mtls.zig`，运行时用 `std.DynLib`
  加载 `libssl`/`libcrypto`），由构建选项 **`-Dmtls`（默认 `false`）** 控制。
- **不迁移的后果**：如果你的代码会用 `pay.Config.root_ca`（商户 P12 路径）
  调 **v2** 的退款 / 转账 / 红包，那么：
  - **编译仍然通过**（这是静默的破坏性变更，不报错）；
  - 首次调用 `util.http.postXMLWithTLS`（`src/util/http.zig`）时返回 **`error.MtlsNotEnabled`**。
  未配 `root_ca` 的路径不受影响（仍走普通 HTTPS）。

```zig
// v2：root_ca 非空时会走 postXMLWithTLS
const cfg = zwechat.pay.Config{
    .app_id = "wx1234567890abcdef",
    .mch_id = "1900000109",
    .key = "...",                                   // 商户支付密钥（V2）
    .root_ca = "/etc/certs/apiclient_cert.p12",    // ← 非空即需要 -Dmtls=true
};
// 默认构建下：try refund.refund(...)  →  error.MtlsNotEnabled
```

- **迁移做法**（只加一个构建开关，**不用改代码**）：

```bash
# 直接在 zwechat checkout 里构建
zig build -Dmtls=true
```

```zig
// submodule / path 型消费者：在你自己的 build.zig 里把选项透传给依赖
const dep = b.dependency("zwechat", .{
    .target = target,
    .optimize = optimize,
    .mtls = true,           // 透传 -Dmtls
});
exe.root_module.addImport("zwechat", dep.module("zwechat"));
```

> **注意（submodule 型消费者，如 `heysen_saas` 的 `api/zwechat`）**：`-Dmtls` 是
> **消费方构建图**的选项——只在 submodule 内部执行 `zig build` 不改变你产物的链接结果。
> 务必在你自己的 `build.zig`（或 CI 命令）里统一带上，避免"本地能跑、CI 里
> `error.MtlsNotEnabled`"。开启后**运行**环境需能加载 `libssl` / `libcrypto` 动态库；
> 缺失时错误是 `error.OpenSslNotAvailable`（构建期仍**不需要**头文件）。

#### ③ 推荐迁移：v2 退款 / 转账 → v3（不需要客户端证书）

如果你的动机是"不想引入 mTLS"，可直接改用 **v3**——它用 RSA 签名 + 普通 HTTPS，
**不需要客户端证书，也不需要 `-Dmtls`**：

| 你现在用的（v2） | 建议迁移到（v3） | 位置 |
|---|---|---|
| `pay/refund` 退款 | `v3.RefundV3`（`refund(allocator, RefundParams)`） | `src/pay/v3/refund.zig` |
| `pay/transfer` 企业付款到零钱 | `v3.TransferV3`（`transfer(allocator, TransferParams)`） | `src/pay/v3/transfer.zig` |
| `pay/redpacket` 现金红包 | **暂无 v3 等价物** | — |

```zig
const v3 = zwechat.pay.v3;

// v3 需要商户私钥 + 商户证书序列号；通知解密另需 32 字节 api_v3_key
const v3_cfg = v3.Config{
    .app_id = "wx12345",
    .mch_id = "1900000109",
    .api_v3_key = "12345678901234567890123456789012",
    .serial_no = "1DDE557876238...",
    .private_key_pem = "-----BEGIN PRIVATE KEY-----\n...",
    .notify_url = "https://merchant.example.com/wxpay/notify",
};

var refund = v3.RefundV3.init(v3_cfg);
var res = try refund.refund(allocator, .{
    .transaction_id = "4200000119202504081234567890",
    .out_refund_no = "R20260722001",
    .reason = "商品已售完",
    .amount = .{ .refund = 100, .total = 100 },
});
defer res.deinit();
```

- **v3 需要的配置**：商户私钥（`private_key_pem`）+ 商户 API 证书序列号（`serial_no`），
  通知解密另需 `api_v3_key`；转账要传加密 `user_name` 时还需 `wechatpay_serial`。
  完整说明见 [`../doc/api_guide.md`](../doc/api_guide.md) 支付章节的
  「v2 mTLS 与 v3 的选择」。
- **v2 红包**：目前没有 v3 等价物，是**唯一**仍刚需 `-Dmtls=true` 的场景。

#### ④ 如何验证自己不受影响（一行命令）

默认构建的产物里**不该**出现 `libssl` / `libcrypto`：

```bash
# macOS
otool -L zig-out/bin/zwechat | grep -i ssl     # 期望：无输出
# Linux
ldd zig-out/bin/zwechat | grep -i ssl          # 期望：无输出
```

> 若你有意开了 `-Dmtls=true` 且做了静态链接，这里应能看到 libssl 依赖；
> 但自建桥是**运行时 `dlopen`**，通常构建产物仍不静态链接它——以你实际产物为准。
> CI 里也有同名的"产物未链接 OpenSSL"回归检查。

---

### 1.1 v0.4.3 → v0.4.4：破坏性 / 必须改的变更

共 **9 条会编译失败的变更** + **3 条弃用标注**。逐条对照你的调用点。

---

#### ① `miniprogram/content.checkText` 新增 `openid` / `scene` 必填参数

- **变更**：`checkText(text)` → `checkText(openid, text, scene)`。
  `msg_sec_check` 的 `openid` / `scene` 在微信侧是必填，旧签名无法构造合法请求。
- **源码**：`src/miniprogram/content/mod.zig:54`
  `pub fn checkText(self: *Self, openid: []const u8, text: []const u8, scene: u8) ![]u8`
  `scene` 取值：1=资料，2=评论，3=论坛，4=社交日志。
- **不迁移的后果**：编译失败（`expected 3 arguments, found 1`）。

```zig
// ❌ v0.4.3
const resp = try mp.getContent().checkText(text);
defer allocator.free(resp);
```

```zig
// ✅ v0.4.4
const resp = try mp.getContent().checkText(openid, text, 2);
defer allocator.free(resp);
```

> **顺带建议**：`getContent()` 已在 v0.4.4 标注弃用，等价入口是
> `mp.getSecurity().msgSecCheck(allocator, openid, content, scene)`
> （`src/miniprogram/security/mod.zig:32`；注意 `Security.init` 只收 `ctx`，
> 没有 allocator，所以 allocator 要传给方法）。两版契约等价，可一次迁移到位。

---

#### ② `officialaccount/customerservice.listAccounts` 改为返回类型化 `Parsed(KfListResponse)`

- **变更**：返回值由**未类型化的原始 JSON** 改为 `std.json.Parsed(KfListResponse)`，
  且失败（`errcode != 0`）时抛 `WechatError.ApiError` 而不是把错误体原样交给你。
- **源码**：`src/officialaccount/customerservice/mod.zig:202`
  `pub fn listAccounts(self: *Self) !std.json.Parsed(KfListResponse)`
  客服条目在 `.value.kf_list`（`[]KeFuInfo`），
  `KeFuInfo` 见 `src/officialaccount/customerservice/mod.zig:11`（公开类型）。
  注意 `KfListResponse` 本身是文件内 `const`（`src/officialaccount/customerservice/mod.zig:19`），
  **不导出**——你不需要写出类型名，靠类型推导访问字段即可。
- **不迁移的后果**：编译失败（旧代码对 `[]u8` 调用 `std.json.parseFromSlice` 的那行；
  或旧的 `defer allocator.free(resp)` 会报类型不符）。
- 若你 v0.4.3 的代码里 `listAccounts()` 的结果**已经**是 `Parsed(...)`，
  说明你在更早的 0.3.x 就迁过所有权，只需按下面调整字段访问与 `deinit`。

```zig
// ❌ v0.4.3（未类型化原始 JSON：自己 parse、自己判 errcode、自己 free）
const body = try cs.listAccounts();
defer allocator.free(body);
var parsed = try std.json.parseFromSlice(MyKfList, allocator, body, .{});
defer parsed.deinit();
for (parsed.value.kf_list) |kf| { ... }
```

```zig
// ✅ v0.4.4
const parsed = try cs.listAccounts();
defer parsed.deinit();
for (parsed.value.kf_list) |kf| {
    std.debug.print("{s} / {s}\n", .{ kf.kf_account, kf.nickname });
}
```

---

#### ③ `officialaccount/user.OpenidList.openids` → `.data.openid`

- **变更**：微信 `cgi-bin/user/get` 的真实响应把 openid 数组放在 `data.openid` 里，
  旧结构把 `openids` 放在顶层，永远解析为空。字段整体下移一层。
- **源码**：`src/officialaccount/user/mod.zig:32`

```zig
pub const OpenidList = struct {
    total: i64 = 0,
    count: i64 = 0,
    next_openid: []const u8 = "",
    data: struct {
        openid: []const []const u8 = &.{},
    } = .{},
};
```

- 影响面：`getOpenidList(next_openid)`（`src/officialaccount/user/mod.zig:154`，返回 `!std.json.Parsed(OpenidList)`）
  与 `getBlackList(begin_openid)`（`src/officialaccount/user/mod.zig:331`）的**同结构**返回值。
- **不迁移的后果**：**编译失败**（`no field named 'openids'`）。这一条是好事——
  旧字段名在新结构里根本不存在，编译器会拦住你。

```zig
// ❌ v0.4.3
const parsed = try oa.getUser().getOpenidList("");
defer parsed.deinit();
for (parsed.value.openids) |id| { ... }
```

```zig
// ✅ v0.4.4
const parsed = try oa.getUser().getOpenidList("");
defer parsed.deinit();
for (parsed.value.data.openid) |id| { ... }
```

> **顺带**：如果你只是为了"拿全部 openid"，v0.4.4 新增了分页封装，
> 自带游标不推进的兜底（避免死循环），直接返回 `[]const []const u8`：
> `listAllUserOpenIDs()`（`src/officialaccount/user/mod.zig:358`）
> 与 `getAllBlackList()`（`src/officialaccount/user/mod.zig:396`）。
> 用它们可以彻底绕开对 `OpenidList` 字段布局的依赖。

---

#### ④ `openplatform/account` 四方法的签名改为接收 `authorizer_access_token`

- **变更**：`createOpenAccount` / `getOpenAccount` / `bind` / `unbind` 从"只收 appid、
  不注入 token"改为**多收一个 `authorizer_access_token` 参数**，并以 `?access_token=` 注入 URL。
  修复前误用了 component token 且 URL 上没有 token，调用必然被微信拒绝。
- **源码**：`src/openplatform/account/mod.zig:61`（createOpenAccount）、`:101`（getOpenAccount）、
  `:139`（bind）、`:174`（unbind）。签名形状：

```zig
pub fn createOpenAccount(self: *Self, app_id: []const u8, authorizer_access_token: []const u8) ![]u8;
pub fn getOpenAccount(self: *Self, app_id: []const u8, authorizer_access_token: []const u8) ![]u8;
pub fn bind(self: *Self, app_id: []const u8, open_app_id: []const u8, authorizer_access_token: []const u8) !void;
pub fn unbind(self: *Self, app_id: []const u8, open_app_id: []const u8, authorizer_access_token: []const u8) !void;
```

- **不迁移的后果**：编译失败（参数个数不符）。**注意**：旧签名即使能编译，
  线上也会拿到 `errcode != 0`——所以这不是"可以拖一拖"的变更。
- `authorizer_access_token` 从哪来：新增的
  `Context.getAuthrAccessToken(allocator, authorizer_appid)`（`src/openplatform/context/mod.zig:82`，
  带缓存，缓存 key `authorizer_access_token_{appid}`）与
  `refreshAuthrAccessToken(...)`（`src/openplatform/context/mod.zig:101`，
  走 `api_authorizer_token`）。完整链路见 [`../doc/api_guide.md`](../doc/api_guide.md) §9。

```zig
// ❌ v0.4.3（签名不含 token）
const open_appid = try account.createOpenAccount(app_id);
```

```zig
// ✅ v0.4.4
const authr_token = try op.getContext().getAuthrAccessToken(allocator, app_id);
defer allocator.free(authr_token);

const open_appid = try account.createOpenAccount(app_id, authr_token);
defer allocator.free(open_appid);
```

---

#### ⑤ `middleware.handleServerMessage` 新增 `expected_app_id` 参数

- **变更**：解密后**强制校验**消息尾部携带的 AppID 与预期接收方一致，不一致返回
  `error.AppIDMismatch`（防跨账号伪造消息）。因此必须把"你是谁"传进去。
- **源码**：`src/middleware/wechat_handler.zig:120`

```zig
pub fn handleServerMessage(
    allocator: std.mem.Allocator,
    aes_key: []const u8,
    expected_app_id: []const u8,
    encrypted_xml: []const u8,
) !DecryptedMessage
```

- 参数位置：`expected_app_id` 插在 `aes_key` 与 `encrypted_xml` 之间（**不是**追加在末尾）。
- `aes_key` 校验：长度必须为 32 字节（原始 AES key），否则 `error.InvalidArgument`。
- **不迁移的后果**：编译失败。若你把 `encrypted_xml` 传到了 `expected_app_id` 的位置，
  类型都是 `[]const u8`，编译器**不会**报错，但运行期会立刻 `error.AppIDMismatch`——
  请按参数名核对位置。

```zig
// ❌ v0.4.3
var msg = try handleServerMessage(allocator, aes_key, encrypted_xml);
defer msg.deinit(allocator);
```

```zig
// ✅ v0.4.4
var msg = try handleServerMessage(allocator, aes_key, cfg.app_id, encrypted_xml);
defer msg.deinit(allocator);
```

---

#### ⑥ 删除 `work/material.getMediaList`

- **变更**：该端点（`/cgi-bin/material/get_materiallist`）**在企业微信侧不存在**，
  旧方法无论如何都拿不到数据，故整方法删除，**没有同名替代品**。
- **源码**：`src/work/material/mod.zig`（v0.4.4 中确认不存在 `getMediaList`；
  可用方法为 `upload`（:116）、`getTempFile`（:163）、`getTempFileWithLimit`（:175）、
  `getTempFileToFile`（:187）、`getTempFileToFileWithLimit`（:198））。
- **不迁移的后果**：编译失败（`no field or member function named 'getMediaList'`）。
- **迁移做法**：企业微信没有"素材列表"接口。请改为**自己记账**
  ——上传时把返回的 `media_id`（`UploadResponse.media_id`）落到你的库里，
  下载时用 `getTempFile` / `getTempFileToFile` 按 id 拉取。

---

#### ⑦ `work/msgaudit.getRoomInfo` 重写（真实端点 + 新响应结构）

- **变更**：端点从旧路径改为真实的
  `POST /cgi-bin/msgaudit/groupchat/get`（`src/work/msgaudit/mod.zig:30`），
  请求体 `{"roomid":"..."}`，响应结构整体替换。
- **入参签名不变**：`getRoomInfo(self: *Self, roomid: []const u8) !std.json.Parsed(RoomInfoResponse)`
  （`src/work/msgaudit/mod.zig:120`）。
- **变的是响应类型**（`src/work/msgaudit/mod.zig:42`）：

```zig
pub const RoomInfoResponse = struct {
    errcode: i64 = 0,
    errmsg: []const u8 = "",
    roomname: []const u8 = "",
    creator: []const u8 = "",
    room_create_time: i64 = 0,
    notice: []const u8 = "",
    members: []RoomMember = &.{},   // RoomMember { memberid: []const u8 }
};
```

- **不迁移的后果**：**静默行为变化**——如果你的旧代码是 `std.json.parseFromSlice` 到自定义
  结构体（而不是用 SDK 的 `RoomInfoResponse`），改端点后字段可能全部解析成默认值 `""`/`0`，
  编译器不会提醒你。请对照上面的字段名逐个核对（`members[].memberid` 尤其容易漏）。

```zig
// ✅ v0.4.4
const parsed = try audit.getRoomInfo(roomid);
defer parsed.deinit();
for (parsed.value.members) |m| std.debug.print("{s}\n", .{m.memberid});
```

---

#### ⑧ `work/msgaudit.getAgreeInfo` 重写（入参结构 + 响应结构）

- **变更**：端点改为真实的 `POST /cgi-bin/msgaudit/check_single_agree`
  （`src/work/msgaudit/mod.zig:34`）。**签名与响应结构均为重写**，
  CHANGELOG 将其列为"公开 API 变更"。
- **v0.4.4 签名**（`src/work/msgaudit/mod.zig:161`）：

```zig
pub fn getAgreeInfo(self: *Self, req: AgreeInfoRequest) !std.json.Parsed(AgreeInfoResponse)
```

相关类型（`src/work/msgaudit/mod.zig:65` / `:74` / `:82` / `:93`）：

```zig
pub const AgreeInfoRequest = struct { info: []const AgreeInfoEntry = &.{} };
pub const AgreeInfoEntry = struct { userid: []const u8 = "", exteranalopenid: []const u8 = "" };

pub const AgreeInfo = struct {
    status_change_time: i64 = 0,
    userid: []const u8 = "",
    exteranalopenid: []const u8 = "",
    agree_status: []const u8 = "",   // "Agree" / "Disagree"
};
pub const AgreeInfoResponse = struct {
    errcode: i64 = 0,
    errmsg: []const u8 = "",
    agreeinfo: []AgreeInfo = &.{},
};
```

- **⚠️ v0.4.3 的确切旧签名请以你本地的 v0.4.3 checkout 为准**——这是一次整体重写，
  不是加一个参数，本文不复述旧形状以免误导。迁移目标形状就是上面两个 `pub const`。
- **注意拼写**：字段名是微信官方笔误 `exteranalopenid`（少一个 `n`），
  请求和响应都使用这个拼写。**不要"修正"成 `externalopenid`**，
  否则 `.ignore_unknown_fields = true` 会让你静默拿到空串。
- **不迁移的后果**：入参结构不同 → 编译失败；响应字段不同 → 静默零值。

---

#### ⑨ `work/appchat` 响应结构：`ChatInfo` 增加 `chat_info` 内层，`chat_id` → `chatid`

- **变更**：企业微信 `GET /cgi-bin/appchat/get` 的真实返回把群字段包在 `chat_info` 里，
  key 也是 `chatid`（不是 `chat_id`）。旧结构平铺在顶层，永远解析为空。
- **源码**：`src/work/appchat/mod.zig:36`

```zig
pub const ChatInfo = struct {
    errcode: i64 = 0,
    errmsg: []const u8 = "",
    chat_info: ChatInfoInner = .{},
};

pub const ChatInfoInner = struct {   // src/work/appchat/mod.zig:42
    chatid: []const u8 = "",
    name: []const u8 = "",
    owner: []const u8 = "",
    userlist: [][]const u8 = &.{},
};

pub const CreateChatResponse = struct {  // src/work/appchat/mod.zig:58
    errcode: i64 = 0,
    errmsg: []const u8 = "",
    chatid: []const u8 = "",   // 旧字段名 chat_id
};
```

- **不迁移的后果**：**静默零值**（不是编译错误！）。
  字段名是字符串、缺字段时 `std.json` 用默认值 `""`，所以
  `resp.value.name` 会变成空串、`resp.value.userlist` 变成空数组，
  而 `chat_info` 那层如果被忽略，你会以为"这个群没有成员"。
  请把 `.chat_info.chatid` / `.chat_info.name` / `.chat_info.userlist` 逐字核对。

---

### 1.2 v0.4.3 → v0.4.4：**不改也能编译过**，但契约变了

这几条不报编译错，是升级中最容易"升完看起来没事、线上悄悄变错"的地方。

#### ⑩ `miniprogram/auth.checkEncryptedData` 请求体改为 JSON

- **变更**：请求体改为 JSON（此前构造出的体是非法的）。
- **签名不变**：`checkEncryptedData(self: *Self, encrypted_msg_hash: []const u8) !std.json.Parsed(RspCheckEncryptedData)`
  （`src/miniprogram/auth/mod.zig:156`）。
- **影响**：调用点无需改，但如果你此前在**用自己的代码绕过 SDK 直接请求该端点**、
  或 mock 了请求体做断言，需要同步改成 JSON。
- **为什么之前是错的**：见 §3.2 的"手写编码点"话题，与
  [`OPEN_ITEMS.md`](OPEN_ITEMS.md) 的编码收敛条目同源。

#### ⑪ `miniprogram/riskcontrol` 双收 `unoin_id` + `union_id` 兜底

- **变更**：`unoin_id`（微信官方文档中的真实 key，**官方笔误**）为主解析，
  另加 `union_id` 作为别名兜底（`src/miniprogram/riskcontrol/mod.zig:32`-`35`）。
- **推荐读法**：`getUnionId()`（`src/miniprogram/riskcontrol/mod.zig:44`），
  返回两者中非零的那个。
- **影响**：如果你直接读字段，继续读 `unoin_id` 也能工作；但建议改用 `getUnionId()`，
  这样微信日后修正笔误时你不用改代码。

#### ⑫ 其他解析契约修复（调用点无需改，但 mock / 断言要对齐）

CHANGELOG `[0.4.4] → Fixed` 段落列出了一批"字段名逐字对齐微信真实返回"的修复。
**这些不影响你的生产调用签名**，但会影响：

- 你自己写的 **MockTransport 响应夹具**（字段名要跟着改）；
- 你对响应结构体字段的**断言**。

要点（全部来自 CHANGELOG `[0.4.4]`）：
`vaild`（小程序 auth 官方笔误）、`phoneNumber`/`purePhoneNumber`/`countryCode`（camelCase）、
`img_size` 的 `w`/`h`、`watermark`、tcb 数据库 5 接口的 query JSON 转义、
virtualpayment 的 `env` 序列化为**数字** `0`/`1`（不是字符串）、
work/material 的 `created_at` 为**字符串**（`src/work/material/mod.zig:84` 的
`UploadResponse`，其中 `created_at: []const u8` 在 `:91`，与 Go 参考的 `string` 一致）。

### 1.3 v0.4.3 → v0.4.4：弃用标注（**方法未删、签名未改**，可暂不迁移）

v0.4.4 在顶层文档（`src/miniprogram/mod.zig` 的 doc comment）标注了三个"重复入口"。
**它们都保留、签名不变**，不迁移不会编译失败，只是功能面重复。

| 已弃用 | 位置 | 推荐替代 | 替代位置 | 为何推荐 |
|---|---|---|---|---|
| `MiniProgram.getMessage` | `src/miniprogram/mod.zig:90` | `getSubscribe().send` / `sendGetMsgId` | `src/miniprogram/subscribe/mod.zig:125` / `:132` | 旧入口的 `data` 要求调用方**预拼 JSON 原始字符串**；新入口用类型化 `DataEntry`，且 `sendGetMsgId` 能拿到 msgid |
| `MiniProgram.getContent` | `src/miniprogram/mod.zig:145` | `getSecurity().msgSecCheck` | `src/miniprogram/security/mod.zig:32` | 同一端点（`msg_sec_check`）两处入口，语义归属内容安全域；契约等价（都带必填 `openid`/`scene`） |
| `MiniProgram.getBusiness().getPhoneNumber` | `src/miniprogram/mod.zig:155` → `src/miniprogram/business/mod.zig:61` | `getAuth().getPhoneNumber` | `src/miniprogram/auth/mod.zig:118` | 新签名更简（直接收 `code`，旧的要包 `GetPhoneNumberRequest`），归属登录域，响应含 `errcode`/`errmsg` |

> **注意替代品的签名差异**（迁移时容易踩）：
> - `subscribe.send(self: *Self, msg: Message) !void` —— 只收一个 `Message`。
> - `security.msgSecCheck(self: Security, allocator, openid, content, scene) ![]u8`
>   —— `Security.init(ctx)` **不**吃 allocator，allocator 要传给方法。
> - `auth.getPhoneNumber(self: *Self, code: []const u8) !std.json.Parsed(GetPhoneNumberResponse)`
>   —— 收裸 `code`，不是 `GetPhoneNumberRequest`。

### 1.4 更早版本的破坏性变更（如果你从更早的 tag 升上来）

#### v0.3.0 —— JSON 返回 API 改为所有权转移（大改，影响约 30 处）

- **变更**：JSON 接口返回类型由 `T` 改为 `std.json.Parsed(T)`，
  调用方需读 `.value.*` 并**必须 `deinit()`**。
- **为什么**：消除"结构体字段借用响应 body"导致的 use-after-free。
- **不迁移的后果**：编译失败为主；漏 `deinit` 会变成**内存泄漏**（`zig build test` 会抓到）。
- **同类变更**：`pay/refund` / `pay/transfer` / `pay/redpacket` / `pay/order` 的 XML 响应
  所有权随返回值转移，新增 `deinit()`（如 `src/pay/order/mod.zig:57`
  的 `PreOrder.deinit`、`src/pay/refund/mod.zig:38` 的 `RefundResult.deinit`）。
  **拿到 v2 支付返回值后务必调用 `deinit`。**
- 细节见 `CHANGELOG.md` 的 `[0.3.0]` 段落。

#### v0.4.0 —— 纯新增，无破坏性变更

补齐 miniprogram 17 个子模块、顶层懒加载工厂（`getXxx`）与导出。
若你从 v0.3.0 升到 v0.4.4，**不需要**为 v0.4.0 单独做迁移。

---

## 2. 升级操作步骤

### 2.1 submodule 型消费者（如 `heysen_saas` 的 `api/zwechat`）

你的仓库里 `api/zwechat` 是一个 git submodule，指针记录在**父仓库的 tree 里**。
bump 指针 = 在子模块里 checkout 新 tag，然后在父仓库提交一次新的指针。

```bash
# 1) 在子模块里落到新 tag（v0.4.4）
cd api/zwechat
git fetch --tags
git checkout v0.4.4
git submodule update --init --recursive   # zwechat 现零 Zig 依赖；此步仅为兼容旧 checkout / 未来依赖

# 2) 回到父仓库，查看指针变化
cd ../..
git status            # 应看到 modified: api/zwechat (new commits)
git diff --submodule=log api/zwechat      # 确认落在 v0.4.4

# 3) 按 §1.1 改调用点

# 4) 提交父仓库指针（cron/CI 里通常还需要把子模块也推上去，视你们的流程）
git add api/zwechat
git commit -m "bump zwechat to v0.4.4"
```

> **常见坑**：只 `git commit` 父仓库、忘了子模块本身是否处于 detached HEAD 的预期提交；
> 以及 CI 里没有 `--init --recursive`，导致依赖没拉齐。
> 提交前用 `git diff --submodule=log api/zwechat` 复核，它会明确打印新旧 tag/commit。

### 2.2 依赖 git tag / URL 的消费者

不引 submodule，而是在你的 `build.zig.zon` 里写 URL：

```zig
.zwechat = .{
    // <your-org> 按你们实际托管地址替换
    .url = "git+https://github.com/<your-org>/zwechat?ref=v0.4.4#<commit-sha>",
    .hash = "zwechat-0.4.4-<zig-fetch-给出的 hash>",
},
```

**改 version 的正确做法**（不要手抄 hash，交给 `zig fetch`）：

```bash
# --save 会把 .url 与 .hash 一起写回你的 build.zig.zon
zig fetch --save=zwechat "git+https://github.com/<your-org>/zwechat?ref=v0.4.4"
```

> **注意**：从下一版起 `zwechat` 自身**没有任何三方依赖**（`build.zig.zon` 的
> `.dependencies` 为空），因此没有可照抄的"引 git 依赖"例子——上面的 URL / `zig fetch`
> 是通用写法，换成你要引的任意包即可。

### 2.3 依赖 path 的消费者（同 workspace / monorepo）

把 `build.zig.zon` 的 `.path` 指到新 checkout 即可，无指针概念：

```zig
.zwechat = .{ .path = "path/to/zwechat" },
```

接模块的方式见 [`getting-started.md`](getting-started.md) §2（Zig 0.17 用
`b.dependency("zwechat", ...).module("zwechat")` + `addImport`）。

### 2.4 升级后的验证清单（建议按顺序跑）

```bash
# 1) 先格式化门禁：CI 里 zig build fmt 是绿灯前提（等价 zig fmt --check）
zig build fmt

# 2) 全量单元测试（1408 个内联测试，零内存泄漏）
#    在 zwechat 自己的 checkout 里跑；它同时是"编译门"，会实例化绝大多数公开 API
#    若你用 v2 mTLS，记得带上 -Dmtls=true，否则 mTLS 用例覆盖不到
cd path/to/zwechat && zig build test

# 3) 你自己的项目构建（签名变更会在这里全部暴露）
zig build

# 4) 你自己的测试
zig build test
```

> **工具链提示**：`build.zig.zon` 的 `.minimum_zig_version = "0.17.1"`，CI 现在钉
> **`0.17.1` 正式版**（`.github/workflows/ci.yml` 从 `ziglang.org/download/0.17.1/` 下载）。
> **请使用 0.17.1 或更新的版本**：0.17.1 给 `std.http.Reader` 加了必填字段 `side`
> （区分 request/response 无 Content-Length 时的定界语义），本仓 `util/mtls.parseResponse`
> 已适配；因此 **`0.17.0` 已编译不过本仓库**。更早的 dev 快照（如 `0.17.0-dev.2151`）
> 同样不行（`net_read` 载荷形态也不同）。
> 换工具链本身就可能引入编译错误，与 SDK 升级分开提交，便于定位。

---

## 3. 通用策略

### 3.1 语义化版本约定（务必读完再决定"能不能自动升"）

- 版本号遵循 [SemVer 2.0.0](https://semver.org/spec/v2.0.0.html)，
  CHANGELOG 遵循 [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)。
- 但当前处于 **`0.x`** 阶段：**minor 位（`0.4` → `0.5`）允许不兼容变更**，
  v0.4.3 → v0.4.4 这次是 **patch 位却带了 9 处签名变更**——
  因为上游把契约修复成批发布，且项目在 `0.x` 明确声明
  "公开 API 变更记录（契约修正，**非兼容性保证**）"（AGENTS.md 的「移植备注」小节）。
- **实务结论**：
  1. **不要**假设 patch 位可以无痛升级，每次 bump 都跑 §2.4 的四步；
  2. 升级前先读 `CHANGELOG.md` 新版本段落的 **`### Changed`** 子节，
     "公开 API 变更" 全部列在那里；
  3. 把 SDK 升级做成**独立提交**（尤其 submodule 指针），不要和其它改动混在一起，
     否则回滚时要一起回滚。

### 3.2 用 API 面门禁自查你的用法

本仓库在 **v0.4.5** 引入了 API 面门禁（外部评审建议，把"公开签名快照"固化下来）：

```
tools/api_surface_check.sh        # 检查脚本（对外接口稳定）
tools/api_surface.zig             # 解析器（基于 std.zig.Ast；tools/api_surface.awk 保留作交叉校验参考）
api/surface.txt                   # 公开 API 面快照基线
```

用法：对当前 checkout 生成 / 比对公开 API 面，**你可以在升级前先跑一次、
在升级后再跑一次，diff 出"我要动的行"**：

```bash
bash tools/api_surface_check.sh
```

> **规则**（也是本仓库自己的 CI 门禁，见 `.github/workflows/ci.yml` 的
> "Check Public API Surface" 步骤）：**删除 / 改名公开符号必须在 `CHANGELOG.md`
> 的最新段落或 `[Unreleased]` 里写明**（`容器.旧名` 或 `容器.字段.子字段`，
> **只写裸叶名不认**），否则 CI 失败；`--update` 用于刷新 `api/surface.txt` 基线。
> 每个 `pub fn` 除了 `pub fn` 行还会生成一行 `sig`（参数类型 + 返回类型），
> **改参数 / 返回类型同样会触发门禁**。已知漏报：类型文本里的字符串字面量会归成
> `""`（改 `@import` 路径不触发）、内联匿名类型的类型文本截到 `{`。
>
> 更省事的兜底：直接 `zig build`，让编译器把缺失 / 变形的符号一次性列出来。

### 3.3 测试与格式化门禁

- **`zig build test`**：在 zwechat checkout 里是"1408 个内联测试 + 零泄漏"的完整回归；
  在**你的项目**里跑则只覆盖你的调用点。CI 同时跑两者才有意义。
  （`zig build` 里的 `src/test_runner.zig` 是编译门，强制 `@import` 每个子文件——
  否则 Zig 的 dead-strip 会静默跳过带 inline test 的文件，报出 "All 1 tests passed" 的假绿。）
- **`zig fmt --check` / `zig build fmt`**：CI（`.github/workflows/ci.yml`）把
  `zig build fmt` 当作第一步门禁。你的仓库如果 vendored 了 zwechat 源码，
  格式化检查要排除它，否则会因上游风格差异误报。
- **建议**：把"bump SDK"的 PR 里附上 `zig build test` 的输出，
  而不是只写"本地跑过"。

### 3.4 升级前 checklist

- [ ] `git diff --submodule=log`（或 `zig fetch --save` 后的 `git diff build.zig.zon`）确认落到目标 tag
- [ ] 读新版本 CHANGELOG 的 `### Changed`（"公开 API 变更"）
- [ ] 升级到 v0.4.5 之后：**若你用微信支付 v2 的 `root_ca`（mTLS），确认构建带上 `-Dmtls=true`**（见 §1.0），并处理新增的 `error.MtlsNotEnabled` / `error.OpenSslNotAvailable`
- [ ] 逐个对照 §1.1 的 9 条，特别检查 §1.2 那几条**不会编译失败**的静默变更
- [ ] `zig build` → 修完所有编译错误
- [ ] `zig build test`（自己 + 若 vendored 则连同 zwechat）
- [ ] 检查是否有新增的 `deinit()` 义务（`Parsed(T)` / pay v2 返回值）
- [ ] mock 夹具/断言同步（字段名逐字对齐）
- [ ] 独立提交，提交信息写明 `bump zwechat to vX.Y.Z`

---

## 4. 进一步参考

| 想知道什么 | 去哪 |
|---|---|
| 版本演进的完整叙述 | [`../CHANGELOG.md`](../CHANGELOG.md) |
| 接口的当前形状（必读，含 §9 开放平台授权链路） | [`../doc/api_guide.md`](../doc/api_guide.md) |
| 公共 API 索引（部分章节早于 v0.4.4，以源码为准） | [`api-reference.md`](api-reference.md) |
| 从 Go SDK 迁移 | [`migration-from-go.md`](migration-from-go.md) |
| 架构与内存所有权约定 | [`architecture.md`](architecture.md) |
| 已知取舍与开放项 | [`OPEN_ITEMS.md`](OPEN_ITEMS.md) |
| 首次接入 | [`getting-started.md`](getting-started.md) |
| 维护者的决策记录 | [`../AGENTS.md`](../AGENTS.md) 的「移植备注」小节 |
