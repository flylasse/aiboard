<!--
Copyright 2025-2026 Simon Martinelli and the AI Unified Process contributors.
Part of the AI Unified Process — https://unifiedprocess.ai
Licensed under the Apache License, Version 2.0. See LICENSE and NOTICE.
-->
<!-- Modified for AIBoard: made independent of any one coding agent. See vendor/aiup-marketplace/README.md. -->

# Project setup

AI Unified Process keeps product and analysis artifacts in a `docs/` directory committed alongside the implementation. The source
layout depends on the selected stack plugin, but the documentation contract stays the same.

## Documentation tree

```text
your-project/
├── docs/
│   ├── vision.md
│   ├── requirements.md
│   ├── glossary.md
│   ├── entity_model.md
│   ├── use_cases.puml
│   ├── processes/
│   │   └── BP-001-*.bpmn
│   ├── use_cases/
│   │   ├── UC-001-*.md
│   │   └── ...
│   ├── test_cases/
│   │   ├── TC-001-*.md
│   │   └── ...
│   ├── open_questions.md
│   ├── user_guide/
│   ├── acceptance/
│   │   └── release-1.4.md
│   ├── release-notes.md
│   └── architecture/
│       ├── stack.md
│       └── decisions/
│           ├── ADR-001-*.md
│           └── ...
└── AGENTS.md
```

`docs/vision.md` is maintained by the team. The other files are initially produced by AI Unified Process skills and then reviewed
like any other project artifact. Commit them so identifiers, decisions, and generated code can be traced together.

With layer plugins, `/stack` records the module layout in `docs/architecture/stack.md`, and
[`aiup-spring-boot`](https://github.com/AI-Unified-Process/marketplace/tree/2d8a7f18ebf51b51b49809879fcfe9b78dcc4a3c/aiup-spring-boot) describes the flat and the hexagonal multi-module layout of a Java project,
[`aiup-dotnet`](https://github.com/AI-Unified-Process/marketplace/tree/2d8a7f18ebf51b51b49809879fcfe9b78dcc4a3c/aiup-dotnet) the vertical slices of a .NET project.

With a combined stack plugin, its README documents the source and test trees:

- [Vaadin and jOOQ](https://github.com/AI-Unified-Process/marketplace/tree/2d8a7f18ebf51b51b49809879fcfe9b78dcc4a3c/aiup-vaadin-jooq) (deprecated)
- [Angular and JPA](https://github.com/AI-Unified-Process/marketplace/tree/2d8a7f18ebf51b51b49809879fcfe9b78dcc4a3c/aiup-angular-jpa) (deprecated)
- [Blazor and .NET](https://github.com/AI-Unified-Process/marketplace/tree/2d8a7f18ebf51b51b49809879fcfe9b78dcc4a3c/aiup-blazor-dotnet) (deprecated)
- [NestJS and Next.js](https://github.com/AI-Unified-Process/marketplace/tree/2d8a7f18ebf51b51b49809879fcfe9b78dcc4a3c/aiup-nestjs-nextjs) (deprecated)

## Product vision

Start with the [vision template](../templates/vision.md). Include the product mission, target users, measurable goals,
scope boundaries, and technical, regulatory, or organizational constraints.

Avoid encoding a complete solution design in the vision. The requirements and entity-model steps should be able to
derive and challenge the design from user goals and constraints.

## Agent instructions

Coding agents read a repository instruction file, `AGENTS.md`. Use it to tell the agent to
read the AI Unified Process artifacts before making product or architecture decisions.

Copy the [AGENTS.md template](../templates/AGENTS.md) to the project root. For a host that reads only a file of its own
name, let that file point to `AGENTS.md` instead of repeating it. Keep the shared instructions stack-neutral; put stack-specific build,
test, and architecture conventions in the project's existing guidance or link to the selected plugin README.

## Maintenance rules

- Review generated documents between workflow steps.
- Keep requirement, use case, and test case identifiers stable after publication.
- Update downstream artifacts when an upstream decision changes.
- Preserve explicit non-goals and constraints; they prevent regenerated code from silently expanding scope.
- Do not treat generated documentation as disposable build output.
