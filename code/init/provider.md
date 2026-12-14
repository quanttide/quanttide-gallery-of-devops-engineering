# Provider 初始化

provider 是应用侧的数据面服务：Go 单个二进制，容器部署到阿里云 FC，只做资源存取与内容下发。全仓 33 个 Go provider 是同一套骨架的三种落地——平铺 handler 包、业务域分片、纯骨架，新建照下面的落位走，老仓只报不改。

## 命名

| 位置 | 命名 | 例子 |
|------|------|------|
| 目录 | 固定 `src/provider` | `src/provider` |
| Go module | `github.com/quanttide/<应用>-provider` | `qtdata-provider` |
| 二进制 | `<应用>-provider` | `qtdata-provider` |
| 镜像 | `<应用>-provider` | `quanttide/qtdata-provider` |
| 环境变量前缀 | `<应用>_` | `QTDATA_ADDR`、`QTCLASS_API_BASE_URL` |
| 对象存储前缀 | 组织统一 `QTCLOUD_OSS_` | `QTCLOUD_OSS_ENDPOINT`、`QTCLOUD_OSS_ACCESS_KEY_ID`、`QTCLOUD_OSS_ACCESS_KEY_SECRET` |
| 数据桶 | `<应用>-provider`（私有） | `qtcloud-data-provider` |
| 状态键 | `<应用>/terraform.tfstate` | — |
| FC 函数名 | `<应用>-<环境>`（`locals.app_name_prefix`） | `qtdata-prod` |
| 发布标签 | `provider/*`（如 `provider/v0.2.1`） | — |

module 名统一为 `github.com/quanttide/<应用>-provider`：20 个仓按此，11 个写成 `<应用>/provider` 或 `<应用>/src/provider`，2 个用裸名（`qtcloud-auth`、`qtcloud-provider`），三种写法都是历史遗留，新仓只用第一种。前缀必须与运行时环境变量前缀一致（`qtdata-provider` 配 `QTDATA_*`），不一致时分不出这个服务该读哪组变量。

产物名与镜像名统一为 `<应用>-provider`。现状不统一：21 个有 Dockerfile 的仓里，产物叫 `<应用>-server` 的 8 个、`provider-server` 6 个、`server` 2 个、领域短名（`course-server`、`human-server`）5 个；镜像多数按 `<应用>-provider`，`qtcloud-finance` 写成 `qtcloud-qtcloud-finance-provider`（前缀叠两次，workflow 已改，ACR 侧新仓待建）。

## 规则

- 落位固定 `src/provider/`，与 `src/studio`、`src/lite` 等并列
- 配置只走 `internal/config`：默认值写在 `Load` 里 → 可选 JSON 文件（`CONFIG_PATH`，3/33 有）→ 环境变量逐项覆盖；环境变量前缀 `<应用>_`
- 每项配置给默认值，只有「不给就起不来」的必需项例外（内容源、镜像地址、OSS 凭证），缺了让进程启动失败，不给空默认
- 持久化只经 `internal/store`：`Store` 接口 + `Config{Driver, Path, Key}` + `New` 按驱动分发；`file` 是默认驱动
- **对象存储驱动是初始化必做项，不是上线前补**：FC 容器只有 `/tmp` 可写，实例回收即清空，只带 `file` 驱动的服务在线上等于没有持久化。`file` 与对象存储两个驱动在同一轮里写完，桶在建仓时一起建
- `Config.Path` 的语义随驱动变：`file` 是本地路径，对象存储是桶名；桶名走 `<应用>-provider`、私有，对象键单独一个字段（`Key`）
- 对象存储凭证缺了让进程启动失败，不给空默认，也不静默降级到 `file`——线上降级成本地临时盘是最坏的失败方式
- 读接口一律返回 `error`：对象存储会失联，「读不到」不能伪装成「0 条」
- 路由用 `net/http` ServeMux 的「方法 + 路径」模式（Go 1.22+）；**禁止 `/api/v1` 一类前缀**，不带版本段也不带应用段，路径直接以资源开头（`/accounts`、`/records`），保持 API 最简；领域资源 CRUD 五个动作共用一套泛型处理函数。qtdata 老路由已同步去掉前缀（2026-12-10）
- 健康检查端点固定 `GET /healthz`，免鉴权，只回状态不回内部细节（34 个 provider 里 30 个有，4 个还没留：qtcloud-auth、qtcloud-crowd、qtcloud-data、qtcloud-delib）。历史上 `/health` 与 `/healthz` 两种写法并存，2026-12-14 全树统一为 `/healthz`：路由、探活配置（FC `http_get_url`、k8s probe）、冒烟脚本、测试、文档示例一起改，不留别名
- 日志用 `slog`，格式可选 text / json，容器里用 json（8/33 已换，其余还是 `log`）
- `main` 的装配顺序固定：`config.Load` → 日志 → `store.New` → `buildRouter` → `http.Server` → 信号监听优雅关闭（8/33 有，10 秒超时）
- `Dockerfile` 多阶段：`golang:1.26-alpine` 构建（`GOPROXY=https://goproxy.cn,direct`、`CGO_ENABLED=0`、`-trimpath -ldflags="-s -w"`），`alpine:3.20` 运行，非 root 用户，`EXPOSE` 与默认监听端口一致（主流 8080）
- 依赖非标准库时，构建阶段必须 `GOPRIVATE=github.com/quanttide/*` 并在构建镜像里装 `git`；纯标准库的 provider（13/33）连 `go.sum` 都不需要
- 版本号放 `internal/version/version.go` 的 `var Version`，发版时改（5/33 有）；CHANGELOG 一节对一个 `provider/v*` 标签
- 要下发内容的仓（33 个里只有 5 个有 `/content` 路由）两条路选一条：`go:embed` 进二进制（改内容 = 发一版，4 个），或运行时读对象存储（改内容 = 传对象，一分钟内生效）；载荷带 `version` 字段让客户端判断能否渲染

## 目录落位

平铺 handler 包（18/33，`internal/api` 7 个、`internal/handler` 11 个）：

```text
src/provider/
├── cmd/server/main.go          装配与优雅关闭
├── internal/
│   ├── config/config.go        默认值 + 可选 JSON + 环境变量覆盖
│   ├── store/                  Store 接口、Config{Driver,Path,Key}、New 分发、file / oss 驱动
│   ├── api/ 或 handler/        路由注册与处理函数
│   ├── content/                内容数据与读取面（可选）
│   ├── middleware/             CORS（4/33）
│   └── version/version.go      var Version（5/33）
├── Dockerfile
├── go.mod
├── README.md                   资源与路由表 + 结构 + 启动 + 验证
├── CHANGELOG.md
└── docs/                       user-guide / api-references / dev-guide（15/33）
```

业务域分片（6/33：`internal/<域>/{model,handler,service,repository}`，qtcloud-delib / qtcloud-crowd 一类）：一个领域一个目录，路由与存储按域收在域内，适合资源种类多的服务。

纯骨架（9/33，qtcloud-business / qtcloud 一类）：只有 `cmd/server/main.go` + `internal/config`，先立服务边界，接口按需立项后挂载。

## 特殊文件

三个文件各管一段，新仓必写。33 个 Go provider 的现状：README 33/33、AGENTS 22/33、CONTRIBUTING 14/33。

| 文件 | 落位 | 现状分布 |
|------|------|----------|
| `README.md` | 仓根一份 + `src/provider/` 一份 | 仓根 33、provider 目录 25 |
| `CONTRIBUTING.md` | 仓根 | 仓根 13、provider 目录 3，19 个没有 |
| `AGENTS.md` | 仓根 | 仓根 21、provider 目录 2，11 个没有 |

### README

两份分工：仓根讲全仓（四端加 docs、manifests 的导航与测试发布命令），`src/provider/` 这份只讲 provider，四段起手——资源与路由表、目录结构、启动命令、验证命令。

### CONTRIBUTING

数据纪律三条必须写成显式条目，提交前对照：

1. **必须用 OSS**：生产持久化只走对象存储驱动，`file` 只给本地与 CI；内容进桶，改内容 = 传对象，不发镜像版本
2. **禁止 `tmp/`**：store 路径、seed 落盘、日志一律不进 `tmp/`——FC 上临时盘不是持久化，实例回收即清空
3. **禁止依赖 profile 等仓作为事实源**：事实只活在本仓与本仓的 OSS 桶；不写「事实源在 profile 仓」「改内容去别的仓改」这类约定

现状两种写法并存：qtclass 把内容事实源写成 OSS 桶 `qtclass-provider`（照这个写）；qtcloud-course 写「改课件事实源（profile 仓）」、qtcloud-market 写「单一事实源在 profile 仓」（新仓不照抄）。保密规范、运行命令、代码规范、发布流程照仓的需要补。

### AGENTS

给编码 agent 的四段：仓库是什么（provider 与其余端各一句）、关键文件表（README、CONTRIBUTING、CHANGELOG、docs，CONTRIBUTING 列为提交前必读——数据纪律的正本在那）、工作纪律（`go build` / `go vet` / `go test`、发布打 `provider/v*` 标签、密钥只经环境变量）、提交纪律（Conventional Commits 中文描述，CHANGELOG 随发版同步）。

## 工作流

### 1. 建 module 与目录

```bash
mkdir -p src/provider/{cmd/server,internal/{config,store,middleware}}
cd src/provider && go mod init github.com/quanttide/<app>-provider
```

### 2. 写 config

```go
func Load() *Config {
	return &Config{
		Addr:          getEnv("<APP>_ADDR", ":8080"),
		APIBaseURL:    getEnv("<APP>_API_BASE_URL", "<API 网关基址>"),
		StoreDriver:   getEnv("<APP>_STORE_DRIVER", "file"),  // file / oss
		StorePath:     getEnv("<APP>_STORE_PATH", "enrollments.json"), // file: 路径；oss: 桶名
		StoreKey:      getEnv("<APP>_STORE_KEY", "enrollments.json"),  // oss: 对象键
		OSSEndpoint:   getEnv("QTCLOUD_OSS_ENDPOINT", "oss-cn-hangzhou.aliyuncs.com"),
		OSSAccessKeyID:     getEnv("QTCLOUD_OSS_ACCESS_KEY_ID", ""),
		OSSAccessKeySecret: getEnv("QTCLOUD_OSS_ACCESS_KEY_SECRET", ""),
		ContentBucket: getEnv("<APP>_CONTENT_BUCKET", ""),
	}
}
```

需要 JSON 文件入口时，在默认值之后、环境变量之前插一段 `os.ReadFile(path)` + `json.Unmarshal`，三段式顺序不变。

### 3. 写 store 接口与两个驱动

先定读写契约（方法数按领域，别提前抽象），再写 `Config{Driver, Path, Key}` 与 `New` 的 `switch`。`file` 驱动给本地与 CI 用，对象存储驱动给生产用，**两个一起写完**——只落 `file` 的服务上线后实例一回收数据就没了。

```go
func New(cfg Config) (*Store, error) {
	switch cfg.Driver {
	case "", "file":
		s.backend = &fileBackend{path: cfg.Path}
	case "oss":
		s.backend = mustOSS(cfg.Path, cfg.Key)   // 桶名 + 对象键
	default:
		return nil, fmt.Errorf("未知的 store 驱动：%s", cfg.Driver)
	}
	return s, s.load()   // 读失败一律报错，不吞成空
}
```

对象存储驱动只做两件事：把整份数据读成一个对象、写时整对象覆盖；对象不存在当空存储起步，其余错误（鉴权、网络、桶不存在）直接返回，让进程起不来。用本地假服务（HEAD / GET / PUT 三个接口）覆盖「写后读得回」与「读失败要报错」两条即可，不必连真桶。

### 3.1 建桶与注入凭证

桶按 `<应用>-provider` 命名、私有，跟 FC 一起由 terraform 管：`alicloud_oss_bucket` 资源 + `-target` 里带上它。凭证沿用组织统一前缀 `QTCLOUD_OSS_*`，由 CI 用 `TF_VAR_oss_access_key_id/secret` 注入函数环境变量（会明文落 tfstate，注释里写明，后续再换角色注入）。

### 4. 挂路由

```go
mux.HandleFunc("GET /healthz", func(w http.ResponseWriter, _ *http.Request) {
	w.WriteHeader(http.StatusOK)
})

mux.HandleFunc("GET /<collection>", h.list)
mux.HandleFunc("POST /<collection>", h.create)
mux.HandleFunc("GET /<collection>/{id}", h.get)
mux.HandleFunc("PUT /<collection>/{id}", h.update)
mux.HandleFunc("DELETE /<collection>/{id}", h.delete)
```

错误响应统一 `{"error":{"code","message"}}`，成功统一 `WriteJSON`——客户端按一种形状解析。

### 5. 装配 main

```go
cfg := config.Load()
st, err := store.New(store.Config{Driver: cfg.StoreDriver, Path: cfg.StorePath})
if err != nil {
	log.Fatalf("store: %v", err)   // 存储起不来就别起，别带病跑
}
mux := buildRouter(st)

srv := &http.Server{Addr: cfg.Addr, Handler: middleware.WithCORS(mux)}
go srv.ListenAndServe()

quit := make(chan os.Signal, 1)
signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
<-quit
ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
defer cancel()
srv.Shutdown(ctx)
```

### 6. 写 Dockerfile

```dockerfile
FROM golang:1.26-alpine AS build
RUN apk add --no-cache git
WORKDIR /src
ARG GOPROXY=https://goproxy.cn,direct
ENV GOPROXY=${GOPROXY}
ENV GOPRIVATE=github.com/quanttide/*
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o /out/<app>-provider ./cmd/server

FROM alpine:3.20
RUN addgroup -S app && adduser -S -G app app
COPY --from=build /out/<app>-provider /usr/local/bin/<app>-provider
USER app
EXPOSE 8080
CMD ["/usr/local/bin/<app>-provider"]
```

没有自有 module 依赖时可省 `apk add git` 与 `GOPRIVATE`，只留标准库时连 `go.sum` 都不需要。

### 7. 补特殊文件、CHANGELOG 与 docs

CONTRIBUTING、AGENTS、README 按上节「特殊文件」补齐。docs 三处：user-guide（怎么起、怎么配）、api-references（一资源一篇：路由、字段、状态码）、dev-guide（目录落位、加一个资源、服务边界）。

### 8. 验证

```bash
go build ./... && go vet ./... && go test ./...
```

### 9. 发布

打 `provider/v*` 标签触发流水线：质量门禁（`go vet` + `go test`）→ 构建推送镜像 → 应用级资源 `terraform apply`。镜像仓、FC 函数、状态桶这些前置资源先手工备齐，流水线只推不建；数据桶由 terraform 建，不手工建。

镜像 tag 用 `<版本>-<短 commit>` 这个不可变形式，环境里的 FC 镜像串跟着 commit 走：FC 对同一个 tag 串不重拉镜像，同版本重发时纯版本 tag 会让函数停在老镜像上，`/version` 与 tag 名对不上。

## 现状不一致处

| 项 | 主流 | 例外 |
|----|------|------|
| module 名 | `github.com/quanttide/<应用>-provider`（20，新仓统一用这个） | 历史遗留：`<应用>/provider` 或 `<应用>/src/provider`（11）、裸 `<应用>`（2）、独立组织（qtfounder） |
| 目录布局 | 平铺 `internal/api`（7）或 `internal/handler`（11） | 业务域分片 `internal/<域>/`（6）、纯骨架只有 `cmd/server` + `config`（9） |
| 健康检查 | 固定 `GET /healthz`（30） | 4 个还没留 |
| 处理函数包名 | `internal/api` / `internal/handler`（合计 18） | 域分片与骨架仓没有这一层（15） |
| 内容源 | 多数仓没有（28/33 无 `/content` 路由） | 有的仓：`go:embed` 进二进制（4，改内容 = 发版）、运行时读对象存储；存储用 OSS SDK 的是 14 个 |
| 配置装配 | 只有环境变量（30） | `CONFIG_PATH` 三段式（3） |
| 持久化驱动 | 新仓 `file` + 对象存储两个都落 | 老仓多数只落 `file` / 内存，跑在 FC 上等于写 `/tmp`：实例回收即清空（`qtdata` 的线上 FC 现为 `QTDATA_STORE_PATH=/tmp/...`） |
| 优雅关闭 / slog | 有（各 8） | 直接 `ListenAndServe`、`log` 打日志（24） |
| `internal/version` | 有（5） | 版本只活在 CHANGELOG 与标签里 |
| 纯标准库 | 13/33 无 `require` | 20/33 引第三方（OSS SDK、gorm、自有 toolkit） |
| 二进制名 | `<应用>-provider`（新仓统一口径，与 module、镜像同名） | 现状无主流：`<应用>-server`（8）、`provider-server`（6）、领域短名（5）、`server`（2） |
| 构建基础镜像 | `golang:1.26-alpine` + `alpine:3.20`（19/21） | `golang:1.22-alpine` + `alpine:3.19`；Rust+Go 混合（qtrecurit）；Python（uv） |
| 监听端口 | 8080（19/21） | 9000（1）、其余仓没写 EXPOSE |

## 常见错误

| 现象 | 原因 | 处理 |
|------|------|------|
| 容器启动即退出，日志报存储初始化失败 | FC 容器只有 `/tmp` 可写，store 路径指到了只读目录 | 生产走对象存储驱动（路径即桶名，不碰容器文件系统）；`file` 只给本地与 CI |
| 内容读不到，前端白屏 | 内容源没配却给了空默认 | 内容源缺配置直接启动失败，不给空默认 |
| `go build` 卡在下载自有 module | 新版本 tag 未被代理与校验库收录，代理不会回退 `direct` | `GOPRIVATE=github.com/quanttide/*`，构建镜像装 `git` |
| 镜像能跑但 FC 访问不通 | `EXPOSE`、默认 `addr`、FC 容器端口三处不一致 | 三处对齐同一端口 |
| 改了内容没生效 | 内容经 `go:embed` 编进二进制 | 重新构建发版；要热更改走对象存储源 |
| 改了内容要去另一个仓改才生效 | CONTRIBUTING 把 profile 仓写成了事实源 | 事实源收回本仓与 OSS 桶，改内容 = 传对象，不发版 |
| 换驱动后读写路径不对 | `Config.Path` 语义随驱动变 | `file` 传路径，对象存储传桶名 |
| 换个 provider 分不清该读哪组变量 | module 名、镜像名、环境变量前缀各写一套 | 三者统一用 `<应用>` 这个短名 |
| 实例回收后历史记录全没了 | store 只落了 `file` 驱动，数据写在容器 `/tmp` | 初始化就写对象存储驱动，生产 `STORE_DRIVER=oss`，桶 `<应用>-provider` |
| 同版本重发后 `/version` 还是老版本 | FC 对同一个镜像 tag 串不重拉 | 镜像另推 `<版本>-<短 commit>` 不可变 tag，函数镜像串随之变 |
| 对象存储凭证写错服务却照常起来 | 凭证缺省时静默降级到 `file` | 缺凭证直接启动失败；读失败报错，不伪装成 0 条 |
| 健康检查端点写 `/health`、又或两种都留 | 与全树口径不一致，探活脚本得写两遍 | 固定 `/healthz`，不留别名 |
