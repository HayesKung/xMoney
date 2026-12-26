# xMoney — 全渠道赚钱闭环

内容产品化 → 网盘承载 → 多渠道分发销售 → 自动发货 + AI 客服 → 推广佣金叠加 → 数据复盘再投内容。

## 闲鱼客服接入

**本轮以[最简邮件通知闭环方案](docs/xianyu-muse-email-closed-loop.md)为准。** 闲鱼管家沿用 watcher 发现新消息，经本机 V2Ray 连接已有 SMTP 发件服务器。卖家指定一位 Muse 守望自己的邮箱，有业务才访问已登录的闲鱼页面。取消 Muse 定时巡检网页，保留管家监听和已有业务能力。

- [给 Kimi 的完整执行提示词](docs/xianyu-muse-email-kimi-prompt.md) · 只补管家邮件通知，做隔离验证。
- [给指定 Muse 的完整执行提示词](docs/xianyu-muse-mail-watch-prompt.md) · 设置 Muse Mail 守望，收到有效通知后按授权处理。

旧版专职客服方案和 25 项任务书仅供追溯，本轮不重复执行。邮件实收、Muse 主动发现和浏览器操作仍需分别验证。

## 闭环五环
1. **产品环**：数字内容产品（资料包/模板/教程），备稿打包，文件名带版本号。
2. **承载环**：百度网盘「闲鱼产品」文件夹为主、夸克备份；每产品专属分享链接+提取码。
3. **销售环**：闲鱼（本机管家24小时自动回复+自动发货）、小红书、抖音、唯品会、Gumroad/Shopify、SkillPay。
4. **服务环**：自动回复（延迟8-25秒、同买家合并）、AI客服（OpenAI API）、默认回复兜底、卡密库存自动发货。
5. **推广环**：任推邦（百度网盘/夸克/快手等项目佣金），分享链接走推广体系。

## 渠道状态（2026-12-26）
| 渠道 | 状态 | 下一步 |
|---|---|---|
| 闲鱼 | 运行中，12件在售，自动闭环试运行未验收 | 真实FAQ自动发送与真实订单自动发货验收 |
| 百度网盘 | 已就绪 | 上传首个产品生成链接 |
| 任推邦 | 百度项目已开通 | 监控订单与收益 |
| 小红书 | 暂停 | 恢复条件确认 |
| 抖音 | 待接入 | 评估接入方式 |
| 唯品会 | 14天零成本试点素材已备 | 卖家本人注册后启动 |
| Gumroad/Shopify | 已上架 | 引流 |
| SkillPay | 待上架 | 签约后上架 |

## 红线
- 不刷单、不自购、不买曝光；零成本优先，不绑新卡不超免费额度。
- 商品描述不放网盘链接，付款后自动发货消息给链接。
- AI客服不承诺降价、不编造、不引导站外交易。
- 凭据（Key/cookie/密码）永不进仓库与聊天。

## 文档
- [闲鱼管家完整闭环：背景、现状与当前问题](docs/xianyu-butler-closed-loop.md)
- [闲鱼管家 × Muse 专职客服方案（历史参考）](docs/xianyu-muse-customer-service.md)
- [网盘自动发货 SOP](docs/netdisk-autodeliver-sop.md)
- [闲鱼管家 Windows 本机部署](docs/xianyu-butler-windows-handoff.md)
- [管家改 ChatGPT API](docs/xianyu-butler-openai-mod.md)
- [模型换 gpt-6-luna](docs/xianyu-butler-luna-mod.md)
