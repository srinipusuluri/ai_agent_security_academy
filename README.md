<div align="center">

# ⛨ AI Agent Security Academy

### Secure the new workforce of AI agents.

A free, practical, end-to-end learning portal for securing LLM applications, RAG systems, tool-using agents, MCP servers, multi-agent workflows and enterprise agent platforms.

**[🚀 Open the live academy](https://srinipusuluri.github.io/ai_agent_security_academy/)**

![Live site](https://img.shields.io/badge/live-GitHub%20Pages-00e6bd?style=for-the-badge)
![OWASP Agentic Top 10](https://img.shields.io/badge/OWASP-Agentic%20Top%2010%202026-9b86ff?style=for-the-badge)
![Labs](https://img.shields.io/badge/hands--on%20labs-18-62a8ff?style=for-the-badge)
![Roadmap](https://img.shields.io/badge/roadmap-24%20weeks-ffc66d?style=for-the-badge)

<code>Agentic AI</code> · <code>LLM Security</code> · <code>MCP / A2A</code> · <code>Red Team + Blue Team</code> · <code>AI Governance</code>

</div>

---

## 💡 Why this exists

A chatbot answers a prompt. An **agent** reasons through a task, picks tools, retrieves data, calls APIs, writes to systems and keeps going across many steps. Every capability you add creates a new trust boundary, and prompt instructions alone are not a security boundary.

This academy teaches you to treat an agent like any other software principal: it needs an identity, least-privilege permissions, a bounded execution environment, logs, and a human in the loop for anything that matters.

## 📚 What you will learn

| # | Module | What you get |
|---|--------|--------------|
| 01 | **Foundations** | Chatbot vs. tool-using agent vs. multi-agent system, and how risk grows with each step |
| 02 | **System architecture** | The full request-to-action path, the security boundaries to draw and the questions to ask of every component |
| 03 | **Threat landscape** | All 10 OWASP Top 10 for Agentic Applications 2026 risks (ASI01 to ASI10) with example scenarios and core defenses |
| 04 | **Defense engineering** | Identity and access, tool and MCP security, prompt and context defense, RAG data security, runtime isolation, observability and response |
| 05 | **Protocol security** | Trust, consent and authorization for MCP, A2A and enterprise API connectors |
| 06 | **Learning roadmap** | A 24-week path from beginner to specialist, with a built-in progress tracker |
| 07 | **Certifications** | Pathways by role: GIAC GAIPS, GAIPT and GASAE, Microsoft agent and cloud security credentials, IAPP AIGP, ISO/IEC 42001, ISC2 |
| 08 | **Hands-on portfolio** | 18 projects, from a prompt injection playground to a secure enterprise agent capstone |
| 09 | **Resource library** | Searchable, filterable standards, frameworks and tools (OWASP, NIST, MITRE ATLAS, MCP, A2A, SAIF, garak, PyRIT) |
| 10 | **Career map** | Roles, skill families and job-search strategy for this emerging field |
| 11 | **Knowledge check** | An 8-question interactive quiz with explanations |
| 12 | **Capstone standard** | What a job-ready agent security portfolio should prove |

## 🎯 The 10 agentic risks you will be able to explain and defend against

| ID | Risk | Core defense |
|----|------|--------------|
| ASI01 | Agent Goal Hijack | Instruction hierarchy, source labeling, policy checks |
| ASI02 | Tool Misuse and Exploitation | Allowlisted tools, typed schemas, least privilege, approvals |
| ASI03 | Identity and Privilege Abuse | Workload identity, short-lived tokens, delegation limits |
| ASI04 | Agentic Supply Chain | Provenance, signing, dependency pinning, vendor review |
| ASI05 | Unexpected Code Execution | Sandboxing, egress restrictions, ephemeral environments |
| ASI06 | Memory and Context Poisoning | Provenance, write authorization, expiry and isolation |
| ASI07 | Insecure Inter-Agent Communication | Mutual authentication, signed context, schemas |
| ASI08 | Cascading Failures | Budgets, circuit breakers, checkpoints, compensating actions |
| ASI09 | Human-Agent Trust Exploitation | Evidence links, approval UX, separation of duties |
| ASI10 | Rogue Agents | Runtime policy, monitoring, kill switch, incident response |

> **Architecture rule:** never let the model decide whether an action is authorized. An independent policy enforcement layer must authorize every sensitive tool call using the real principal, resource, action, context and risk.

## 🛠 Defense engineering at a glance

| Area | Key practices |
|------|---------------|
| 🪪 **Identity and access** | Unique workload identity per agent, short-lived audience-bound tokens, per-user and per-tenant authorization |
| 🧰 **Tool and MCP security** | Explicit allowlists, schema validation, server provenance, approvals for high-impact actions, quotas and egress control |
| 🧠 **Prompt and context defense** | Separate trusted instructions from data, label retrieved content as untrusted, test direct and indirect injection |
| 📦 **Data and RAG security** | Document-level ACLs, tenant-aware retrieval, PII and secrets protection, poisoning detection |
| 🧪 **Runtime and execution** | Sandboxed code, network and filesystem isolation, budgets, kill switch and rollback |
| 📈 **Observability and response** | Trace agent, model, tool and identity; alert on policy violations; keep audit evidence and incident runbooks |

### Risk-tiered action authorization

| Tier | Example action | Recommended control |
|------|----------------|---------------------|
| **Low** | Search approved knowledge articles | Read-only scoped access, log the retrieval |
| **Moderate** | Draft a CRM update or customer email | Validate fields, show a preview, user confirms |
| **High** | Send an external message, change an entitlement, issue a refund | Strong authorization, explicit human approval, transaction limits |
| **Critical** | Delete data, move funds, change privileged access | Default deny or dual approval, independent verification, reversible workflow |

## 🗺 24-week learning roadmap

| Weeks | Phase | Focus |
|-------|-------|-------|
| 1-4 | Core foundations | Python and HTTP, OAuth/JWT, Linux and Git, LLM basics, structured output |
| 5-8 | Agent engineering | Tool calling, agent loops, RAG and vector stores, memory, MCP and A2A concepts |
| 9-12 | Threat modeling | OWASP Agentic Top 10, STRIDE and attack trees, prompt injection labs, tool abuse |
| 13-16 | Security controls | Policy enforcement, sandboxing, RAG access control, secrets management, approval design |
| 17-20 | Testing and operations | Adversarial evaluations, red-team scenarios, tracing, incident response |
| 21-24 | Specialize | Multi-agent security, enterprise cloud, governance, certification prep, capstone |

Then choose a specialization: **AI Red Team** (attack surface discovery, prompt and tool abuse, exploit validation in labs) or **AI Security Engineer** (secure architecture, identity and API security, runtime policy, secure SDLC).

## 🧪 18 hands-on projects

Use synthetic data, mock tools, local models or explicitly authorized sandboxes. Never test third-party agents or systems without permission.

| Level | Projects |
|-------|----------|
| **Beginner** | Prompt injection playground · Agent tool permission matrix · Secrets leakage detector · Safe output validator |
| **Intermediate** | Agent identity simulator · MCP server security review · RAG document ACL enforcement · Memory poisoning test lab · Human approval gateway · Agent action audit dashboard |
| **Advanced** | Agent red-team evaluation suite · Sandboxed code execution service · Multi-agent trust gateway · Agent supply-chain inventory · Runtime policy enforcement point · Agent anomaly detection · AI incident response tabletop |
| **Expert** | Secure enterprise agent capstone |

**Suggested capstone:** build a customer-support agent that searches an approved knowledge base and drafts a CRM update. Enforce record-level access, use a mock CRM write tool, require human approval before updates, test prompt injection and poisoned documents, trace every tool call and produce a security assessment.

## 🎓 Certification pathways

There is no single credential that covers every aspect of agent security. Combine a hands-on AI security credential with agent-building, cloud security and governance credentials for your target role.

| Role | First | Next | Advanced |
|------|-------|------|----------|
| AI agent developer moving into security | Microsoft AI Agent Builder or AI-103 | GIAC GAIPS | Microsoft Cloud and AI Security Engineer |
| AI penetration tester | Security fundamentals plus web/API testing | GIAC GAIPT | GAIPS and advanced red-team practice |
| AI platform security engineer | Cloud security foundation | GIAC GAIPS | Cloud and AI Security Engineer or CCSP |
| AI governance and risk | NIST AI RMF and OWASP agent risks | IAPP AIGP | ISO/IEC 42001 Lead Implementer or Auditor |
| Security automation and SOC | Security operations foundation | GIAC GASAE | GAIPS plus cloud security |

Credential status, prerequisites and exam availability change, so always verify with the issuer.

## 📖 Primary references

- [OWASP Top 10 for Agentic Applications 2026](https://genai.owasp.org/top-10-for-agentic-applications-2026/)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [MITRE ATLAS](https://atlas.mitre.org/)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [Agent2Agent protocol](https://a2a-protocol.org/)
- [Google Secure AI Framework (SAIF)](https://saif.google/)
- [garak LLM vulnerability scanner](https://github.com/NVIDIA/garak)
- [PyRIT](https://github.com/Azure/PyRIT)

## 🚀 Run it locally

The academy is a single self-contained <code>index.html</code> with no build step and no dependencies.

```bash
git clone https://github.com/srinipusuluri/ai_agent_security_academy.git
cd ai_agent_security_academy
open index.html
```

## 🤝 Contributing

Found a broken link, an outdated certification detail or a missing resource? Open an issue or a pull request. Ideas for new labs, quiz questions and threat scenarios are very welcome.

## ⚠️ Responsible use

This material is for education and for defending systems you own or are authorized to test. Do not run attack techniques against third-party systems without permission.

---

<div align="center">

**If this helps you, please ⭐ star the repo and share it with someone building agents.**

Built by [Srini Pusuluri](https://www.linkedin.com/in/pusulurisrinivasa) · [More AI projects on GitHub](https://github.com/srinipusuluri)

</div>
