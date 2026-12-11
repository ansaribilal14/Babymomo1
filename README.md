# Babymomo (Android build)

An offline-first AI companion for Android, in Kotlin and Jetpack Compose, with an agent layer, a memory graph and a choice of local or remote LLM providers. This is the fuller of the two Kotlin builds and the one built to the plan in `BABYMOMO_MASTER_PLAN.md`.

- `com.babymomo.app`, version 1.0.0, 105 Kotlin files
- Jetpack Compose, Hilt, Room, coroutines
- **Kernel**: `MomoKernel` and `RequestClassifier` decide what each turn is before anything else runs.
- **Agents**: `AgentOrchestrator` with Planner, Researcher, Executor, Critic and Memory agents.
- **Memory**: extractor, embeddings, graph, recaller and promoter - memories are pulled in before a reply and promoted when they keep proving useful.
- **LLM**: `LlmChain` over a local provider, a remote provider and a mock, so the same loop runs offline, against an API, or in a test.
- **MCP** module and an interactive screen parser, so the app can act on what is on screen.
- The same ten screens as the earlier build: chat, heartbeat, interactive, mcp, memory, models, projects, settings, skills, terminal.

## Build

```bash
./gradlew assembleDebug
```

## The plan it was built from

`BABYMOMO_MASTER_PLAN.md` (25 June 2026) is the planning document: vision, decisions, feature tiers, architecture, Room schema, AI integration, package layout. It is a specification, not a description of the current code.

## Where this sits among the three copies

- **[babymomo](https://github.com/ansaribilal14/babymomo)** - the first Android build, 47 Kotlin files, and the only copy of the fifteen `docs/` specifications
- **this repo** - the fuller Android build
- **[hamza140202/babymomo-v2](https://github.com/hamza140202/babymomo-v2)** - the Flutter rewrite, version 2.1.0

## What it does not do

- No tests.
- No releases, no store listing, no signed APK.
- The history is a single import commit, so there is no record of how it got to this state.
- It needs an LLM provider configured before chat does anything.
- No license file, so the default is all rights reserved.
