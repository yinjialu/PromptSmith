<!--
Sync Impact Report:
Version change: 1.0.0 (Verified)
Modified principles: None
Added sections: None
Removed sections: None
Templates requiring updates:
- .specify/templates/plan-template.md: ✅ verified
- .specify/templates/spec-template.md: ✅ verified
- .specify/templates/tasks-template.md: ✅ verified
- .specify/templates/agent-file-template.md: ✅ verified
Follow-up TODOs: None

Rationale: Verified that current constitution (v1.0.0) fully matches user requirements (Simple & Usable, Documentation, Modular, Well-Commented, Maintainability) and templates are consistent.
-->

# PromptSmith Constitution

## Core Principles

### I. Externally Simple & Usable
Every feature must be simple and easy to use for end users. The external API should have minimal learning curve, intuitive interfaces, and predictable behavior. Prioritize user experience over implementation convenience. Any complexity should be hidden from users through thoughtful abstractions and defaults.

### II. Comprehensive Documentation
All public APIs, CLI commands, and user-facing features must be thoroughly documented. Documentation should include: clear usage examples, parameter descriptions, error conditions, and integration guides. Keep documentation up-to-date with code changes. Documentation is not an afterthought—it's a core deliverable.

### III. Modular Architecture
Codebase must be organized into clear, well-defined modules with explicit boundaries. Each module should have a single responsibility and minimal dependencies on other modules. Design for testability and reusability. Avoid tight coupling between components. Modules should be independently understandable and replaceable.

### IV. Well-Commented Code
All non-trivial code must be thoroughly commented. Comments should explain the "why" not just the "what". Document complex algorithms, business logic, edge cases, and design decisions. Use clear variable and function names. Code should be self-documenting where possible, but when complexity exists, explain it clearly.

### V. Maintainability
Code must be easy to maintain, extend, and debug. Write code as if the person maintaining it is a violent psychopath who knows where you live. Favor readability over cleverness. Use consistent patterns, eliminate duplication, and make changes localized. Every change should be small, isolated, and safe to make.

## Code Quality Standards

All code must pass automated quality checks including linting, formatting, type checking, and test coverage requirements. Security vulnerabilities must be addressed immediately. Performance should be monitored and optimized for common use cases.

## Development Workflow

All features follow a structured workflow: specification → planning → implementation → testing → documentation → review → integration. Every change requires peer review. Breaking changes must be justified, documented, and accompanied by migration guidance.

## Governance
This constitution supersedes all other development practices. Amendments require team consensus and must demonstrate clear benefit to code quality and developer experience. All pull requests must verify constitution compliance. Simplicity and clarity must be justified before adding complexity.

**Version**: 1.0.0 | **Ratified**: 2025-12-14 | **Last Amended**: 2025-12-14
