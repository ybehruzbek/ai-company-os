# AI Company OS Documentation

> **Status:** In Development
>
> This repository contains the complete technical documentation for AI Company OS.
>
> The documentation is written before implementation. Every architectural decision, workflow, component, and requirement must exist here before code is written.

---

# Purpose

AI Company OS is a platform that enables a single person to operate like an entire company by coordinating multiple AI employees through a unified operating system.

The platform is designed around long-term project memory, specialized AI roles, structured workflows, and human approval.

This repository is the single source of truth for the entire project.

---

# Documentation Principles

This documentation follows several mandatory rules.

- Documentation comes before implementation.
- Every requirement must be documented.
- Every architectural decision must have a reason.
- Every component must have a clearly defined responsibility.
- Every workflow must be described before development.
- Every AI role must have a written specification.
- Nothing important should exist only inside conversations.

---

# Documentation Structure

```
docs/

README.md

00-overview/
01-product/
02-architecture/
03-flows/
04-agents/
05-memory/
06-database/
07-api/
08-prompts/
09-security/
10-deployment/
11-roadmap/
12-decisions/
assets/
```

---

# Reading Order

Every contributor should read the documentation in the following order.

1. Project Constitution
2. Vision
3. Product
4. Architecture
5. Workflows
6. AI Organization
7. Memory
8. Database
9. API
10. Deployment

Reading documents in a different order is discouraged.

---

# Documentation Rules

Every markdown document should contain the following metadata.

```text
Title
Version
Status
Owner
Last Updated
Related Documents
```

---

# Naming Convention

All documentation files must use lowercase letters.

Use kebab-case.

Examples

```
project-constitution.md

chief-agent.md

memory-service.md

telegram-workflow.md
```

Do not use spaces.

Do not use uppercase letters.

---

# Diagrams

All diagrams must be written using Mermaid whenever possible.

Examples include:

- Flowcharts
- Sequence diagrams
- State diagrams
- Entity Relationship diagrams
- User journeys

Images should only be used when Mermaid cannot represent the information.

---

# Source of Truth

If documentation conflicts with implementation:

**Documentation is considered correct.**

Implementation must be updated.

---

# Versioning

Documentation evolves continuously.

Breaking architectural changes require updating all related documents.

No implementation should proceed if documentation is outdated.

---

# Goal

The goal is not to build another chatbot.

The goal is to build an operating system that manages AI employees capable of understanding, planning, executing, and continuously improving work.

Every document in this repository contributes to that mission.
