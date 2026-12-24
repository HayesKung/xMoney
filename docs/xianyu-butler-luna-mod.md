# 闲鱼管家模型换 gpt-6-luna 修改单（2026-12-24）

背景：gpt-4o-mini 已被 OpenAI 列入退役，2027-01-14 停用（已用海哥 key 实测 shutdown_date=2027-01-14）；官方替代 gpt-6-luna 已实测可用、无停用日期、更便宜。管家「系统与AI」页模型下拉只有 5 个固定选项（GPT-4o mini/通义千问 Plus/通义千问 Turbo/GPT-3.5 Turbo/GPT-4），无 gpt-6-luna 且不能自定义输入。

## 改动
1. frontend/components/Settings.tsx 模型下拉新增选项：显示名「GPT-6 Luna（推荐）」，值 `gpt-6-luna`，设为默认选中；GPT-4o mini 保留但去掉「推荐」标注（2027-01-14 后失效）。
2. 后端默认值同步：db_manager.py 与 reply_server.py 的 DEFAULT_MODEL/兜底模型改 `gpt-6-luna`（base_url 保持 https://api.openai.com/v1）。
3. 已有数据库：系统设置 ai_model 与账号 ai_reply_settings 的 model_name 更新为 `gpt-6-luna`（只改模型字段，改前备份 DB 带日期副本，不动 cookie/订单/卡密/发货/议价/Key）。
4. 顺带修 Key 明文显示：「系统与AI」页 API Key 改为密码掩码显示（type=password 或 ••••），只在编辑时可输入新值，不回显完整 Key。
5. 前端重构建，重新部署：停→改→启，确认 127.0.0.1:8082 返回 200、闲鱼账号在线、AI自动回复开关与提示词不丢、默认回复不丢。

## 验收
- 「系统与AI」页模型显示 GPT-6 Luna，刷新不丢；Key 掩码显示。
- 账号在线、AI 标签在、自动回复开。
- 日志无模型报错（model_not_found 等）。
- 回报只报成功/失败与模型名，不带 Key 内容。

## 红线
- Key 不进聊天/Git/日志明文；不双开云端管家；不改发货/议价规则。
