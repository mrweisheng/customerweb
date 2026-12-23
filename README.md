# customerweb

客资管理系统的 Web 工作台，提供客户工作台、统计、智能导入和个人中心。

基于 Vue 3（`<script setup>`）+ Vite + vue-router，图表使用 ECharts，接口通过 axios 调用后端 `customerbackend_node`。
整体架构见上级目录 `ARCHITECTURE.md`。

## 快速开始

```bash
# 1. 配置后端地址（参考 .env.example）
cp .env.example .env
#   VITE_API_BASE=http://localhost:9527

# 2. 安装依赖并启动
npm install
npm run dev
```

| 命令 | 说明 |
|---|---|
| `npm run dev` | 本地开发，地址 `http://localhost:5173` |
| `npm run build` | 打包到 `dist/`；缺少 `VITE_API_BASE` 时构建直接报错 |
| `npm run preview` | 预览打包结果 |

`VITE_API_BASE` 只填协议和域名（或 `host:port`），不含 `/customerapi`，代码里会自动拼接。

## 页面

| 路由 | 页面 | 文件 | 说明 |
|---|---|---|---|
| `/index` | 工作台 | `src/pages/Workbench.vue` | 默认首页 |
| `/statistics` | 统计 | `src/pages/Statistics.vue` | |
| `/ai-import` | 智能导入 | `src/pages/AiImport.vue` | 对话式 AI 录入，仅普通用户可用 |
| `/mine` | 我的 | `src/pages/Mine.vue` | |
| `/login` | 登录 | `src/pages/Login.vue` | |
| `/import` | — | — | 旧录入页，重定向到 `/ai-import` |

未登录访问任何页面都会跳转到登录页。

## 目录结构

```
src/
├── main.js / App.vue       # 入口与根组件
├── router/index.js         # 路由与登录守卫
├── pages/                  # Workbench / Statistics / Mine / Login / AiImport
├── components/             # Sidebar、TabBar、CustomerDetailPanel、BaseChart 等通用组件
│   └── agent/              # 智能导入的对话界面：ChatAgent、Composer、MessageBubble、ConfirmCard
├── composables/            # useTheme（浅色 / 深色）、useScope（管理员数据范围）、useDevice、
│                           # useChatSession（导入会话）、useToast
├── utils/                  # api（axios 封装）、auth、agentStream（SSE）、imageCompress、
│                           # echarts（按需注册）、constants、pendingImportFiles
└── styles/                 # global.css、bloom.css
prototype-v2/               # 视觉设计原型（纯静态页面，不参与打包）
dist/                       # 打包产物
```

项目没有使用 Pinia / Vuex，全局状态写在 `composables/` 的模块级响应式变量里，需要持久化的存在 `localStorage`。
