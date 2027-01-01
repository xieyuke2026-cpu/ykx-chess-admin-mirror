# 哨兵 Sentinel · ykx-chess 管理后台

ykx-chess 的后台管理页：数据大屏（用户增长 / 日活 / 对局 / 谜题 / 留存 / ELO 分布 / 活动 / 会员）、
用户与房间管理、聊天审查、举报与信誉异常处理、风险评分名单、AI 审核反馈统计、公告与活动管理、审计日志。

- 纯静态单页，无构建步骤，部署在 Cloudflare Pages / GitHub Pages
- 数据接口是 ykx-chess 主站的 `/api/admin/*`，服务端校验 developer 角色；本页本身不含任何密钥
- 登录令牌只存在本机浏览器
- 危险操作需输入确认文字防误触

主项目：https://github.com/xieyuke2026-cpu/ykxchess
