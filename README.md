# TodoList API

Express 后端，为待办清单前端提供 REST API。

- 前端仓库：[git-demo](https://github.com/jty0420/git-demo)
- 本仓库：[git-demo-api](https://github.com/jty0420/git-demo-api)

## 接口

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/health` | 健康检查 |
| GET | `/api/todos` | 获取全部待办 |
| POST | `/api/todos` | 创建待办 |
| PATCH | `/api/todos/:id` | 更新待办 |
| DELETE | `/api/todos/:id` | 删除待办 |
| DELETE | `/api/todos/completed` | 清除已完成 |

数据保存在 `data/todos.json`（本地自动生成，不提交 Git）。

## 开发

```bash
npm install
npm run dev
```

默认端口：**4000**

前端需在另一终端启动（见 git-demo 仓库 README）。

## 环境变量

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `PORT` | `4000` | 服务端口 |
