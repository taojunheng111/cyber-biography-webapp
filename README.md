# TAO｜赛博生平记

一个轻量的 Web 小应用：输入标题即可生成一页"生平"，通过 token 链接分享给他人查看，无需注册。

---

## 功能

- **创建**：输入标题 → 生成唯一 token → 跳转编辑页
- **编辑**：凭 token 进入编辑页，填写内容
- **查看**：凭 token 只读查看，可分享链接

---

## 技术栈

| 层 | 技术 |
|---|---|
| 前端 | 原生 HTML / CSS / JavaScript（无框架） |
| 后端 | Node.js（`server/` 目录） |
| 部署 | Docker + Railway / Vercel |

---

## 目录结构

```
├── index.html      # 创建页
├── edit.html       # 编辑页（凭 token）
├── view.html       # 查看页（凭 token）
├── server/         # Node 后端
├── Dockerfile
├── railway.json
├── vercel.json
└── README.md
```

---

## 本地运行

```bash
# 1. 启动后端
cd server
npm install
npm start          # 默认监听 3000 端口

# 2. 浏览器打开 index.html
```

---

## 已知问题

- **API 地址硬编码**：`index.html` 中接口写死为 `http://127.0.0.1:3000/api/create`。部署到线上后，访客浏览器会请求自己电脑的 127.0.0.1，导致创建失败。
  - **修复方向**：改为相对路径 `/api/create`，由后端同源提供静态页；或用环境变量注入 API 域名。
- 编辑与查看页缺少 token 失效与错误提示处理。

---

## 后续计划

- [ ] 修复硬编码 API 地址
- [ ] 增加 token 过期与访问权限控制
- [ ] 支持富文本编辑

---

> 学习 Web 开发阶段独立完成并尝试部署的小项目，用于熟悉「前后端通信 → 容器化 → 云平台部署」的完整流程。
