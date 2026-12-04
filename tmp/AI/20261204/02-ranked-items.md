# AI 排序候选（2026-12-04）

## P0 — Google Gemini API 支持中途更新系统指令和工具
- 事件：Interactions API preview 支持在长对话中发送 system_input，并保持先前提示缓存。
- 为什么重要：Agent 的规则、权限和工具会随任务阶段变化。缓存保持可以降低重新处理对话的成本和延迟。
- 可能影响：开发者需要重新设计权限变更、审计和缓存失效策略。
- 证据：https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/

## P0 — OpenAI 发布 alignment 测量框架
- 事件：OpenAI 将静态 eval、生产监测和对抗性审计列为互补方法。
- 为什么重要：Agent 上线后的安全判断需要覆盖已知风险、真实任务和主动寻找失配行为。
- 可能影响：企业采购会更重视可观测性、评估覆盖和上线后监控。
- 证据：https://openai.com/index/how-we-measure-alignment/

## P1 — OpenAI 扩大 dots 在 ChatGPT 的可用范围
- 事件：dots 向 ChatGPT Plus 全球开放，并扩展到多个计划。
- 为什么重要：产品从问答扩展到持续、主动和跨网站的任务协助。
- 可能影响：权限、用户确认、隐私和失败恢复成为产品约束。
- 证据：https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/

## P1 — 企业推理请求量继续增加
- 事件：OpenAI 称企业用户向大型推理模型发送的请求量约为七个月前的三倍。
- 为什么重要：指标支持推理模型进入技术和业务工作流的判断，但不提供收入或市场份额结论。
- 可能影响：企业会更关注任务成功率、单位成本、人工复核率和权限控制。
- 证据：https://openai.com/index/the-demand-for-frontier-intelligence/

## P1 — Salesforce 工作流接入 ChatGPT 与 Codex
- 事件：OpenAI 与 Salesforce 扩大合作。
- 为什么重要：Agent 的竞争从聊天界面延伸到 CRM 数据、审批和收入运营。
- 可能影响：企业需要评估数据边界、审计日志和失败回退机制。
- 证据：https://openai.com/index/expanding-our-salesforce-partnership/

## P2 — 后量子密码迁移进入企业安全规划
- 事件：多家科技公司支持 NIST 后量子密码标准迁移。
- 为什么重要：长期有效的密钥和供应链依赖需要提前盘点。
- 可能影响：安全预算与基础设施更新会增加，但该事件不是短期 AI 产品发布。
- 证据：https://openai.com/index/joint-statement-post-quantum-cryptography/
