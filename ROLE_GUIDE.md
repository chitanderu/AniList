# 从零实现「用户添加/展示角色」指南

本文面向需要在 Star Web (FastAPI) 项目里落地基于角色的访问控制（RBAC）的开发者。内容涵盖数据库准备、后端 API、业务服务、前端对接与测试校验，帮助你一步步完成“创建角色 → 为用户分配角色 → 查询并展示角色”的闭环。项目示例均以仓库中的 `StarWeb-Fastapi` 目录为准。

---

## 1. 基础准备

1. **确认模型与迁移**  
   - 角色/权限/用户-角色关联模型位于 `StarWeb-Fastapi/app/models/rbac.py`，关键字段：`Role (name/code/permissions)`、`UserRole (user_id/role_id/data_scope)`。  
   - 对应迁移文件在 `StarWeb-Fastapi/resources/migrations/models/0_20251204155021_init.py`，务必先运行迁移，确保数据库存在 `roles`、`permissions`、`user_roles` 等表。  

2. **启动后端环境**  
   ```bash
   cd backend
   pip install -r requirements.txt
   python main.py  # 默认监听 http://127.0.0.1:8005
   ```

3. **前端 API 地址**  
   需要在 `frontend/.env.development` 中设置 `VUE_APP_API_BASE_URL=http://127.0.0.1:8005`，这样 axios 会自动把请求代理到本地后端。

---

## 2. 角色 CRUD（接口已内置）

> 接口位置：`StarWeb-Fastapi/app/api/rest/rbac.py`

1. **创建角色**  
   - `POST /api/roles`，请求体对标 `RoleCreate`（见 `app/schemas/rbac.py`）：`name`、`code`、`description`、`permission_ids`。  
   - 服务层 `RoleService.create_role` 会校验 `name/code` 唯一性，然后写入 `roles` 表。  
   - 示例请求：
     ```bash
     curl -X POST http://127.0.0.1:8005/api/roles \
       -H "Authorization: Bearer <token>" \
       -H "Content-Type: application/json" \
       -d '{
             "name": "运营管理员",
             "code": "ops_admin",
             "description": "运营后台",
             "permission_ids": [1,2,3]
           }'
     ```

2. **更新/删除/查询角色**  
   - `PUT /api/roles/{role_id}`、`DELETE /api/roles/{role_id}`、`GET /api/roles` 均已实现，可直接用于管理角色库。  
   - `GET /api/roles?page=1&page_size=10&name=admin` 支持分页和模糊搜索，用来做后台列表。  

> 至此你已经可以独立维护角色字典，接下来需要给用户赋予角色。

---

## 3. 为用户分配角色

项目当前的 `UserService` 未直接暴露“分配角色”方法，建议按以下步骤实现：

1. **扩展服务层 (`app/services/user.py`)**  
   ```python
   from app.models.rbac import Role

   class UserService:
       ...
       @staticmethod
       async def assign_roles(user_id: int, role_ids: list[int]):
           user = await User.get_or_none(id=user_id)
           if not user:
               raise ValueError("用户不存在")

           roles = await Role.filter(id__in=role_ids)
           if len(roles) != len(role_ids):
               raise ValueError("存在无效的角色ID")

           await user.roles.clear()        # 或按需只新增/删除
           await user.roles.add(*roles)
           await user.save()
           return user
   ```

2. **新增路由 (`app/api/rest/user.py`)**  
   ```python
   @router.put(
       "/{user_id}/roles",
       response_model=UserResponse,
       dependencies=[Depends(require_roles("admin"))]
   )
   async def update_user_roles(user_id: int, role_ids: List[int]):
       try:
           return await UserService.assign_roles(user_id, role_ids)
       except ValueError as e:
           raise HTTPException(status_code=400, detail=str(e))
   ```
   - 通过 `require_roles("admin")` 限制只有管理员可分配角色；也可换成 `require_permissions("user.manage")`。

3. **前端操作**  
   - 在用户管理页面增加“角色多选”组件，提交 `PUT /api/users/{user_id}/roles`。  
   - 常见做法：列表中点击“编辑角色”，拉取 `GET /api/roles` 作选项，选完后调用接口保存。

---

## 4. 展示当前用户的角色/权限

> 后端接口已经准备好，位于 `app/api/rest/user.py`。

1. **获取角色列表**  
   - `GET /api/users/me/roles` → `get_my_roles()`。内部调用 `get_current_user_roles`（`app/core/security/deps.py`），默认返回角色 `code` 集合。  
   - 如果需要名称/描述，可把 `values_list("role__code")` 改成 `values("role__code", "role__name", "role__description")` 并更新响应模型。

2. **获取权限列表**  
   - `GET /api/users/me/permissions` → `get_my_permissions()`，同样来自 `deps.py` 中的工具函数。  
   - 组合 `roles` + `permissions` 可以驱动前端路由守卫或按钮显隐。

3. **前端调用示例**  
   ```js
   // frontend/src/services/api.js
   export const fetchMyRoles = () => request.get('/api/users/me/roles');
   export const fetchMyPermissions = () => request.get('/api/users/me/permissions');
   ```
   - 登录成功后调用，结果可以渲染在个人信息卡片或设置页，例如：
     ```vue
     <el-tag v-for="role in roles" :key="role">{{ role }}</el-tag>
     ```

---

## 5. 全流程自检

1. **准备测试账户**：使用 `POST /api/users` 或 `POST /api/auth/register` 创建一个普通用户，以及一个管理员（数据库里 `is_superadmin=1` 或赋予 `admin` 角色）。
2. **验证角色分配接口**：管理员登录 → 调 `PUT /api/users/{id}/roles` → 查询 `GET /api/users/{id}` 或直接查 `user_roles` 表确认记录写入。
3. **验证展示接口**：普通用户登录，调用 `GET /api/users/me/roles`，确认返回数组；在前端 UI 中展示角色标签。
4. **权限保护测试**：尝试使用普通用户调用分配接口，应得到 `403`（由 `require_roles/require_permissions` 拦截）。

---

## 6. 进阶建议

- **响应体补充角色信息**：需要在 `UserResponse` / `UserList`（`app/schemas/user.py`）里新增 `roles: List[str]` 字段，并在服务层序列化。这样用户列表就能直接看到角色。  
- **角色树 & 权限树**：`PermissionService.get_permission_tree()` 提供 `GET /api/permissions/tree`，可用于前端构造“角色拥有的权限”树形多选。  
- **批量赋权**：若要一次性给多个用户赋角色，可扩展一个批量接口或在任务队列中执行。  
- **审计记录**：在 `UserRole` 关联模型上已有 `TimestampMixin`（创建/更新时间），可结合操作日志表记录是谁修改了谁的角色。

---

通过以上步骤，你就能够在 Star Web 项目里完成从 0 到 1 的“用户添加角色 & 展示角色”链路：
1. 构建并维护角色/权限字典；
2. 实现/调用用户角色分配接口；
3. 在前端或 API 中拉取角色信息并展示；
4. 结合 `require_roles/require_permissions` 对敏感接口做访问控制。

