# 闲鱼管家改 ChatGPT API 回复 · 修改单（给 WorkBuddy）

日期：2026-12-24
现状：已部署 本机部署目录 并登录闲鱼账号，管理页 127.0.0.1:8082。截图问题：API 地址还是阿里云 dashscope、模型选了 GPT-4、Key 为空——地址与模型不匹配，这样调不通。

## 目标配置
- API 地址（base_url）：`https://api.openai.com/v1`
- 模型：`gpt-4o-mini`（便宜档，自动回复足够；不要用 gpt-4，贵且慢）
- API Key：海哥本人在管理页粘贴填入，只存本机数据库；WorkBuddy 不经手、不记录、不截图 Key 全文。

## 代码修改（默认值全改，避免新账号又变回通义）
1. `frontend/components/Settings.tsx` 模型下拉：新增 `<option value="gpt-4o-mini">GPT-4o mini（推荐）</option>` 并设为默认选中；保留通义/GPT-4 选项不删。
2. `db_manager.py`：`get_ai_reply_settings` 里 DEFAULT_BASE_URL 改 `https://api.openai.com/v1`、DEFAULT_MODEL 改 `gpt-4o-mini`；异常兜底返回值同步改；建表默认值（model_name DEFAULT）同步改。
3. `reply_server.py`：AI 设置模型类默认值（model_name/base_url，约 4628 行）同步改。
4. 已有数据库：系统设置 ai_api_url/ai_model 与账号 ai_reply_settings 行里的 base_url/model_name 一并更新为新值（只改这两字段，不动 cookie、订单、发货规则、议价设置）。改前备份 data/xianyu_data.db 一份带日期副本。
5. 前端重新构建并确认管理页加载的是新版（模型下拉能看到 GPT-4o mini）。

## 重新部署
- 停服务（stop_local.cmd）→ 改代码/数据库 → 启动（start_local.cmd）→ 确认 127.0.0.1:8082 返回 200、闲鱼账号仍在线（登录态不丢）。
- 开机自启与 8–25 秒延迟、消息合并保持不变；24 小时运行口径按海哥最新要求（无夜间停机）。

## 验收
- [ ] 管理页 AI 配置显示：地址 api.openai.com/v1、模型 GPT-4o mini
- [ ] 海哥填入 Key 后保存，重启服务配置不丢
- [ ] 用测试接口 POST /ai-reply-test/{cookie_id} 或真实测试消息验证 AI 回复成功，日志无报错（回报时只报成功/失败与耗时，不带 Key）
- [ ] 关键词回复、默认回复不受影响；AI 议价底线未确认前保持关闭
- [ ] 账号在线状态截图回报（不含 cookie/Key）

## 红线
- Key 只进本机管理页与本地数据库，不进聊天、Git、日志明文；日志若打印 Key 须打码。
- 不双开云端旧管家；不改自动发货规则。
