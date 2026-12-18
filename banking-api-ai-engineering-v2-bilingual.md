# Enterprise Banking API AI Engineering System V2.0
# 企业银行 API AI 工程体系 V2.0

**Status / 状态:** Proposed reference architecture / 建议性参考架构  
**Date / 日期:** 2026-12-18

## 1. Executive summary / 执行摘要

Move from reactive troubleshooting toward proactive engineering using two agents, reusable skills and independently enforced deterministic controls. This is a generic architecture for regulated financial services, not an assessment of any particular institution.

从响应式排障走向前瞻式工程，采用两个 Agent、可复用 Skills 和独立强制执行的确定性控制。本方案是金融行业通用参考架构，不代表任何特定机构的实际审计结论。

Reference stack: Gemini CLI, Apigee, Spring Boot, Node.js/NestJS, Python API tests, OpenAPI, GCP and GitLab CI/CD.

参考技术栈：Gemini CLI、Apigee、Spring Boot、Node.js/NestJS、Python API 测试、OpenAPI、GCP 和 GitLab CI/CD。

## 2. Architecture decision / 架构决策

| Layer / 层级 | Responsibility / 职责 | Boundary / 边界 |
|---|---|---|
| Gatekeepers / 强制门禁 | Contract diff, secret scanning, DLP, protected regression tests / 契约差异、密钥扫描、数据防泄漏、受保护回归测试 | Independent CI and policy enforcement; fail closed / 独立 CI 与策略执行，失败即阻断 |
| Engineering Agent / 工程 Agent | Design, implementation, migration, diagnostics and knowledge curation / 设计、实现、迁移、诊断及知识策展 | Scoped read access and isolated draft changes; human approval / 限定只读访问与隔离草稿变更，人工审批 |
| Intelligence Agent / 技术情报 Agent | Public standards, regulatory developments, release notes and research / 公开标准、监管动态、版本公告与研究 | Separate workspace, no internal credentials or production access / 独立工作区，无内网凭证及生产访问 |
| Shared knowledge / 共享知识 | API inventory, ADRs, contracts, runbooks, reference implementations / API 清单、架构决策、契约、运行手册、参考实现 | Internal approved storage; provenance and access control / 经批准的内部存储、来源追踪及访问控制 |

Start with one engineering orchestrator and one research agent. Introduce specialist subagents only when measured evaluation shows a benefit from separate context, permissions or parallelism.

初期仅设一个工程编排器与一个研究 Agent。只有评估证明独立上下文、权限或并行执行带来收益时，才增加专业 Subagent。

## 3. Skill portfolio / 技能组合

| Skill | Scope / 范围 | Priority / 优先级 |
|---|---|---|
| api-contract-review | OpenAPI, HTTP semantics, errors, compatibility / 契约、HTTP 语义、错误及兼容性 | P0 |
| security-triage | OAuth/OIDC, PII, logging, vulnerability interpretation / 安全问题辅助分诊 | P0 |
| production-diagnostics | Correlate sanitized logs, traces, gateway faults and deployment metadata / 关联脱敏日志、调用链、网关故障及发布信息 | P0 |
| regression-analysis | Python test results, negative and boundary cases / Python 回归、异常及边界用例 | P1 |
| differential-testing | Compare observable behavior across implementations / 比较不同实现的可观察行为 | P1 |
| knowledge-curation | Registry, ADR, dependency and documentation drift / 注册表、架构决策、依赖及文档漂移 | P1 |
| apigee-review | Proxy, policy, shared flow, routing and quotas / 代理、策略、共享流程、路由及配额 | P2 |
| modernization | Migration decomposition and reference implementation alignment / 迁移拆解及参考实现对齐 | P2 |
| banking-domain | Payment lifecycle, reconciliation, idempotency / 支付生命周期、对账、幂等 | P2 |
| technology-watch | HTTP/TLS, FAPI, Open Banking, framework releases / 协议、开放银行及框架动态 | Parallel / 并行 |
| release-assurance | Evidence aggregation and release risk explanation / 发布证据汇总及风险解释 | P3 |

Skills guide judgment; scripts enforce measurable invariants. A skill is not a security boundary.

Skill 指导判断，脚本强制验证可度量的不变量。Skill 不是安全边界。

## 4. Security control plane / 安全控制面

- Enforce least privilege through IAM, isolated runners, protected branches and approved tool allowlists. / 通过 IAM、隔离 Runner、保护分支及工具白名单实施最小权限。
- Apply approved DLP and secret detection before model submission; block or quarantine uncertain inputs. Never rely on prompts alone. / 模型输入前执行获批的 DLP 与密钥检测；不确定输入应阻断或隔离，不依赖提示词。
- Treat retrieved content as untrusted data. HTML cleaning is not sufficient against prompt injection; isolate research from write-capable tools and validate structured outputs. / 外部内容一律视为不可信数据。HTML 清洗不足以防御提示注入，研究环境必须与写权限工具隔离，并验证结构化输出。
- Keep audit evidence, model/tool versions, approval records and policy exceptions in approved storage with retention controls. / 在获批存储中保留审计证据、模型及工具版本、审批与例外记录，并控制保留期限。
- The model cannot waive gates, approve compliance, merge protected changes or deploy production. / 模型不得豁免门禁、签署合规、合并受保护变更或发布生产。

| Action / 操作 | Engineering / 工程 | Intelligence / 情报 |
|---|---|---|
| Approved internal read / 获批内部读取 | Scoped / 限定 | Denied / 禁止 |
| Public retrieval / 公开检索 | Approved sources only / 仅获批来源 | Allowed in isolation / 隔离允许 |
| Sandbox edits / 沙箱修改 | Allowed within task / 任务范围内允许 | Research artifacts only / 仅研究产物 |
| Production writes / 生产写入 | Denied / 禁止 | Denied / 禁止 |
| Release approval / 发布审批 | Human only / 仅人工 | Human only / 仅人工 |

## 5. Migration assurance / 迁移保障

For a strict Spring Boot to NestJS migration, preserve the original Swagger and Python test files byte-for-byte. Pin their baseline hashes in protected CI. Semantic contract comparison is an additional check, not a substitute for exact equality.

严格迁移场景下，原始 Swagger 与 Python 测试文件须逐字节保持一致，在受保护 CI 中固定基线哈希。语义契约比较是额外检查，不能替代完全一致性。

Validate status codes, headers, payloads, error mapping, authentication, timeouts, retries, concurrency, transaction boundaries, idempotency persistence, monetary precision, rounding, timezone handling and downstream side effects.

验证状态码、响应头、负载、错误映射、认证、超时、重试、并发、事务边界、幂等持久化、金额精度、舍入、时区与下游副作用。

Use synthetic or explicitly approved sanitized replay data in an isolated environment. Shadow traffic is optional and requires separate approval; never duplicate real payment writes. Stub side-effecting downstream systems. Compare results against the original implementation, with explicitly approved normalization of nondeterministic fields.

在隔离环境使用合成数据或明确获批的脱敏回放数据。影子流量是可选方案，须单独审批；不得重复执行真实支付写入。对有副作用的下游使用替身。与原实现比较结果，仅对明确获批的非确定性字段进行归一化。

Exit gate: unchanged protected artifacts, passing original tests, approved differential coverage, security checks, performance thresholds and human review. A draft MR is not evidence of equivalence.

退出门禁：受保护产物不变、原测试通过、差分覆盖获批、安全检查与性能阈值达标、人工审查完成。Draft MR 本身不是行为等价的证据。

## 6. Knowledge curation / 知识策展

Maintain an internal evidence graph linking API identifiers, contract versions, code references, dependencies, ADRs, gateway policies and runbooks. Detect drift through hashes and scheduled comparisons; route proposed corrections to owners rather than silently rewriting authoritative records.

维护内部证据关系，将 API 标识、契约版本、代码引用、依赖、ADR、网关策略和运行手册关联起来。通过哈希及定期比较发现漂移，由负责人审查修正建议，不静默改写权威记录。

Each skill should have an owner, last verification date, applicable versions, dependencies, approved tools, positive and negative fixtures, and a retirement policy. Keep metadata in a separate manifest if the installed CLI does not support custom skill front matter.

每个 Skill 应有负责人、最后验证日期、适用版本、依赖、获批工具、正反例测试及退役策略。如果所用 CLI 不支持自定义 Skill 元数据，则使用独立清单。

## 7. Technology intelligence lab / 技术情报实验室

Monitor official sources using feeds where available, conditional HTTP retrieval, HTML/PDF extraction and specification repository diffs. Record canonical URL, publication date, retrieval date, version, hash and extraction status. Failed parsing must be reported, not interpreted as no change.

优先监控官方来源，按可用性采用订阅源、条件 HTTP 请求、HTML/PDF 抽取和规范仓库差异比较。记录规范链接、发布日期、获取日期、版本、哈希及抽取状态。解析失败必须报告，不能视为没有变化。

Research workflow: discover → deduplicate → verify primary evidence → classify maturity → assess generic impact → propose isolated experiments → review → update ledger.

研究流程：发现 → 去重 → 核验原始证据 → 标注成熟度 → 分析通用影响 → 提议隔离实验 → 审查 → 更新台账。

Track HTTP/TLS, OAuth/OIDC, FAPI, Canadian consumer-driven banking, OpenAPI, Apigee, Spring, Node.js and security advisories. Separate draft, final specification, regulatory adoption and implementation guidance. No specific Canadian adoption announcement or date is asserted in this document.

跟踪 HTTP/TLS、OAuth/OIDC、FAPI、加拿大消费者驱动银行、OpenAPI、Apigee、Spring、Node.js 及安全公告。区分草案、正式规范、监管采纳和实施指南。本文不宣称任何具体加拿大采纳公告或日期已经核实。

FAPI example: map applicable requirements to the authorization server, gateway, resource server, API contract and tests. Assess PAR, PKCE and applicable sender-constrained token mechanisms without assuming every mechanism is mandatory. Test certificate lifecycle, failure behavior and latency in a sandbox. Promote research to backlog when verified obligations, material security risk, consumer demand or approved architectural needs justify it.

FAPI 示例：将适用要求映射至授权服务器、网关、资源服务器、API 契约及测试。评估 PAR、PKCE 和适用的发送方约束令牌机制，不假设每种机制均为强制要求。沙箱验证证书生命周期、失败行为和延迟。经核实的义务、重大安全风险、消费方需求或获批架构需求可触发研究进入 Backlog。

## 8. Evaluation and accountability / 评估与责任

Build a versioned benchmark with known contract breaks, clean controls, synthetic sensitive-data fixtures, incident cases and migration regressions. Run repeated evaluations after model, skill or tool changes. Compare against human and deterministic baselines.

建立版本化评估集，包括已知契约破坏、正常对照、合成敏感数据样本、故障案例及迁移回归案例。模型、Skill 或工具变更后重复评估，与人工及确定性基线比较。

| Metric / 指标 | Definition / 定义 |
|---|---|
| Contract detection recall / 契约检测召回率 | Detected seeded breaks / all seeded breaks；检出植入缺陷数 / 全部植入缺陷数 |
| False positive rate / 误报率 | Incorrect flags / clean cases；错误告警数 / 正常案例数 |
| Diagnostic accuracy / 诊断准确率 | Verified correct diagnoses / adjudicated cases；核实正确诊断数 / 已裁定案例数 |
| MTTR / 平均恢复时间 | Compare similar incident classes and severity / 按同类故障与严重程度比较 |
| Migration rework / 迁移返工 | Review rounds and human review hours per comparable MR / 同类 MR 审查轮次与人工时间 |
| Research conversion / 研究转化率 | Accepted ADRs or POCs / reviewed findings；获采纳 ADR 或 POC / 已审查发现 |
| Net benefit / 净收益 | Saved human time minus review, maintenance and operating costs / 节省人工时间减去审查、维护及运行成本 |

Establish baselines before setting numerical targets. Developers own implementation; architects own design decisions; security owners own security exceptions; release approvers own deployment authorization. AI provides evidence and recommendations only.

先建立基线再设定数值目标。开发人员负责实现，架构师负责设计决策，安全负责人负责安全例外，发布审批人负责部署授权。AI 仅提供证据及建议。

## 9. Implementation roadmap / 实施路线图

| Period / 周期 | Deliverable / 交付 | Acceptance / 验收 |
|---|---|---|
| Days 1–30 / 第1–30天 | Contract gate, protected tests, input controls, read-only diagnostics; public research pilot / 契约门禁、保护测试、输入控制、只读诊断及公开研究试点 | Seeded breaks blocked; unauthorized tool calls denied; diagnosis evidence reviewed / 植入缺陷被阻断、越权调用被拒绝、诊断证据经审查 |
| Days 31–60 / 第31–60天 | Differential testing, knowledge inventory, skill evaluation / 差分测试、知识清单、Skill 评估 | Repeatable replay; drift routed to owners; benchmark recorded / 可重复回放、漂移分派负责人、评估基线记录 |
| Days 61–90 / 第61–90天 | One isolated migration pilot, gateway review, research-to-POC workflow / 单个隔离迁移试点、网关审查、研究转 POC | Protected artifacts unchanged; approved behavioral evidence; human sign-off / 保护产物不变、行为证据获批、人工签署 |
| Later / 后续 | Release assurance and optional specialist agents / 发布保障及可选专业 Agent | Demonstrated net benefit and approved governance / 净收益得到验证且治理获批 |

Stop or narrow scope when maintenance or review costs exceed measured benefit. Do not automate release decisions merely because earlier phases succeed.

维护或审查成本超过实测收益时，应停止或缩小范围。前期成功不意味着应自动化发布决策。

## 10. Reference layout / 参考仓库结构

Engineering repository (internal only) / 工程仓库（仅内部）:

    GEMINI.md
    .gemini/skills/
    policies/
    quality-gates/
    evaluation/fixtures/
    knowledge/
    reference-implementations/
    runbooks/
    .gitlab-ci.yml

Separate public research workspace / 独立公开资料研究工作区:

    GEMINI.md
    config/sources.yaml
    collectors/
    state/research-ledger.json
    reports/
    experiments/

Validate actual Gemini CLI configuration, enterprise policies, runner permissions and tool support before implementation. This proposal does not establish compliance or claim any implementation or testing has occurred.

实施前须验证实际 Gemini CLI 配置、企业策略、Runner 权限及工具支持。本提案不构成合规认证，也不宣称已完成实施或测试。

## 11. Primary reference starting points / 官方参考入口

- IETF HTTP Working Group: https://httpwg.org/
- RFC Editor: https://www.rfc-editor.org/
- OpenID FAPI Working Group: https://openid.net/wg/fapi/
- Bank of Canada: https://www.bankofcanada.ca/
- OWASP API Security: https://owasp.org/www-project-api-security/
- OpenAPI Specification: https://spec.openapis.org/
- Gemini CLI documentation: https://geminicli.com/docs/

These are reference starting points, not evidence of a newly verified regulatory decision. / 以上为参考入口，不是新监管决定已核实的证据。
