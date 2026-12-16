# CHANGELOG

## [Unreleased]

- code/init/site.md 补「续期回绑」规则；deploy/oss-cdn.md 补第 5 节：证书续期回绑的做法与审计脚本（扫 acme 证书 SAN 与回绑脚本，对 CDN 全部域名逐个核对）
### Changed

- code/init/provider.md：删掉「内容源两条路选一条（`go:embed` 或读对象存储）」这条规则——它对「扫 git 仓库」一类 provider 不适用，两条都不成立；现状表与常见错误里的事实记录保留
- code/init/lite.md、code/init/site.md：构建期变量改名——变量名不带 `VITE_` 前缀（`QTCLOUD_AUTH_BASE_URL` 一类），由 `vite.config.ts` 的 `injectEnv` 经 `define` 映射进 `import.meta.env`，并加构建期缺项检查；工作流示例与「常见错误」表同步改
- code/init/provider.md：路由禁带 `/api/v1` 一类前缀——不带版本段与应用段，路径直接以资源开头（`/accounts`、`/records`），工作流示例同步改；qtdata 老路由已同步去掉前缀（`57982b2`）
- code/init/provider.md：新增「特殊文件」节——README 两份分工四段、CONTRIBUTING（仓根，必写三条数据纪律：OSS 必用、禁 `tmp/`、禁 profile 等仓作事实源）、AGENTS 四段，附 33 仓现状计数与正反例；常见错误「落 `/tmp` 当临时盘」改为生产走对象存储，补「事实源写在别的仓」一行
- code/init/provider.md：对象存储由「上线前补」改为初始化必做——`file` 与对象存储两个驱动同轮写完、桶 `<应用>-provider` 私有随建仓创建、凭证走 `QTCLOUD_OSS_*` 且缺了让进程启动失败、读失败报错不伪装成 0 条；新增 3.1 建桶与注入凭证、发布节补不可变镜像 tag，常见错误补三行（容器 `/tmp` 丢数据、同 tag 不重拉、凭证错静默降级）
- README：目录每条补上该文件实际收录的内容（不再只复述文件名）；来源段改为可核对的迁入记录（46 条迁入后按主题拆成单文件），删去无法核对的「与代码、智能体两份同出 78 条汇总」说法

### Added

- release/contract.md：发布契约——版本号格式与归一化、配置文件/CHANGELOG/tag 三份事实源一致、Plan→Confirm→Execute 三阶段顺序、失败回滚与幂等重跑、预检七项、发布状态五态；新开发布阶段
- deploy/flutter.md：Flutter Web——CDN 托管下 Service Worker 缓存种子数据，种子更新而缓存不失效（自 data/profile 仓迁入）
- deploy/provider.md：provider 部署常见问题——镜像 attestation 被 FC 3.0 拒收（unknown/unknown 平台）、镜像 tag 不可变与 FC 不重拉、没有 deploy-provider.yml 时 tag 不触发、手工发版漏改 `internal/version`；网关路由与函数形态两块按分界收窄，改为指向基础设施案例集（`quanttide-infra` 的 `network/gateway.md`、`compute/fc.md`）
- deploy/oss-cdn.md：OSS + CDN 静态站点发布——入口文件上传顺序（白屏窗口期）与排查顺序
- code/init/provider.md：provider 服务初始化——命名（module、二进制、镜像统一 `<应用>-provider`；env 前缀、状态键、FC 函数名、`provider/*` 标签）、三种目录落位（平铺 handler 包、业务域分片、纯骨架）、配置三段式、store 抽象、Dockerfile 与发布口径；比例按去重后的 33 个 Go provider 核出，主流与例外分列
- code/init/site.md、lite.md、studio.md、cli.md：四种端的初始化规则——包名命名（`<应用>-site` / `<应用>-lite` / `<应用>_studio` / crate `<应用>-cli` 而 bin `<应用>`）、目录落位、门禁与 `site/*`、`lite/*`、`studio/*`、`cli/*` 发布口径，各自附现状不一致处与常见错误

## [0.0.1] - 2026-10-21

### Added

- 案例库初版：按阶段（编码、构建、测试、部署、运维）与平台分类组织工程案例
- 首篇完整案例：MyST 文档站点发布到 GitHub Pages 的标准流程（deploy/myst.md）
- 全部条目以完整文章形式呈现：流程性内容写成工作流，单点经验展开为「现象 → 原因 → 处理」
- 自举案例迁入 context 仓库（engineering/self-bootstrapping.md），gallery 保留案例定位
