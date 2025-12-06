# Vue × FastAPI 用户登录流程

本文说明该模板中 Vue 前端与 FastAPI 后端如何配合完成「注册 → 登录 → 获取用户信息」的完整链路，并列出关键代码位置与接口路径，便于排查或扩展。

## 1. 环境配置

- 后端：在 `StarWeb-Fastapi` 目录运行 `python main.py`，默认监听 `http://127.0.0.1:8005`。
- 前端：在 `frontend/.env.development` 中设置 `VUE_APP_API_BASE_URL=http://127.0.0.1:8005`，`npm run serve` 之后 axios 会自动把所有请求指向该地址。

## 2. Vue 前端流程

### 组件交互

1. 首屏渲染 `frontend/src/App.vue`：
   - 未登录时显示 `AuthPanel`，用户可切换“登录 / 注册”两个 Tab；
   - 登录成功后展示 `HomeView`（欢迎页）并允许刷新资料或退出登录。
2. `AuthPanel` (`frontend/src/components/AuthPanel.vue`) 负责收集表单并向父组件发出 `login` 或 `register` 事件。

### API 调用

所有 HTTP 请求使用 `frontend/src/utils/request.js` 中基于 axios 的封装（自动加上 `baseURL`、超时和错误提示），具体接口实现在 `frontend/src/services/api.js`：

| 场景 | 前端函数 | HTTP 请求 |
| --- | --- | --- |
| 登录 | `login(credentials)` | `POST /api/auth/login`，JSON 体 `{ username, password }` |
| 注册（未登录） | `registerUser(formData)` | `POST /api/auth/register`，JSON 体 `{ username, email, password }` |
| 注册（管理员代注册） | `registerUser(formData, token)` | 携带 `Authorization: Bearer <token>` 调用 `POST /api/users` |
| 拉取当前用户 | `fetchProfile(accessToken)` | `POST /api/auth/me`，JSON 体 `{ token: accessToken }` |

### 状态管理

`App.vue` 的 `handleLogin` 逻辑：

1. 调用 `login()` 获取 `access_token` / `refresh_token`；
2. 将令牌写入 `localStorage`；
3. 调用 `fetchProfile()` 尝试 `/api/auth/me`，成功后将用户信息渲染到 `HomeView`。

`handleRegister` 根据是否有 `access_token` 自动选择公共注册或管理员注册路径，注册成功后提示用户切换到登录 Tab 继续登录。

## 3. FastAPI 接口

关键路由位于 `StarWeb-Fastapi/app/api/rest/auth.py`：

| 路径 | 说明 |
| --- | --- |
| `POST /api/auth/login` | 接收 JSON 或 Form 表单中的 `username` / `password`，返回访问令牌、刷新令牌等信息。 |
| `POST /api/auth/register` | 公共注册端点，接受 `UserCreate` 模型；内部调用 `UserService.create_user`，会校验用户名 / 邮箱唯一性。 |
| `POST /api/auth/me` | 接收 `{ token }`，解析访问令牌或刷新令牌并返回用户信息。 |
| `POST /api/auth/refresh` | 接收刷新令牌，返回新的访问令牌。 |

管理员代注册走 `/api/users`（在 `app/api/rest/user.py` 中定义），该路由受 `get_current_user`/权限依赖保护，需要在请求头附带有效的 `Bearer` 令牌。

## 4. 时序图（文字版）

```
访客在 AuthPanel 填写注册表单
        ↓（POST /api/auth/register）
FastAPI 通过 UserService 校验并写入数据库
        ↓
前端提示“注册成功”，切换到登录 Tab
        ↓（POST /api/auth/login）
FastAPI 校验凭证，返回 access_token + refresh_token
        ↓
前端保存 token，并调用 POST /api/auth/me
        ↓
FastAPI 解析 token 返回用户信息
        ↓
HomeView 展示欢迎页，并允许刷新 / 退出登录
```

这样即可完成完整的用户自助注册与登录闭环，若需要管理员批量建号，只需在登录态下复用注册表单即可。

## 5. 为什么一开始无法正常注册？

项目原型只提供了 `/api/users` 这一「受保护」的用户创建接口。该接口在 `app/api/rest/user.py` 中声明了 `current_user: User = Depends(get_current_user)`，也就是必须携带合法的 Bearer Token（登录态）才能访问，而且通常只开放给管理员：

```python
@router.post("", response_model=UserResponse, status_code=status.HTTP_201_CREATED)
async def create_user(
    user_data: UserCreate,
    current_user: dict = Depends(get_current_user)
):
    ...
```

由于缺少公共注册端点，前端在未登录状态下直接调用 `/api/users` 会被依赖项拦截，FastAPI 返回 `401 Unauthorized` 或 `403 Forbidden`。这也是“管理员必须先登录才能注册其他人”逻辑的由来。

为了解决普通用户注册的问题，后端在 `app/api/rest/auth.py` 中补充了 `/api/auth/register`，它复用 `UserService.create_user` 但不附带任何认证依赖，前端旧的注册表单也随之指向该接口。这样就形成了：

1. **公共注册**：`POST /api/auth/register` → 访客创建自己的账号；
2. **管理员代注册**：管理员登录后使用相同表单，axios 会自动附带 `Authorization` 调用 `/api/users`，满足原有的鉴权约束。

通过这一分工，既遵循了项目的鉴权设计（敏感接口仍受保护），又让用户自助注册成为可能。

## 6. 完整链路回顾

1. **准备环境**：启动 FastAPI (`python main.py`) 与前端 (`npm run serve`)，确保 `.env.development` 中的 `VUE_APP_API_BASE_URL` 指向后端地址。
2. **注册用户**：
   - 访客模式：在登录页切换到“注册” → 填写用户名/邮箱/密码 → `POST /api/auth/register` 成功；
   - 管理员模式：先登录管理员账号，重复使用注册表单创建团队成员，前端自动携带 token 调用 `/api/users`。
3. **登录**：注册成功后切换到“登录”Tab，提交用户名/密码；前端调用 `POST /api/auth/login`，保存返回的访问令牌与刷新令牌。
4. **同步用户信息**：登录成功即调用 `POST /api/auth/me`，将用户资料渲染到主页，支持刷新 / 退出等操作。
5. **鉴权联动**：任何需要权限的 API（如 `/api/users`）都由 FastAPI 的依赖系统控制；前端只需在 axios 请求头中附带 `Authorization: Bearer <access_token>` 即可。

遵循以上步骤即可得到完整、可扩展的“注册 → 登录 → 鉴权”体验，既方便普通用户，也能满足管理员批量管理账号的需求。
