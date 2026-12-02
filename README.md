# uniapp-skeleton

一个开箱即用的 **uni-app + Vue3 + TypeScript + Vite** 基础开发模板，内置常用的状态管理、请求封装、UI 组件库、CSS 原子化与工程化配置，帮助快速搭建多端项目。

## 特性 / 内置

- **uni-app + Vue3 + TypeScript + Vite** 多端开发
- [pinia](https://pinia.vuejs.org/) 状态管理
- [pinia-auto-refs](https://github.com/Allen-1998/pinia-auto-refs)（`useStore` 自动解构 ref，无需 `storeToRefs`）
- [pinia-plugin-persist-uni](https://allen-1998.github.io/pinia-plugin-persist-uni/)（store 持久化）
- [vue-native-websocket-vue3](https://github.com/likaia/vue-native-websocket-vue3)（WebSocket 客户端）
- [uview-plus](https://github.com/ijry/uview-plus)（UI 组件库）
- [z-paging](https://github.com/SmileZXLee/uni-z-paging)（分页加载 / 下拉刷新）
- [unplugin-auto-import](https://github.com/antfu/unplugin-auto-import)（`ref`、`computed`、`uni` 等 API 自动引入）
- [unplugin-vue-components](https://github.com/antfu/unplugin-vue-components)（组件自动引入）
- [unocss](https://github.com/unocss/unocss)（原子化 CSS，内置 rem -> rpx 预设）
- [weixin-js-sdk](https://www.npmjs.com/package/weixin-js-sdk)（公众号 H5 开发）
- `eslint` + `prettier`（基于 `antfu` 配置）

## 环境要求

- Node.js >= 18
- 包管理器推荐 [pnpm](https://pnpm.io/)（仓库自带 `pnpm-lock.yaml`）

## 快速开始

```bash
# 安装依赖
pnpm install

# 复制环境变量文件并按需修改
cp .env.example .env

# 启动（默认 H5）
pnpm dev:h5

# 微信小程序
pnpm dev:mp-weixin

# App
pnpm dev:app
```

更多平台可参考 `package.json` 中的 `dev:*` / `build:*` 脚本。

### 构建

```bash
pnpm build:h5         # H5
pnpm build:mp-weixin  # 微信小程序
pnpm build:app        # App
pnpm type-check       # 类型检查
```

## 环境变量

在项目根目录 `.env.example` 基础上创建 `.env`（或 `.env.[mode]`）：

| 变量 | 说明 |
| --- | --- |
| `VITE_APP_TITLE` | 应用标题 |
| `VITE_APP_BASE_API` | 接口基础地址 |
| `VITE_APP_WS_URL` | WebSocket 地址 |
| `VITE_APP_VERSION` | 应用版本号（随请求头下发） |
| `VITE_DROP_CONSOLE` | 构建时是否移除 `console` |
| `VITE_THROTTLE_TIME` | 节流时间（秒） |

## 目录结构

```bash
├── src
│   ├── @types             # TS 类型声明
│   ├── api                # 接口请求中心（按模块划分）
│   ├── components         # 项目公共组件
│   ├── helper             # pinia-auto-refs 自动生成（useStore 增强）
│   ├── hooks              # 组合式函数（useClipboard、useUpload 等）
│   ├── layout             # 全局布局（AppProvider.vue，内置全局 loading）
│   ├── pages              # 页面目录
│   ├── static             # 静态资源、css
│   ├── store              # 状态管理（pinia）
│   ├── utils
│   │   ├── auth           # token 存取
│   │   ├── common         # 通用方法（小程序更新检测、queryString 等）
│   │   ├── request        # 请求封装（luch-request 拦截器）
│   │   └── router         # 路由跳转封装
│   ├── App.vue            # 应用入口
│   ├── auto-imports.d.ts  # 自动导入 API（unplugin-auto-import 自动生成）
│   ├── components.d.ts    # 自动导入组件（unplugin-vue-components 自动生成）
│   ├── env.d.ts           # 全局类型声明
│   ├── main.ts            # 主入口
│   ├── manifest.json      # 应用配置文件
│   ├── pages.json         # 全局页面 / 路由配置
│   ├── shime-uni.d.ts     # uni 类型补充
│   ├── uni.scss           # uni-app 内置常用样式变量
│   ├── wechat.ts          # 微信 JS-SDK 封装
│   └── webscoket.ts       # 基于 pinia 的 WebSocket 客户端
├── app-provider.ts                 # AppProvider 布局注入 Vite 插件
├── preset-rem-to-rpx.ts            # unocss rem -> rpx 预设
├── unocss.config.ts                # unocss 配置
├── vite-plugin-insert-loading.ts   # 全局 loading 注入插件
├── vite.config.ts                  # Vite 配置
├── eslint.config.js                # ESLint 配置
└── tsconfig.json                   # TS 配置
```

## 核心说明

### 状态管理

`pinia-auto-refs` 会自动生成 `src/helper/pinia-auto-refs.ts`，通过 `useStore` 直接拿到带 ref 的 store，无需 `storeToRefs`：

```ts
const { logged, token, login } = useStore('user')
```

`user`、`app` 等 store 已接入 `pinia-plugin-persist-uni` 持久化。

### 请求封装

`src/utils/request` 基于 `uview-plus` 内置的 `luch-request` 二次封装：

- 自动携带 `Authorization` 头与设备信息
- 统一的响应错误提示与状态码处理
- `401` 自动跳转授权
- 本地缓存实现简单幂等（防重复请求）
- 支持通过 `custom.loading` 控制 loading

```ts
import { get, post } from '@/utils/request'

const res = await get('/user/info')
```

### 路由封装

`src/utils/router` 基于 `pages.json` 生成页面映射，封装 `forward` / `back`：

```ts
import { forward, back } from '@/utils/router'

forward('/pages/login/login', { replace: true })
```

### 全局 Loading 页

通过 `vite-plugin-insert-loading.ts` 以 Vite 插件方式，将 `src/layout/AppProvider.vue` 注入到每个页面模板中（`app-provider.ts` 为可选的整体布局注入方案）。显示/隐藏由 `uni.$emit` 控制。

### Hooks

- `useClipboard`：剪贴板读写
- `useUpload`：图片上传与预览列表管理

### uView Easycom

`pages.json` 中已配置 `uview-plus` 与 `z-paging` 的 easycom 规则，组件可直接以 `<u-xxx>` / `<z-paging>` 使用，无需手动引入。

## 代码规范

`eslint` 与 `prettier` 采用 `antfu` 配置并合并 `eslint-config-prettier`，可通过编辑器或命令行进行格式校验与修复。

## 参考

- [Vue3 快速上手](https://www.cnblogs.com/tdskee/p/17005035.html)
- [uni-app 官方文档](https://uniapp.dcloud.io/)
- [uview-plus 文档](https://uview-plus.jiangruyi.com/)
