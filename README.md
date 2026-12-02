# 企业级软件系统技术风险防控规范

**Enterprise Software Technology Risk Control Standard**

面向企业级软件系统的技术风险识别、控制与验证参考规范。内容覆盖资金与交易安全、身份认证与访问控制、数据安全、应用与 API 安全、系统稳定性、软件供应链、研发运维治理，以及 AI 应用与 Agent 风险。

> **状态说明：** 当前为 V1.1 社区公开修订版，欢迎技术讨论与审慎改进。本文档不是法律意见、监管解释、认证标准或任何组织的正式制度。使用者应结合业务风险、适用法律法规、监管要求和组织制度进行评估。
>
> **权利与来源说明：** 本文档基于既有技术风险规范整理修订。公开发布者应确保对原始材料及其衍生内容具有必要的公开发布权。移除组织标识不代表取得原始材料的开源授权。当前仓库暂不附加开源许可证；在权利状态确认前，请勿将其视为已获 OSI 认可许可证授权的开源软件或规范。

## 文档

- [企业级软件系统技术风险防控规范 V1.1（中文）](docs/企业级软件系统技术风险防控规范.md)


## 项目维护与参与

- [贡献指南](CONTRIBUTING.md)
- [V1.2 项目路线图](ROADMAP.md)
- [第一篇技术文章：为什么整理这份规范？](articles/为什么整理企业级软件系统技术风险防控规范.md)
- [提交技术勘误](https://github.com/shenmezi/enterprise-tech-risk-standard/issues/new?template=01-technical-correction.md)
- [提出风险控制建议](https://github.com/shenmezi/enterprise-tech-risk-standard/issues/new?template=02-risk-proposal.md)
- [分享工程风险案例](https://github.com/shenmezi/enterprise-tech-risk-standard/issues/new?template=03-engineering-case.md)


## 主要内容

1. 总则：风险等级、规范强度、适用范围与例外管理
2. 资金与交易安全：金额精度、并发、幂等、事务、对账和状态机
3. 身份认证与访问控制：认证、RBAC/ABAC/ReBAC、对象级授权和多租户隔离
4. 数据安全与隐私保护：分类分级、加密、密钥管理、日志和数据生命周期
5. 应用与 API 安全：注入、SSRF、CSRF、文件上传和 API 滥用
6. 系统稳定性与高可用：超时、重试、数据库、缓存、MQ、备份和可观测性
7. 基础设施与软件供应链安全：依赖、SBOM、CI/CD、云和容器安全
8. 研发质量、发布与运维治理：测试、变更、SRE 和应急响应
9. AI 应用与 Agent 风险防控：提示词注入、工具权限、数据泄露和自主执行控制
10. 技术风险防控检查清单
11. 规范落地与持续改进

## 规范使用原则

- 以风险控制目标为核心，不将某个技术产品或架构模式规定为所有系统的唯一方案。
- 区分“必须（MUST）”“应当（SHOULD）”和“建议（MAY）”，并明确适用条件。
- 重要控制项应有测试、监控、审计、演练或其他可验证证据。
- 对不适用或无法满足的条目，应记录理由、替代控制、剩余风险、责任人和整改期限。
- 对金融、保险、支付、医疗、跨境及其他受监管场景，应优先遵循适用法律法规和监管要求。

## 参与贡献

欢迎通过 Issues 讨论问题，通过 Pull Requests 提交修订建议。建议贡献内容包括：

- 指出具体条款、适用边界或技术表述的问题；
- 提供可复现的工程案例、测试结果或权威参考资料；
- 说明建议修改的风险背景、收益和潜在副作用；
- 避免提交企业内部机密、个人信息、凭证、未公开漏洞细节或未经授权的材料。

## 参考资料

- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP API Security Top 10](https://owasp.org/www-project-api-security/)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [NIST Secure Software Development Framework](https://csrc.nist.gov/Projects/ssdf)
- [OpenTelemetry Documentation](https://opentelemetry.io/docs/)
- [Google Site Reliability Engineering](https://sre.google/books/)
- [SLSA Framework](https://slsa.dev/)
- [SPDX](https://spdx.dev/)

## 版本记录

| 版本 | 日期 | 说明 |
|---|---|---|
| V1.0 | 原始版本 | 初始技术风险防控规范 |
| V1.1 | 2026-12-02 | 社区公开修订：重构章节，校准技术要求，补充软件供应链、云原生、SRE、AI Agent 风险及工程检查清单 |

---

**维护状态：** 社区讨论与持续修订中。
