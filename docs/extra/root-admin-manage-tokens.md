# 超级管理员管理所有用户令牌 — 需求

参考实现：分支 `feat/root-admin-manage-tokens` 的 `e14530b0e`（主体）与 `30652971a`（仅补注释）；`fb8293bca` 为合入 rc.25 时的冲突处理，仅将批量删除的缓存清理改为删除前调用 `invalidateTokensCache`。

## 目标

- Root（`role = 100`）可查看、搜索、创建、编辑、删除任意用户的令牌，可查看单个/批量明文 Key，并可按用户筛选。
- 非 Root 只能操作自己的令牌，权限行为不变。
- 新增用户选项接口仅 Root 可访问。

## 权限规则

- `/api/token/*` 保持 `UserAuth`，由 controller 按 `role == RoleRootUser` 分流；服务端强制，不能只靠前端隐藏。
- Root 可操作任意已存在用户（含同级 Root）；目标用户不存在时拒绝；创建时省略 `user_id` 默认自己；编辑时可填写 `user_id` 将令牌转移给另一活跃用户。
- `/api/user/options` 放在 `middleware.RootAuth()` 路由组，不放在 `AdminAuth` 组，普通管理员不可调用。
  - 该路由仍需在 `middleware/access_token_routes.go` 声明访问令牌规则（`user:read`），否则 `router` 的路由覆盖测试会失败。
- 软删除用户的令牌不纳入管理员令牌范围：列表、搜索、计数、详情、取 Key、更新、删除、批量操作统一排除。
  - 查询使用显式条件 `JOIN users ON tokens.user_id = users.id AND users.deleted_at IS NULL`；GORM 不会自动为手写 JOIN 应用用户软删除作用域。
  - 原因：软删除用户的 API Key 已被 `TokenAuth` 判为无效；与 `SearchUserOptions` 的统计口径一致，避免「All users」计数与列表总数不一致；避免暴露失效凭证。

## 后端接口

| 接口 | Root | 非 Root |
|---|---|---|
| `GET /api/token/` | 全部可见用户令牌，可 `?user_id=X` 筛选 | 仅自己 |
| `GET /api/token/search` | 全局搜索，支持 `user_id`、`keyword`、`token` | 仅自己 |
| `GET /api/token/:id` | 任意可见用户令牌 | 仅自己 |
| `POST /api/token/:id/key` | 任意可见用户令牌；跨用户时审计 | 仅自己 |
| `POST /api/token/` | 可带 `user_id` 为他人创建 | 强制归属自己 |
| `PUT /api/token/` | 可更新任意可见用户令牌，可带 `user_id` 转移归属；跨用户或转移时审计 | 仅自己，忽略 `user_id` |
| `DELETE /api/token/:id` | 可删除任意可见用户令牌；跨用户时审计 | 仅自己 |
| `POST /api/token/batch` | 任意可见令牌 ID；批量审计 | 仅自己 |
| `POST /api/token/batch/keys` | 任意可见令牌 ID；跨用户部分审计 | 仅自己 |
| `GET /api/user/options` | 用户下拉选项，仅 Root | 不可访问 |

细节：

- 管理员列表/搜索通过 `JOIN users`（要求 `users.deleted_at IS NULL`）返回 `username`；响应中的 Key 仍掩码，明文只从取 Key 接口返回。
- 搜索复用现有规则：`keyword` 匹配名称，`token` 匹配 Key（去掉 `sk-`），分页与 `searchHardLimit` 不变；无效 `user_id` 视为不筛选。
- 为他人创建：令牌数量上限按目标用户计数，`auto_groups` 按目标用户分组校验。
- 更新他人令牌：`auto_groups` 按令牌所有者分组校验。
- 转移归属（Root 编辑时带不同的 `user_id`）：目标用户必须活跃；按新所有者校验令牌数量上限与 `auto_groups`；请求未携带 `auto_groups` 时清空旧所有者的自定义顺序，回退全局顺序；`Token.Update()` 显式写入 `user_id`；非 Root 忽略该字段。
- 更新响应与审计都返回新所有者；转移时 `changed_fields` 包含 `user_id`。
- 批量删除使用当前分支的 `invalidateTokensCache(tokens)` 在删除前清理缓存。
- 用户选项：`include_token_counts=false` 返回 `user_id + username`；`true` 另返回每用户令牌数及总数，排除软删除用户和软删除令牌，按用户名升序；响应 `{ options, total }`。

## 数据层

- `Token` 增加只读联表字段 `Username`（JSON 名 `username`，GORM 标签 `gorm:"->"`），无数据库迁移。
- 新增：`SearchTokensAdmin`、`GetAllTokensAdmin`、`CountTokensAdmin`、`BatchDeleteTokensAdmin`、`GetTokenKeysByIdsAdmin`、`SearchUserOptions` 及 `UserOption{UserId, Username, Count}`。

## 审计

- Root 代他人操作必须留痕：操作者、目标用户 ID/用户名、令牌 ID/名称；批量记录 count/IDs；审计参数不得包含明文 Key。
- Action：`token.admin_create`、`token.admin_update`、`token.admin_transfer`、`token.admin_delete`、`token.admin_batch_delete`、`token.admin_key_view`、`token.admin_key_view_batch`。
- 创建、更新、删除、单个查看 Key 仅跨用户记录；批量查看 Key 仅记录他人令牌；参考实现中 Root 的批量删除无论是否跨用户都记录。
- 转移归属固定记录一条 `token.admin_transfer`：`previous_user_id/previous_username` 与 `new_user_id/new_username` 成对出现，替代 `token.admin_update`，避免一次操作产生两条日志。
- 审计参数只含 ID、用户名、名称与变更字段，不含明文 Key。
- 当前分支已有 `middleware.TokenOperationAudit()` 自动记录 `token.*`。实施时应在其基础上补充目标用户上下文或生成 `token.admin_*`，避免一次操作产生两条日志。
- 展示文案需同步加入 [controller/audit.go](../../controller/audit.go) 模板、[format.ts](../../web/src/features/usage-logs/lib/format.ts) 的 `AUDIT_TEMPLATES` 及全部 7 个前端 locale。

## 前端

- `ApiKeysProvider` 按 `role === ROLE.SUPER_ADMIN` 提供 `isRoot`。
- 列表/搜索/创建 API 支持 `user_id`；`ApiKey` 增加可选 `username`。
- Root 显示用户名列和用户筛选（单选，「All users」+ 各用户计数）；筛选走服务端 `user_id`，列自身不做客户端过滤。
- Root 在创建和编辑抽屉都显示「Target User」：创建默认当前用户，编辑默认令牌当前所有者，可改为其他活跃用户以转移归属；请求仅包含活跃用户的选项；批量创建均携带同一 `user_id`。
- 编辑切换目标用户时，`auto_groups` 按新所有者重新拉取并清空已选分组，避免提交不属于新所有者的分组。
- 路由搜索参数增加 `user_id` 数组；`users/api.ts` 增加 `searchUserOptions`。
- 补齐 `Search users...` 等缺失 locale 文案；`faceted-filter.tsx` 的已选条件/清除区域需移到 `CommandList` 外部。

## 测试与验收

- 后端在 `controller/token_test.go` 补充：Root 全部/筛选/掩码、查看/创建/更新/删除他人令牌、默认归属自己、目标不存在、同级 Root、非 Root 拒绝、审计参数。
- 归属转移：成功转移后 `user_id`/`username` 更新且计数按新所有者；目标不存在或已软删除时拒绝；新所有者达到令牌上限时拒绝；非 Root 携带 `user_id` 不生效；审计为单条 `token.admin_transfer` 且含前后所有者、无明文 Key。
- 回归软删除范围：软删除用户及其令牌不出现在列表/搜索/计数，详情/取 Key/更新/删除被拒绝；「All users」计数等于未筛选列表总数。
- `model/user_option_test.go` 覆盖软删除用户/令牌不计入用户选项统计。
- 新增联表/分组查询验证 SQLite、MySQL、PostgreSQL；无 Schema 迁移。
- 前端执行类型检查、lint、构建与现有测试；API 凭证相关操作按 OWASP ASVS 做服务端鉴权、掩码与审计。
