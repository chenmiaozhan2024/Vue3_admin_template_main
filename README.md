# 硅谷甄选后台管理系统-前端源码
## 线上地址：http://106.53.107.187:10010/
![image.png](https://tc-cdn.processon.com/po/699d4cae07ad417580aade06-699d4ed903b6d634b335701b)

![image.png](https://tc-cdn.processon.com/po/699d4cae07ad417580aade06-699d4f0503b6d634b3357025)

![image.png](https://tc-cdn.processon.com/po/699d4cae07ad417580aade06-699d4f2a15bee62062d4c0f0)
## 个人邮箱:1004757557@qq.com
## B站：关注人数超过100人，就会弄个视频集合讲一下后端的实现思路

![image.png](https://tc-cdn.processon.com/po/699d4cae07ad417580aade06-699d50afbffe264705fc2870)
## 项目架构
### 技术栈

- **框架层：** Vue 3、Vite、TypeScript
- **状态管理：** Pinia
- **UI 与样式：** Element Plus、SCSS、CSS Variables
- **网络请求：** Axios 封装（请求/响应拦截、Token 管理）
- **路由管理：** Vue Router 4 + 路由守卫
- **权限控制：** 动态路由 + 按钮级权限指令
- **工程能力：** ESLint、Prettier、Stylelint、Husky、Commitlint

### 目录分层

```text
.
├── src/                        # 前端业务源码
│   ├── api/                    # 接口层（按业务域拆分）
│   │   ├── acl/                # 权限管理模块
│   │   ├── product/            # 产品管理模块
│   │   └── user/               # 用户管理模块
│   ├── assets/                 # 静态资源（css、图片、图标）
│   ├── components/             # 通用组件
│   ├── directive/              # 自定义指令（权限控制）
│   ├── layout/                 # 布局层（整体布局、logo、菜单、标签栏）
│   ├── router/                 # 路由配置
│   ├── store/                  # Pinia 状态管理
│   ├── styles/                 # 全局样式
│   ├── utils/                  # 工具函数（请求封装、Token 管理）
│   ├── views/                  # 页面路由层
│   ├── App.vue                 # 根组件
│   ├── main.ts                 # 入口文件
│   ├── permission.ts           # 权限控制
│   └── setting.ts              # 项目配置
├── public/                     # 公共静态资源
├── .env.development            # 开发环境配置
├── .env.production             # 生产环境配置
├── vite.config.ts              # Vite 配置
└── package.json                # 项目依赖
```

### 核心架构设计

#### 1) 权限控制体系

- **路由权限：** 基于后端返回的菜单列表动态生成路由
- **按钮权限：** 自定义 `v-has` 指令实现按钮级权限控制
- **权限存储：** Pinia 管理用户权限信息

#### 2) 状态管理

- `store/modules/user.ts`：用户信息、Token、登录态
- `store/modules/tabbar.ts`：标签栏状态
- `store/modules/category.ts`：分类数据

#### 3) 请求层统一封装

- `utils/request.ts` 封装 Axios：
  - 自动携带 Token
  - 统一处理响应格式
  - 401 权限拦截
  - 请求/响应拦截器

#### 4) 产品管理核心链路

- 品牌管理：CRUD 操作 + 图片上传
- 属性管理：销售属性与基本属性
- SPU 管理：商品基本信息 + 图片 + 属性
- SKU 管理：库存单元管理

#### 5) 数据大屏

- 多维度数据展示
- 响应式适配方案
- 可视化图表集成

## 功能清单

### 已实现核心功能

- **权限管理：** 用户管理、角色管理、菜单管理
- **产品管理：** 品牌管理、属性管理、SPU 管理、SKU 管理
- **数据大屏：** 销售数据、用户数据、地域分布
- **系统配置：** 动态路由、标签栏管理、主题配置

### 服务类型说明

| 服务类型 | 功能说明 |
| -------- | -------- |
| ACL 权限管理 | 用户、角色、菜单的权限控制 |
| 产品管理 | 商品全生命周期管理 |
| 数据大屏 | 多维度数据可视化展示 |

## API 对接约定

### 1) 基础路径与代理

- 前端默认请求基路径：`/api`
- 本地开发通过 `vite.config.ts -> server.proxy` 代理到后端服务
- 生产环境通过 Nginx 反向代理

### 2) 鉴权约定

- 登录后将 token 存于本地存储
- 请求拦截器自动注入请求头：
  - `token: <token>`
- 接口返回 401 时，前端会清理登录态并跳转登录页

### 3) 统一响应结构

后端推荐返回：

```json
{
  "code": 200,
  "message": "ok",
  "data": {}
}
```

前端 `request.ts` 处理规则：
- `code === 200`：自动解包为 `data`
- 非 200：统一提示错误信息并抛出异常

## 运行方式

### 1) 环境要求

- Node.js `v18.16.1` 版本

### 2) 安装依赖

1. 安装 pnpm

```bash
npm install pnpm -g
```

2. 安装依赖包

```bash
pnpm install
```

### 3) 本地开发启动

```bash
pnpm dev
```

### 4) 与后端项目配合使用

[后端项目](https://github.com/chenmiaozhan2024/Vue3_admin_backend)

在 `.env.development` 中修改 `VITE_SERVE` 为本地运行后端项目的地址：

```env
VITE_APP_BASE_API = '/api'
VITE_SERVE = 'http://127.0.0.1:10086'       # 本地运行的后端API地址
```

### 5) 登录信息

- **账号：** admin
- **密码：** 111111

### 6) 生产构建与部署

```bash
pnpm build
```

构建产物位于 `dist` 目录，可部署到任意静态文件服务器。

### 7) 常见问题排查

- 页面报 401：检查登录态 token 是否正确、后端鉴权是否可用
- 接口全量失败：优先检查 `server.proxy` 的 `target` 是否可达
- 权限不生效：检查后端返回的菜单权限数据格式是否正确

## 代码规范

### 提交规范

| 类型（type） | 含义 | 示例 |
| ------------ | ---- | ---- |
| **feat**     | 新功能 | `feat(product): add SKU management` |
| **fix**      | 修复 bug | `fix(api): correct token handling` |
| **docs**     | 文档更新 | `docs: update README.md` |
| **style**    | 代码格式 | `style: format code with prettier` |
| **refactor** | 代码重构 | `refactor(router): simplify route config` |
| **perf**     | 性能优化 | `perf(store): optimize state management` |
| **test**     | 测试相关 | `test: add unit tests for user module` |
| **chore**    | 构建/依赖 | `chore: update dependencies` |

### 代码风格

- **TypeScript：** 严格模式，类型定义完整
- **Vue：** 组合式 API，setup 语法糖
- **SCSS：** 模块化管理，变量统一
- **命名规范：** 组件大驼峰，文件小写+连字符

## 项目特点

1. **完整的权限体系：** 动态路由 + 按钮级权限控制
2. **标准化的开发流程：** ESLint + Prettier + Stylelint + Husky
3. **模块化的代码结构：** 按业务域拆分，职责清晰
4. **响应式的数据大屏：** 多种适配方案
5. **完善的产品管理：** 品牌、属性、SPU、SKU 全流程

## 技术亮点

- **TypeScript 类型安全：** 完整的类型定义，提高代码可靠性
- **组合式 API：** 逻辑复用，代码更清晰
- **Vite 构建工具：** 快速的开发体验和优化的生产构建
- **动态路由：** 基于后端权限数据生成路由
- **按钮级权限：** 自定义指令实现细粒度权限控制

## 注意事项

1. 开发前请确保 Node.js 版本为 `v18.16.1`
2. 首次启动前需安装依赖
3. 本地开发需配置正确的后端服务地址
4. 生产环境部署需配置 Nginx 反向代理

## 许可证

MIT

## 更新日志

### v1.0.0
- 初始化项目
- 实现 ACL 权限管理
- 实现产品管理核心功能
- 实现数据大屏展示
- 完善开发规范与构建流程
