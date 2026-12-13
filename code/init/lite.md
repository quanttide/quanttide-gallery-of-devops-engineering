# Lite 初始化

lite 是面向客户与学员的轻端入口：手机上一屏一屏地做，而不是坐着看报表。与 site 同构（Vite + React + TypeScript），只在少数应用里保留小程序形态。

## 命名

| 位置 | 命名 | 例子 |
|------|------|------|
| 目录 | 固定 `src/lite` | `src/lite` |
| npm 包名 | `<应用>-lite` | `qtclass-lite`、`qtcloud-pay-lite` |
| 部署对象 | 桶 `<应用>-lite` | — |
| 发布标签 | `lite/*`（如 `lite/v0.5.6`） | — |

应用名与 site 同一口径：仓名去平台前缀后的短名；仓名与产品短名不一致时用产品短名。

## 规则

- `package.json` 与 site 同骨架：`private: true`、`type: module`
- SPA 形态脚本五个齐全：`dev` / `build` / `lint` / `test` / `preview`，`build` 为 `tsc -b && vite build`；`dev` / `preview` 主流带 `--host 0.0.0.0`
- 小程序形态（Taro）脚本换成 `build:weapp` / `dev:weapp` / `build:h5` / `dev:h5`，并带 `project.config.json` 与 `babel.config.js`；同一应用两种形态不要混在一个 lite 里
- 外壳三件套：顶部 `AppBar`、底部 `TabBar`、页签即路由，页签数不超过四
- 目录结构：`components/`（外壳与门）、`pages/`（一页一文件）、`models/`（一实体一文件，同名 `.test.ts`）、`utils/`
- 内容与账号都从服务端取：内容走 provider 的内容接口，账号走身份云；地址由构建期变量注入，**变量名不带 `VITE_` 前缀**（如 `QTCLOUD_AUTH_BASE_URL`、`QTCLOUD_<应用>_API_BASE_URL`），由 `vite.config.ts` 里的 `injectEnv` 经 `define` 映射进 `import.meta.env`
- 需要登录的页面用一层门（`ContentGate` 一类组件）包住，未登录不出半屏内容
- 发布：推 `lite/*` 标签 → `npm ci` → `npm run build` → 上传桶 `<应用>-lite` → 刷新 CDN（`lite.<域名>`）

## 目录落位

```text
src/lite/
├── index.html
├── package.json          name: <应用>-lite
├── vite.config.ts
├── tsconfig{,.app,.node}.json
├── eslint.config.js
├── public/
├── src/
│   ├── main.tsx
│   ├── App.tsx           页签与路由装配
│   ├── components/       AppBar / TabBar / ContentGate / LoginDialog
│   ├── pages/            一页一文件（含 *.test.tsx）
│   ├── models/           一实体一文件（含 *.test.ts）
│   └── utils/
├── README.md             这个端服务谁、页签有哪几页、开发命令
└── CHANGELOG.md
```

## 工作流

### 1. 建目录与依赖

```bash
mkdir -p src/lite && cd src/lite
npm create vite@latest . -- --template react-ts
npm i react-router-dom
# 需要登录时
npm i react-quanttide-auth quanttide-auth
```

### 2. 改 package.json

包名换成 `<应用>-lite`，脚本与 site 一致（`build: "tsc -b && vite build"`，`dev`/`preview` 带 `--host 0.0.0.0`）。

### 3. 定页签与外壳

页签即路由，`AppBar` 写应用名，`TabBar` 只有页签；页内不再各自画外壳。

### 4. 数据从两端来

内容取 provider，账号取身份云。构建期变量在 workflow 注入：

```yaml
- name: Build
  working-directory: src/lite
  run: npm run build
  env:
    QTCLOUD_AUTH_BASE_URL: ${{ vars.QTCLOUD_AUTH_BASE_URL }}
```

变量名不带 `VITE_` 前缀（仓库约定）。`vite.config.ts` 里配 `injectEnv` 把它映射进 `import.meta.env`，
再配一道构建期检查：缺项直接失败，别让空地址或 localhost 兜底跟着产物上生产。

### 5. 接发布流水线

`deploy-lite.yml`：`lite/*` 标签触发 → 构建 → 上传 `<应用>-lite` → 刷新 CDN `lite.<域名>`。

### 6. 验证

```bash
npm run lint && npm test && npm run build
```

## 现状不一致处

| 项 | 主流 | 例外 |
|----|------|------|
| 形态 | Vite SPA（Web，不发小程序） | Taro 小程序：`qtcloud`、`qtcloud-connect`、`qtcloud-meta`、`qtfounder` 等 |
| 脚本 | `dev` / `build` / `lint` / `test` / `preview` | Taro 形态为 `build:weapp` / `dev:weapp` / `build:h5` / `dev:h5` |
| 版本 | 半成熟阶段用 `-alpha` / `-beta` 后缀 | 已上线用纯语义版本 |

## 常见错误

| 现象 | 原因 | 处理 |
|------|------|------|
| 手机上打开空白 | 构建产物按绝对路径引用资源而站点部署在子目录 | `vite.config` 的 `base` 与 CDN 路径对齐 |
| 未登录露出半屏内容 | 页面各自拉数据，没统一门 | 用 `ContentGate` 一类组件在路由层拦，未登录只给登录卡 |
| 接口地址变了要重新打包 | 地址是构建期变量 | 属预期：换地址即换一版，不要改成运行期猜域名 |
| 小程序与 Web 混在一个 lite | 两套构建脚本塞进同一个 package.json | 二选一：要小程序就 Taro，否则 Vite |
| 页签越加越多 | 页签当导航树用 | 页签不超四个，深层内容放页内路由 |
