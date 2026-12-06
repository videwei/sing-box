# 项目结构与学习/维护路线（面向 Go 入门者）

> 目标：先给你一张"整个项目长什么样"的地图，再给一条**可执行**的入门路线，
> 最后讲清楚"维护这样一个项目"要遵守哪些纪律。
>
> 配套：[Xray-core-新手上手指南.md](Xray-core-新手上手指南.md)、[请求生命周期-代码走读.md](请求生命周期-代码走读.md)、
> [组件视角-数据如何在组件间传递.md](组件视角-数据如何在组件间传递.md)。

---

# 第一部分：整个项目的结构

## 1.1 一页纸总览

```
xray-core/                       ~1100 个 .go 文件
├── main/          64 个文件     进程入口、子命令、配置格式加载、插件总装
├── core/          14 个文件     容器：Instance / Feature / 总配置 / 启动
├── features/      18 个文件     只有接口：inbound/outbound/routing/dns/policy/stats
├── app/          149 个文件     features 的实现：dispatcher/proxyman/router/dns/log/...
├── proxy/        201 个文件     协议实现：socks/http/vless/vmess/trojan/ss/...（入站+出站）
├── transport/    385 个文件     连接层：internet(监听/拨号/tls/reality/ws/grpc/kcp/hysteria) + pipe
├── common/       247 个文件     基础设施：buf/net/session/serial/protocol/crypto/errors/...
├── infra/         71 个文件     配置层(conf) + protobuf 生成(vprotogen) + 格式检查(vformat)
├── testing/       33 个文件     集成场景测试 + 测试用 tcp/udp 服务器 + mocks
└── .github/       16 个文件     CI：test(格式/proto/三平台测试) + release(多平台构建) + docker
```

**一句话记法**：

> `features` **定接口**，`app` **给实现**，`proxy` **做协议**，`transport` **做连接**，
> `common` **做工具**，`core` **做容器**，`main` **做装配**，`infra` **做配置**。

## 1.2 分层依赖（理想 vs 现实）

**理想的分层方向**（箭头 = import）：

```
main ──► core ──► features ◄── app
  │                  ▲          │
  │                  └──────────┤
  └──► infra/conf ──────────────┤
                                ▼
                             proxy ──► transport ──► common
```

**现实中存在的"反向依赖"**（都是刻意的，改动时要注意）：

| 位置 | import 了 | 为什么 |
|---|---|---|
| `common/buf` | `features/stats`、`transport/internet/stat` | Buffer 读写要顺便统计字节数 |
| `common/session` | `features/outbound`、`features/routing` | session 里要放 outbound 对象和路由接口 |
| `proxy` | `app/dispatcher` | 需要 `SizeStatWriter` 做用户级统计 |

> 结论：**不要用"目录层级"去判断依赖关系**。查依赖请用 `grep`/`go list -deps`。
> 新增跨层依赖前，先看有没有现成的接口（`features/`）可以绕开。

## 1.3 目录树（带注释）

```
.
├── main/                          进程入口
│   ├── main.go                    main() 只做两件事：补默认命令、交给 base.Execute
│   ├── run.go                     run 子命令：LoadConfig → core.New → Start
│   ├── json/ toml/ yaml/          注册三种配置格式的 Loader
│   ├── confloader/                从文件/HTTP/stdin 读配置
│   ├── commands/
│   │   ├── base/                  子命令框架（flag、help、env）
│   │   └── all/                   所有命令：api/ uuid/ x25519/ mldsa65/ wg/ convert/ tls/ ...
│   └── distro/all/all.go          ★ 插件总装：一长串 `_ "…/proxy/…"` 空导入
│
├── core/                          容器
│   ├── xray.go                    Instance：AddFeature / RequireFeatures / Start / Close
│   ├── config.proto               Config / InboundHandlerConfig / OutboundHandlerConfig
│   ├── config.go                  LoadConfig、ConfigFormat 注册
│   ├── context.go                 ctx ↔ Instance 互转
│   └── functions.go               CreateObject / StartInstance / Dial（给库使用者）
│
├── features/                      只有接口
│   ├── feature.go                 Feature = HasType + Runnable
│   ├── inbound/ outbound/         管理器和 Handler 接口
│   ├── routing/                   Dispatcher / Router / Balancer / Context
│   ├── dns/ policy/ stats/        各类能力的抽象
│   └── extension/                 观测/上下文接收（给 observatory 用）
│
├── app/                           features 的实现
│   ├── dispatcher/                ★ 中枢：Dispatch / routedDispatch / sniffer
│   ├── proxyman/                  ★ 入站/出站管理器
│   │   ├── inbound/               Manager + AlwaysOnInboundHandler + tcp/udp/ds worker
│   │   └── outbound/              Manager + Handler（包统计、域名策略）
│   ├── router/                    路由规则、balancer、strategy、lua 脚本规则
│   ├── dns/                       DNS 服务器/客户端/fakedns
│   ├── policy/ log/ stats/        策略、日志、统计
│   ├── commander/                 gRPC 控制面（AddInbound/RemoveUser/Stats…）
│   ├── observatory/               出站健康观测（含 burst）
│   ├── metrics/                   HTTP 端点：expvar + pprof + 指标
│   ├── geodata/                   geoip/geosite 数据下载
│   └── version/                   版本能力开关
│
├── proxy/                         协议（每个目录 = 一个协议，多数同时有 inbound/outbound）
│   ├── proxy.go                   ★ Inbound/Outbound 接口 + Vision(padding/splice)
│   ├── freedom/ socks/ http/      直连 / 明文代理
│   ├── shadowsocks/ shadowsocks_2022/ vmess/ vless/ trojan/  加密代理
│   ├── hysteria/ masque/ wireguard/ tun/                     QUIC/隧道/网卡
│   ├── dokodemo/ loopback/ dns/                              内部工具
│   └── vless/{inbound,outbound,encoding,encryption,multiplex,reverse}/
│
├── transport/                     连接层
│   ├── link.go                    Link{Reader, Writer}
│   ├── pipe/                      组件间的缓冲管道（带背压）
│   └── internet/
│       ├── dialer.go listener.go  拨号/监听的注册表（按 protocol_name）
│       ├── tcp/ udp/              最底层
│       ├── tls/ reality/          安全层
│       ├── websocket/ grpc/ httpupgrade/ splithttp/ xdrive/ kcp/   传输
│       ├── hysteria/ masque/      QUIC 系（自带传输+认证）
│       ├── headers/               伪装头（http 等）
│       ├── finalmask/             抗封锁的包级伪装
│       └── stat/ tagged/          统计包装、按 tag 拨号
│
├── common/                        基础设施（读代码时随用随查）
│   ├── buf/                       ★ 池化 Buffer、MultiBuffer、readv/writev、Copy
│   ├── net/                       地址/端口/网络类型
│   ├── session/                   ★ Inbound/Outbound/Content（ctx 里的请求上下文）
│   ├── serial/                    TypedMessage（配置多态）
│   ├── protocol/                  请求头/地址解析/用户
│   ├── errors/                    errors.New(...).Base(err)
│   ├── crypto/ geodata/ log/ task/ signal/ retry/ ...
│   └── xudp/ antireplay/ uuid/ ...
│
├── infra/
│   ├── conf/                      ★ JSON DTO + Build() → protobuf
│   ├── vprotogen/                 .proto → .pb.go（无需装 protoc）
│   └── vformat/                   gofumpt + import 规范检查
│
└── testing/
    ├── scenarios/                 ★ 端到端：进程内起实例，真实跑协议
    ├── servers/{tcp,udp,http}/    测试用服务器
    └── mocks/                     接口 mock
```

## 1.4 "我想找 X，该看哪"

| 我想… | 看这里 |
|---|---|
| 加一个子命令 | `main/commands/all/` + `main/commands/base/` |
| 改配置字段 | `infra/conf/*.go`（DTO + Build）→ 对应 `*.proto` |
| 加一个协议 | `proxy/<name>/` + `main/distro/all/all.go` + `infra/conf/` |
| 加一个传输 | `transport/internet/<name>/`，`RegisterTransportDialer/Listener` |
| 改路由规则 | `app/router/`（condition.go 是匹配逻辑） |
| 改 DNS 行为 | `app/dns/` |
| 改统计口径 | `app/dispatcher/stats.go`、`app/stats/` |
| 用 gRPC 控制 | `app/commander/` + `main/commands/all/api/` |
| 找"这条日志是谁打的" | 直接 grep 日志字符串 |

---

# 第二部分：作为 Go 入门者，怎么入手

## 2.1 前置知识自检

**Go 语法（够用即可，不用全学）**

- [ ] 接口、接口嵌入、类型断言 `x.(T)`
- [ ] `context.Context`（取消、超时、传值）
- [ ] goroutine + channel + `select`
- [ ] `sync.Mutex` / `sync.Once` / `sync.Pool`
- [ ] `error` 与包装（本项目用 `errors.New(...).Base(err)`）
- [ ] `init()`、包导入、`_ "pkg"` 空导入
- [ ] `reflect`（只需看懂 `RequireFeatures`）
- [ ] 泛型（项目里很少，看到 `[T any]` 不慌即可）

**网络（比 Go 更重要）**

- [ ] TCP 三次握手、四次挥手、半关闭
- [ ] 字节序、`ATYP+ADDR+PORT` 这类协议头布局
- [ ] TLS 1.3 握手、record 层、SNI/ALPN
- [ ] UDP 与 MTU、分片
- [ ] 代理的本质："拨号到服务器 + 在头里写目标地址"

## 2.2 三阶段路线（每阶段都有"验收"）

### 阶段 A：会用 + 看懂骨架（第 1 周）

**做什么**

1. 装 Go 1.27+，配 `GOPROXY`，`go build ./main`；
2. 写一份最小 `config.json`（socks 入站 + freedom 出站），跑通 `curl -x socks5h://…`；
3. 读 5 个文件：`core/config.proto`、`core/xray.go`、`common/type.go`、`features/feature.go`、`proxy/proxy.go`；
4. 用 `-dump` 观察自己的 JSON 被补全成什么。

**验收**：能回答"配置里的 `protocol: "socks"` 在哪一步变成 `*socks.Server`"。

### 阶段 B：跟完一条连接（第 2 周）

**做什么**

1. 按 [请求生命周期-代码走读.md](请求生命周期-代码走读.md) 的 7 个阶段，逐段读并做笔记；
2. 在 `worker.callback`、`routedDispatch` 各加一行 `LogDebug`，用 `logLevel: debug` 观察；
3. 读 `transport/link.go`、`transport/pipe/impl.go`、`common/buf/io.go`，理解"数据怎么流动"。

**验收**：能默画出 `worker → proxy → dispatcher → router → outbound → dial` 的调用链，并说清每一棒传的是什么类型。

### 阶段 C：动一次手（第 3–4 周）

按难度从低到高，**任选其一**：

| 难度 | 任务 | 涉及 |
|---|---|---|
| ★ | 补注释/文档（比如给 `proxy/hysteria/protocol.go` 的报文格式加注释） | 无风险 |
| ★★ | 写一个单元测试（给 `proxy/socks` 的某个解析函数加边界用例） | `testing` |
| ★★ | 加一个配置字段（如某个协议的一个小开关），跑 `vprotogen` + `conf` DTO | 配置全链路 |
| ★★★ | 修一个 `bug`（先复现、写回归测试、再改） | 理解上下文 |
| ★★★★ | 加一个最小协议/传输（照抄 freedom/socks 的结构） | 架构理解 |

## 2.3 工具链与常用命令

```bash
# 构建 / 运行
go build -o xray.exe ./main
./xray.exe run -test -c config.json     # 只校验配置
./xray.exe run -dump -c config.json     # 打印合并后的配置
./xray.exe version

# 测试（先跑单包，别一上来 ./...）
go test ./proxy/socks/...
go test ./proxy/hysteria/...
go test -run TestSocksBridgeTCP ./testing/scenarios/ -v

# 代码规范（CI 会卡这两个）
go run ./infra/vformat/main.go  -mode check -pwd ./
go run ./infra/vprotogen/main.go -mode check -pwd ./

# 改了 .proto 之后重新生成（不需要装 protoc）
go run ./infra/vprotogen/main.go -pwd ./

# 常用小工具
./xray.exe uuid
./xray.exe x25519
./xray.exe mldsa65
./xray.exe wg
```

**调试建议**

- 日志：把 `logLevel` 调到 `debug`；访问日志会记录 `detour`（走了哪个出口）；
- `app/metrics` 可以开一个 HTTP 端点，暴露 `expvar`、`pprof`（排查 goroutine 泄漏很好用）；
- 断点：VS Code + `dlv` 直接 attach 到 `go build` 出来的二进制；
- 复现：优先用 `testing/scenarios` 的写法（进程内起实例），比手动起进程快得多。

## 2.4 读代码的方法（比"从 main 往下读"有效）

1. **自顶向下找边界**：`main → core → proxyman → proxy`，只看接口和 `Process`；
2. **自底向上找实现**：想找 `routing.Dispatcher` 的实现？`grep -rn "func .*DispatchLink" --include=*.go`；
3. **顺着日志读**：grep 日志字符串，立刻定位到文件行；
4. **顺着类型读**：`go doc github.com/xtls/xray-core/proxy`，看接口定义；
5. **一次只追一条线**：不要同时看 vless + reality + mux，会晕。

---

# 第三部分：如何"维护"这样的项目

## 3.1 CI 门禁（提 PR 前必须过）

`.github/workflows/test.yml`：

| Job | 命令 | 说明 |
|---|---|---|
| 格式检查 | `go run ./infra/vformat/main.go -mode check` | gofumpt + import 分组 |
| Protobuf 检查 | `go run ./infra/vprotogen/main.go -mode check` | `.pb.go` 必须与 `.proto` 同步 |
| 测试 | `go test -timeout 1h -v ./...`（Win/Linux/macOS 三平台） | 任何平台挂都挂 |

发布：`.github/workflows/release.yml` 用 `-trimpath` + `-ldflags "-X github.com/xtls/xray-core/core.build=..."` 交叉编译多平台。

## 3.2 贡献规则（`CONTRIBUTING.md` 摘要）

- **Bug 修复**：必须关联 issue，说明复现与验证，尽量补回归测试；
- **新功能**：先在 issue 里提方案，等维护者接受再写；
- **重构**：先提范围，证明"减少了复杂度"，并保证可观察行为不变；
- **AI 政策**：AI 参与的 PR 必须由人负责、能解释每一行；agent 主导的 PR 要贴完整对话记录并标注 co-author；
- **审查**：维护者可以因为"缺证据"直接要求补充或关闭。

## 3.3 兼容性纪律（维护这个项目最重要的部分）

| 对象 | 规则 |
|---|---|
| **protobuf 字段号** | 永远不要改已有字段的编号/类型；废弃用 `reserved`（`core/config.proto` 里已有 `reserved 3`） |
| **配置格式** | 旧 JSON 必须还能用；新字段只能是可选；删字段要先 `PrintRemovedFeatureError` 给出迁移提示（如 `allowInsecure`） |
| **协议行为** | 改动必须"新↔旧"双向互通（CONTRIBUTING 明确要求） |
| **传输协议名** | `RegisterTransportDialer("ws", …)` 的名字是配置的一部分，不能随便改 |
| **REALITY 的 session_id 布局** | 改了等于让所有旧客户端失效（还有 `minClientVer` 兜底） |
| **VLESS 的 UUID 语义** | validator 会清零第 6/7 字节，这是 `VlessRoute` 的约定，不要"修" |

## 3.4 常见维护任务的操作手册

**① 加一个配置字段（最常见）**

1. 改对应 `.proto`（新字段用新编号，不要复用）；
2. `go run ./infra/vprotogen/main.go -pwd ./`；
3. 在 `infra/conf/xxx.go` 的 DTO 加 `json` tag，并在 `Build()` 里赋值；
4. 在业务代码里读新字段；
5. `go run ./infra/vformat/main.go -mode check` + `go test ./...`。

**② 加一个协议**

见 [Xray-core-新手上手指南.md](Xray-core-新手上手指南.md) 的 checklist：`.proto` → `proxy/<name>/` 实现 → `RegisterConfig` → `infra/conf` → `distro/all` 空导入 → 场景测试。

**③ 升级 Go / 依赖**

- `go.mod` 的 `go` 指令 + `tool` 块；
- 升级 `quic-go` 要同时看 `transport/internet/hysteria`（fork 的 API）；
- 升级后跑三平台测试。

**④ 处理"偶发失败"**

- 先看是不是测试端口冲突（`testing/servers/*/port.go` 有 `PickPort`）；
- 再看 goroutine 泄漏（`app/metrics` 的 pprof）；
- 最后看计时器/超时（`signal.CancelAfterInactivity`）。

## 3.5 Code Review 检查清单（你自己审自己）

- [ ] 错误都处理了吗？有没有吞掉 `err`？
- [ ] 起的 goroutine 有退出路径吗？（`context`/`done`）
- [ ] `buf.Buffer` 的所有权清楚吗？错误路径 `ReleaseMulti` 了吗？
- [ ] 有没有在热路径上做多余分配/拷贝？
- [ ] 新配置字段有默认值吗？旧配置还work吗？
- [ ] 新协议有测试吗？能不能和旧版本互通？
- [ ] 有没有把调试代码/日志级别搞错？
- [ ] `.pb.go` 是生成的吗？跑过 `vprotogen` 吗？

## 3.6 "不要随便碰"清单

| 区域 | 原因 |
|---|---|
| `proxy/proxy.go` 的 Vision/splice | 依赖 TLS 库内部字段（反射+unsafe），改错就崩 |
| `proxy/vless/encryption/` | 密码学 + 线上格式，错一个字节全挂 |
| `proxy/vless/multiplex/` | 并发状态机，最难调 |
| `transport/internet/reality/` | 同上，且依赖 `xtls/reality` 的行为 |
| `.pb.go` | 生成物，改了会被 CI 覆盖 |
| `main/distro/all/all.go` 的顺序 | 影响插件注册与启动顺序 |

---

# 第四部分：30 天计划（可直接照做）

| 周 | 目标 | 产出 | 验收 |
|---|---|---|---|
| 1 | 跑通 + 骨架 | 一份可用的 `config.json`；`-dump` 对比笔记 | 能解释 `protocol → 对象` 的路径 |
| 2 | 跟一条连接 | 手画调用链图；加两行日志验证 | 能说清每一棒传的类型 |
| 3 | 读一个子系统 | 选 `proxy/socks` 或 `app/router`，写一篇笔记 | 能回答"它依赖谁、被谁依赖" |
| 4 | 做一个小改动 | 单测 / 配置字段 / 小 bug 修复 | CI 绿；能讲清改动影响面 |

---

# 第五部分：自检

1. `main/`、`core/`、`features/`、`app/`、`proxy/`、`transport/`、`common/` 各自的一句话职责？
2. 为什么"目录层级"不能直接当依赖关系用？举两个反例。
3. 想加一个配置字段，从 `.proto` 到业务代码要经过哪几步？
4. CI 的三道门禁分别查什么？哪一步最容易忘？
5. 为什么 `core/config.proto` 里删字段要用 `reserved`？
6. 一个改动涉及协议行为时，CONTRIBUTING 额外要求什么？
7. 想找 `routing.Dispatcher` 的实现，你会用什么命令？
8. 为什么说"先跑单包测试，再跑 ./..."？

<details>
<summary>参考答案</summary>

1. main=装配与命令行；core=容器/生命周期；features=接口；app=功能实现；proxy=协议；transport=连接；common=基础设施。
2. 因为存在刻意的反向依赖：`common/buf` import 了 `features/stats` 和 `transport/internet/stat`；`proxy` import 了 `app/dispatcher`。
3. 改 `.proto` → `go run ./infra/vprotogen/main.go -pwd ./` → `infra/conf/xxx.go` 加 json tag 与 `Build()` 赋值 → 业务代码读取 → 跑 vformat/protogen check + 测试。
4. 格式（vformat）、protobuf 同步（vprotogen）、三平台测试。最容易忘的是**改了 proto 没重新生成**，以及**格式没跑**。
5. 防止旧配置的字段号被新字段复用，导致"旧配置被解析成新含义"的静默错误。
6. 必须验证"新→旧"和"旧→新"双向互通（CONTRIBUTING 明确写死）。
7. `grep -rn "func .*DispatchLink" --include=*.go`，或 `go doc` 看接口再找实现。
8. `./...` 会跑集成场景、起真实端口，还可能依赖 `resources/geoip.dat` 等资源，慢且容易受环境干扰；单包测试快，适合迭代。

</details>
