<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/cover-dark.svg">
  <img src="assets/cover-light.svg" width="100%" alt="yeah113 · FDE · AI Product Manager">
</picture>
</p>

**Forward Deployed Engineer (FDE) · AI 产品经理**

我和一线用户一起梳理工作流程，再用 Python、TypeScript 和 MCP 把 AI 助手接入 ERP 和知识库。

## 「按上次的订单再来一单」

上次买的是无糖还是原味？我会让助手把两笔相似订单的规格并排列出，等用户选定再生成草稿。提交超时后，先查订单是否已创建，避免重复下单。

[看订单助手设计示例 →](https://github.com/yeah113/yeah113/blob/main/order-assistant.md)　含对话原型和 5 个验收用例。

## 换了电脑，昨天的 AI 工作还能接着做吗？

我做了 [**wb-migrate**](https://github.com/yeah113/wb-migrate)，让 WorkBuddy 用户可以只带走常用技能，也能迁移全部 12 个模块。

为避免覆盖新电脑上的文件，恢复前可以先预览。恢复后用 `doctor` 查漏，出错时还能[回滚](https://github.com/yeah113/wb-migrate#回滚机制)。自测会比对预览前后的文件路径和内容摘要，检查用户文件有没有被改动。

[下载工具](https://github.com/yeah113/wb-migrate/releases/latest)　·　[预览测试源码](https://github.com/yeah113/wb-migrate/blob/v3.4.0/scripts/wb_migrate.py#L4259-L4271)　·　[复现 23 项自测](https://github.com/yeah113/wb-migrate#验证方式)

## 我提交的 Pull Requests

- **[Ragas #3358](https://github.com/vibrantlabsai/ragas/pull/3358)**　修复流式消息解析，让评测工具不再把智能体的有效回答记为空白。
- **[Hugging Face Chat UI #2860](https://github.com/huggingface/chat-ui/pull/2860)**　跨标签页停止生成时，去掉重复回答，保留工具调用卡片。

文档解析　[PDF 嵌套标签](https://github.com/jsvine/pdfplumber/pull/1488)　·　[HTML 转 Markdown 时的链接识别](https://github.com/matthewwithanm/python-markdownify/pull/361)

---

[全部公开仓库 ↗](https://github.com/yeah113?tab=repositories)　·　[查看 PR 进展 ↗](https://github.com/search?q=is%3Apr+author%3Ayeah113&type=pullrequests)
