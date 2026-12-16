# Site 初始化

site 是应用的门面站：对外介绍产品、招生或服务，构建成一个静态站上传对象存储。各个应用里的 site 是同一套 Vite + React + TypeScript 骨架，新建一个照此落位。

## 命名

| 位置 | 命名 | 例子 |
|------|------|------|
| 目录 | 固定 `src/site` | `src/site` |
| npm 包名 | `<应用>-site` | `qtclass-site`、`qtcloud-course-site` |
| 部署对象 | 桶 `<应用>-site` | — |
| 域名 | 主站裸域，lite/studio 站带 scope 前缀，见下节 | `devops.cloud.quanttide.com` |
| 发布标签 | `site/*`（如 `site/v0.2.0`） | — |

应用名取仓名去掉平台前缀后的短名（`qtcloud-course` 的 site 叫 `qtcloud-course-site`，不省略成 `course-site`）。仓名与产品短名不一致时用产品短名（`qtcloud-strategy` 仓里的应用叫 `qtstrategy`，包名就是 `qtstrategy-site`）。

## 域名

三层结构：`[<scope>.]<领域>.cloud.quanttide.com`，一个应用占一个领域段。

| 站 | 域名 | 规则 |
|----|------|------|
| 主站（site） | `devops.cloud.quanttide.com`、`product.cloud.quanttide.com`、`code.cloud.quanttide.com` | **裸域，不带 scope 前缀** |
| lite 站 | `lite.devops.cloud.quanttide.com`、`lite.product.cloud.quanttide.com` | `lite.<领域>.cloud.quanttide.com` |
| 其他 scope 站 | `studio.product.cloud.quanttide.com` | `<scope>.<领域>.cloud.quanttide.com` |

- 主站直接用 `<领域>.cloud.quanttide.com`；**不要**写成 `site.<领域>.cloud…`——`site` 是目录与标签的 scope 名，不是域名段
- 前缀只给非主站的 scope（lite、studio 等），同应用的各站共享一个领域段
- 证书：`<领域>.cloud` 是一层子域，`*.cloud.quanttide.com` 泛域名直接覆盖，免签；`lite.<领域>.cloud` 是四层子域，泛域名盖不住，须 acme.sh 单域名签发并装续期重绑钩子
- 续期回绑：**一张证书一个脚本，脚本里的域名清单 = CDN 上实际吃这张证书的全部域名**。少列一个，续期成功也不会绑上去，到期那天那个域名就断；泛域名证书盖不住裸域，裸域要用含裸域的证书单独一张
- DNS：`quanttide.com` 下 CNAME，RR 写全相对名（`devops.cloud`、`lite.devops.cloud`），写短了等于给另一个域名加记录，用 `dig @<权威NS>` 直查确认
- CDN：https_force 开；桶私有 + 私有回源与 SPA 回退由 `quanttide-platform//static-site` 模块配齐
- 改域名要两处同改：terraform `main.tf` 的 `domain` 与 `deploy-site.yml` 的 `env.CDN_DOMAIN`，先 `terraform apply -target=module.site` 迁移再推标签

## 规则

- `package.json`：`private: true`、`type: module`，版本号与 CHANGELOG 对齐
- 脚本名四个必备：`dev` / `build` / `lint` / `preview`，有测试的再加 `test`（vitest）
- `build` 一律先类型检查再打包：`tsc -b && vite build`（全仓一致，个别仓在其后追加 feed / 数据校验）
- `dev` 与 `preview` 主流带 `--host 0.0.0.0`（容器与局域网内可访问），少数仓省略
- 依赖基线：`react` 19、`react-dom` 19、`react-router-dom` 7；内容驱动的站再加 `js-yaml`、`react-markdown`、`remark-gfm`
- 路由集中在 `src/routes.ts`，页面一文件一页放 `src/pages/`
- 正文与代码分离：文章型内容放 `data/<主题>/*.md`，用 `src/utils/frontmatter.ts` 解析头部字段，页面只负责渲染；改文案不改 TSX
- 构建期配置走环境变量注入（如 `QTCLOUD_AUTH_BASE_URL`），**变量名不带 `VITE_` 前缀**（仓库约定），由 workflow 注入、`vite.config.ts` 的 `injectEnv` 映射进产物，不写死地址
- 测试用 vitest，测试文件与页面同目录（`Page.test.tsx`）
- 发布：推 `site/*` 标签 → `npm ci` → `npm run build` → 上传桶 `<应用>-site` → 刷新 CDN

## 目录落位

```text
src/site/
├── index.html
├── package.json          name: <应用>-site，private，type: module
├── vite.config.ts
├── tsconfig{,.app,.node}.json
├── eslint.config.js
├── data/                 文章型内容，一主题一目录
├── public/
├── src/
│   ├── main.tsx          入口，只挂 App
│   ├── App.tsx           路由装配
│   ├── routes.ts         路由表
│   ├── pages/            一页一文件（含 *.test.tsx）
│   ├── components/       布局、Markdown 渲染器等
│   ├── models/           页面用的数据结构
│   └── utils/            frontmatter 解析一类
├── README.md             定位 + 路由清单 + 开发命令
└── CHANGELOG.md
```

## 工作流

### 1. 建目录与依赖

```bash
mkdir -p src/site && cd src/site
npm create vite@latest . -- --template react-ts
npm i react-router-dom
# 内容站另加
npm i js-yaml react-markdown remark-gfm
```

### 2. 改 package.json

```json
{
  "name": "<应用>-site",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "vite --host 0.0.0.0",
    "build": "tsc -b && vite build",
    "lint": "eslint .",
    "test": "vitest run",
    "preview": "vite preview --host 0.0.0.0"
  }
}
```

`test` 有测试时加，没有测试先不放，别摆一个跑不起来的空脚本。

### 3. 定路由与页面

路由表集中一处，页面只做渲染：

```ts
// src/routes.ts
export const routes = [
  { path: '/', element: <Home /> },
  { path: '/classroom', element: <Classroom /> },
  { path: '/classroom/:slug', element: <ClassroomDetail /> },
];
```

### 4. 内容进 data/

一篇文章一个 Markdown 文件，头部字段由 frontmatter 解析，改文案只动 `data/`。

### 5. 写 README 与 CHANGELOG

README 三段：这个站是什么、有哪些路由、怎么起本地服务；CHANGELOG 按标签一节。

### 6. 接发布流水线

`.github/workflows/deploy-site.yml`：`site/*` 标签触发，Node 24，`npm ci` → `npm run build` → ossutil 上传 → 刷 CDN。构建期变量在 `env:` 里注入。

### 7. 验证

```bash
npm run lint && npm test && npm run build
```

## 现状不一致处

| 项 | 主流 | 例外 |
|----|------|------|
| 包名 | `<应用>-site` | `site`（脚手架默认，若干应用遗留）、`qtfounder`、`qtmedia` 直接用产品名 |
| 脚本 | `dev` / `build` / `lint` / `preview` | 约四成另有 `test`；个别仓追加 `gen:data`、feed 生成、数据校验 |
| `--host` | `dev` / `preview` 带 `0.0.0.0` | 约三成省略（只监听本机回环） |
| 文档 | README + CHANGELOG | 大站另有 ROADMAP / CONTRIBUTING / TODO |
| 是否内容驱动 | 有 `data/` + frontmatter | 纯展示站只有 TSX，无 `data/` |

包名只报不改：`site` 这种默认名分不出是哪个应用的站。

## 常见错误

| 现象 | 原因 | 处理 |
|------|------|------|
| 域名写成 `site.<领域>.cloud…` | 把目录与标签的 scope 名当成了域名段 | 主站用裸域 `<领域>.cloud.quanttide.com`，见「域名」节 |
| 部署后白屏 | 入口文件被长缓存覆盖，或资源路径用了相对路径 | 入口页 `no-cache` 后传，`vite.config` 里 `base` 用站点根路径 |
| 本地能跑、CI 构建失败 | 类型错误只在 `tsc -b` 暴露，`vite build` 单独跑不查类型 | `build` 脚本固定 `tsc -b && vite build` |
| 接口地址写死在代码里 | 没走构建期变量 | 全部走构建期变量，workflow 里注入（名字不带 `VITE_` 前缀） |
| 别的机器打不开 dev server | `--host` 缺省只监听本机回环 | `dev`/`preview` 带 `--host 0.0.0.0` |
| 改文案要动代码 | 正文写进了 TSX | 正文移到 `data/`，页面只渲染 |
