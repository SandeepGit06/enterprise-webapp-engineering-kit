# Enterprise Web App Engineering Kit

A Claude Code skill and practical playbooks for building web applications with deliberate architecture, security, performance, reliability, and operational readiness.

> This kit guides engineering work; it does not certify an application or guarantee security, uninterrupted availability, or a specific user capacity. A target such as 500,000 users must be translated into measurable traffic, workload, latency, and availability requirements, then validated with representative tests and production operations.

## What is included

- **Enterprise web app skill** (`.claude/skills/enterprise-webapp/SKILL.md`): guides Claude Code from requirements and repository discovery through implementation, validation, and deployment readiness.
- **Architecture playbook** (`docs/architecture-playbook.md`): workload-first capacity planning, architecture evolution, database selection, and failure handling.
- **Production readiness checklist** (`docs/production-readiness.md`): security, performance, resilience, release, observability, and recovery checks.

The skill favors a suitable, well-operated primary data store over adding databases without a concrete workload need. It asks for evidence and flags assumptions rather than promising that a design will never fail.

## Install in Claude Code

Copy `.claude/skills/enterprise-webapp/` into the same path in your application repository. Claude Code should then be able to use the skill when a task involves creating, extending, reviewing, scaling, securing, or preparing a web application for production. You can also mention `enterprise-webapp` explicitly in a prompt.

Example:

```text
Use the enterprise-webapp skill. First inspect this repository, then propose a production architecture for the product requirements. Call out assumptions about peak traffic, data, security, and recovery before implementation.
```

Keep the skill in version control with your app, and tailor its requirements, compliance controls, cloud services, and operational targets to your organization.

## Suggested workflow

1. Define product behavior, data classification, user/tenant boundaries, expected traffic, SLOs, recovery objectives, and constraints.
2. Inspect the existing repository and use its established patterns unless there is a measured reason to change them.
3. Design the smallest architecture that meets the stated requirements; document alternatives and trade-offs.
4. Implement incrementally with tests, secure defaults, migrations, telemetry, and failure handling.
5. Validate with automated checks, load/failure tests, threat review, deployment rehearsal, and operational ownership.

## Reference projects

This kit is independently written and is not an official Anthropic or ECC project. Useful references include [Anthropic's Agent Skills examples](https://github.com/anthropics/skills) and [Everything Claude Code](https://github.com/affaan-m/ECC). Review each upstream project's current license and guidance before reusing its code or content.
