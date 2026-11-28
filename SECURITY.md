# 安全策略 / Security Policy

## 报告漏洞 / Reporting a vulnerability

请不要在公开 Issue、Discussion 或社交媒体上披露安全问题。

推荐渠道，按优先级：

1. **GitHub 私密漏洞报告**：本仓库 **Security** 标签页 → **Report a vulnerability**
2. **Telegram 管理员**：https://t.me/gtokentool （私聊，开头注明「安全报告」）

报告里请写清：

- 受影响的仓库、页面或合约地址
- 复现步骤
- 影响范围（资金、权限、数据）
- 联系方式（可选）

## 处理时限

- 72 小时内确认收到
- 7 天内给出初步评估
- 修复发布前，不公开漏洞细节

## 范围

**适用**：本组织公开仓库中的智能合约、前端页面、API 与脚本。

**不适用**：第三方依赖（请直接报告给上游）、需要物理接触的攻击、社会工程。

## 禁止事项

任何情况下都不要在公开渠道发布：

- 私钥、助记词、API Key、会话令牌
- 可直接利用的攻击细节
- 真实用户的地址、余额或身份信息

如果误发了敏感信息，请立即删除并轮换对应密钥——删除提交记录不等于密钥失效。

## English

Do not disclose security issues in public issues, discussions, or social media.

Report privately through GitHub Security Advisories (Security tab → Report a vulnerability) or message a Telegram admin at https://t.me/gtokentool with "security report" in the first line.

We acknowledge reports within 72 hours and aim to give an initial assessment within 7 days. Keep the details private until a fix is released.

Never post private keys, seed phrases, API keys, session tokens, exploitable details, or real user addresses and balances in public channels. If you leak a secret by accident, rotate it immediately — deleting the commit does not revoke the key.
