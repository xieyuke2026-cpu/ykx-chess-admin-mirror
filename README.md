# ykx-chess 数据管理器

私人仓库。ykx-chess 的后台管理页：总览计数、用户管理（改角色 / 重置密码 / 删除）、联机房间管理。

- 纯静态单页，无构建步骤，部署在 Cloudflare Pages
- 数据接口是 ykx-chess 主站的 `/api/admin/*`，服务端校验 developer 角色；本页本身不含任何密钥
- 登录令牌只存在浏览器 sessionStorage，关标签页即失效

主项目：https://github.com/xieyuke2026-cpu/ykxchess
