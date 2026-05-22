# 📝 基于 MERN 栈的博文管理系统 (Blogger Website)

这是一个全栈博客应用程序，使用 MERN 栈（MongoDB, Express.js, React, Node.js）构建。该平台允许用户创建、阅读、更新和删除 (CRUD) 博客文章，并具备用户身份验证和图片上传功能。

## 📚 目录

1. [功能特性](#-功能特性)
2. [技术栈](#-技术栈)
3. [项目架构](#-项目架构)
4. [快速开始](#-快速开始)
5. [项目结构](#-项目结构)
6. [API 端点](#-api-端点)
7. [环境变量配置](#-环境变量配置)

## ✨ 功能特性

- **用户身份验证**：支持用户注册、登录及基于 JWT 的身份验证。
- **博客 CRUD**：用户可以创建、查看、编辑和删除自己的博客文章。
- **图片上传**：集成 Multer 实现博客封面图上传。
- **评论系统**：用户可以对博客文章发表评论。
- **响应式设计**：适配桌面端和移动端。
- **主题切换**：支持深色/浅色模式切换。
- **富文本编辑**：集成 React Quill 提供更好的文章创作体验。

## 🛠️ 技术栈

- **前端 (Frontend)**:
  - React.js (v18+)
  - React Router DOM (路由管理)
  - Context API (状态管理：认证、主题)
  - Axios (API 通讯)
  - React Quill (富文本编辑器)
- **后端 (Backend)**:
  - Node.js & Express.js
  - MongoDB & Mongoose (数据库建模)
  - JSON Web Token (身份验证)
  - Multer (文件上传)
  - Bcrypt.js (密码加密)

## 🏗️ 项目架构

项目采用**前后端分离**的架构：

- **Backend**: 提供 RESTful API，处理业务逻辑、数据库交互及身份验证。
- **Frontend**: 现代化的 React 单页应用 (SPA)，负责 UI 渲染及与后端 API 的交互。

## 🚀 快速开始

### 1. 克隆并进入项目
```bash
git clone <repository-url>
cd blogger_website_using_MERN-web
```

### 2. 后端配置
```bash
cd backend
npm install
```
在 `backend` 目录下创建 `.env` 文件，并添加以下内容（参考下方的环境变量配置）。

启动后端服务：
```bash
# 开发模式
npm run dev
# 生产模式
npm start
```

### 3. 前端配置
```bash
cd ../frontend
npm install
```
启动前端开发服务器：
```bash
npm start
```

访问 `http://localhost:3000` 即可查看应用。

## 📂 项目结构

```text
blogger_website_using_MERN-web/
├── backend/                # 后端代码 (Express)
│   ├── config/             # 数据库配置
│   ├── controllers/        # 业务逻辑控制器
│   ├── middleware/         # 中间件 (Auth, Upload)
│   ├── models/             # Mongoose 模型
│   ├── routes/             # API 路由
│   └── server.js           # 入口文件
├── frontend/               # 前端代码 (React)
│   ├── public/             # 静态资源
│   └── src/
│       ├── components/     # 可复用组件
│       ├── context/        # 状态管理
│       ├── pages/          # 页面组件
│       └── services/       # API 服务
└── uploads/                # 存储上传的图片 (后端生成)
```

## 📡 API 端点

### 认证路由 (`/api/auth`)
- `POST /register` - 注册新用户
- `POST /login` - 用户登录

### 博客路由 (`/api/blogs`)
- `GET /` - 获取所有博客
- `POST /` - 创建新博客 (需认证)
- `GET /:id` - 获取单篇博客详情
- `PUT /:id` - 更新博客 (需认证，仅限作者)
- `DELETE /:id` - 删除博客 (需认证，仅限作者)
- `GET /user` - 获取当前登录用户的所有博客 (需认证)

### 评论路由 (`/api/comments`)
- `GET /:blogId` - 获取某篇博客的所有评论
- `POST /` - 发表评论 (需认证)
- `DELETE /:id` - 删除评论 (需认证，仅限作者)

### 用户路由 (`/api/users`)
- `GET /:id` - 获取用户公开资料
- `PUT /profile` - 更新当前用户资料 (需认证)

## 🔐 环境变量配置

在 `backend/.env` 中需要配置以下变量：

| 变量名 | 描述 | 示例 |
| :--- | :--- | :--- |
| `MONGODB_URI` | MongoDB 连接字符串 | `mongodb://localhost:27017/blog-app` |
| `JWT_SECRET` | JWT 签名密钥 | `your_super_secret_key` |
| `JWT_EXPIRE` | JWT 过期时间 | `30d` |
| `PORT` | 后端服务端口 | `5000` |

---

希望这个项目对你有所帮助！如果有任何问题，欢迎提交 Issue。
