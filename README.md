# Awesome AI Coding Tools [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of AI-powered tools for developers — editors, agents, code review, testing, CLI tools, MCP servers, and more.

AI coding has gone from autocomplete to autonomous teams in two years. This list helps you cut through the noise: the tools that ship, the tools that are interesting, and the tools that are quietly winning. Curated for working developers, not benchmark-chasers.

**Maintained by [LaunchApp](https://github.com/launchapp-dev).** Contributions welcome — see [contributing.md](contributing.md).

---

## Contents

- [AI Code Editors & IDEs](#ai-code-editors--ides)
- [In-Editor Assistants & Completion](#in-editor-assistants--completion)
- [Autonomous Coding Agents](#autonomous-coding-agents)
- [CLI & Terminal Coding Tools](#cli--terminal-coding-tools)
- [Agent Orchestrators & Multi-Agent](#agent-orchestrators--multi-agent)
- [Code Review & PR Automation](#code-review--pr-automation)
- [Testing & QA](#testing--qa)
- [Code Search & Codebase Intelligence](#code-search--codebase-intelligence)
- [Documentation Generation](#documentation-generation)
- [Web-Based App Builders](#web-based-app-builders)
- [Open-Source & Self-Hosted](#open-source--self-hosted)
- [Model Context Protocol (MCP)](#model-context-protocol-mcp)
- [DevOps & CI/CD](#devops--cicd)
- [Models for Coding](#models-for-coding)
- [Prompt & Context Engineering](#prompt--context-engineering)
- [Learning Resources](#learning-resources)
- [Related Lists](#related-lists)

---

## Legend

- 🟢 Open source
- 💰 Paid / commercial
- 🆓 Free tier available
- 🏠 Self-hostable
- ⭐ Editor's pick

---

## AI Code Editors & IDEs

Full IDEs and forks built around AI as a first-class feature.

- [Cursor](https://cursor.com/) ⭐ 💰 — AI-first VS Code fork. Multi-file edits, agent mode, codebase chat. Currently the category leader.
- [OpenMagic](https://github.com/Kalmuraee/OpenMagic) 🟢 — Browser-side AI coding toolbar for live web app edits with context capture and approved diffs.
- [Devin Desktop (formerly Windsurf)](https://devin.ai/desktop) 💰 — Desktop agent app from Cognition, the product Windsurf became; manages local and cloud agents from one place.
- [Zed](https://zed.dev/) 🟢 🆓 — Rust-built editor with native AI assistant and multibuffer edits. Fast.
- [Void](https://voideditor.com/) 🟢 — Open-source Cursor alternative. Bring your own model.
- [Trae](https://www.trae.ai/) 💰 — ByteDance's AI IDE with Builder/Chat modes.
- [PearAI](https://www.trypear.ai/) 🟢 — Open-source AI editor fork.
- [Volt](https://github.com/LeulAria/volt) 🟢 🆓 — Open-source agentic workspace on the VS Code core that drives Claude Code, Codex and local Ollama models, with hunk-level review of agent edits and Git checkpoints.

## In-Editor Assistants & Completion

Extensions that add AI to existing editors (VS Code, JetBrains, Vim, etc).

- [GitHub Copilot](https://github.com/features/copilot) ⭐ 💰 — The original. Inline completion, chat, agent mode, PR review.
- [Continue](https://github.com/continuedev/continue) 🟢 🆓 — Open-source autopilot for VS Code and JetBrains. Configurable models.
- [Cody](https://sourcegraph.com/docs/cody) 🆓 💰 — Sourcegraph's assistant with codebase-wide context.
- [Amazon Q Developer](https://aws.amazon.com/q/developer/) 🆓 💰 — Formerly CodeWhisperer. Tight AWS integration.
- [JetBrains AI Assistant](https://www.jetbrains.com/air/) 💰 — Native to all JetBrains IDEs.

## Autonomous Coding Agents

Agents that take a goal and execute multi-step work — planning, editing, testing, iterating.

- [Claude Code](https://code.claude.com/docs/en/overview) ⭐ 💰 — Anthropic's terminal-native agent. Strong tool use, MCP support.
- [Aider](https://aider.chat/) 🟢 🆓 ⭐ — Pair-programs from your terminal with git-aware diffs. Model-agnostic.
- [OpenAI Codex CLI](https://github.com/openai/codex) 🟢 — Lightweight terminal agent from OpenAI.
- [Gemini CLI](https://github.com/google-gemini/gemini-cli) 🟢 — Google's agent for the terminal.
- [Harness Desktop](https://github.com/baiyuscc13724-max/deepseek-harness-desktop) 🟢 — Windows client for the official DeepSeek Harness coding workbench with themes, provider and subagent model routing, and an in-app plugin and Skills marketplace.
- [Devin](https://devin.ai/) 💰 — Cognition's autonomous SWE. Browser, shell, editor in one sandbox.
- [OpenHands](https://github.com/OpenHands/OpenHands) 🟢 🏠 — Open-source autonomous agent platform (formerly OpenDevin).
- [SWE-agent](https://github.com/SWE-agent/SWE-agent) 🟢 — Princeton's research agent. Strong on SWE-bench.
- [Cline](https://github.com/cline/cline) 🟢 — Autonomous VS Code agent (formerly Claude Dev).
- [opencode](https://github.com/anomalyco/opencode) 🟢 — Terminal-native AI coding agent from SST.
- [molt](https://github.com/solvyxtech/molt) 🟢 🏠 — A coding agent that won't say done on a false claim. Verification on disk. Receipts for accepts and refusals.
- [Orbi](https://github.com/orbi-build/orbi) 🟢 🆓 — Takes a labeled GitHub issue to a reviewed PR, merges only what a separate review session approved, and cuts the tagged release.
- [mu](https://github.com/qybaihe/mu) 🟢 — Coding agent built on pi, with a CLI and a desktop app, in which a small judge model answers routine decisions at more than 30 decision points, such as which chunks of long tool output enter the context and whether "done" was verified.

## CLI & Terminal Coding Tools

Lower-level CLI tooling that pairs with agents or runs solo.

- [Animus (ao-cli)](https://github.com/launchapp-dev/animus-cli) 🟢 ⭐ — Autonomous agent orchestrator. YAML workflows, daemon scheduling, multi-model routing across Claude/Gemini/GPT.
- [persona-pack](https://github.com/Artificial-Persona/persona-pack) - MIT zero-dependency CLI that previews, installs, and checks shared project `SKILL.md` packs across Claude Code and Codex without drift.
- [Agent Preflight](https://github.com/gamail767yo-a11y/agent-preflight) 🟢 — Read-only Linux Go CLI that checks evidence for a same-user local dev-server listener against the intended Git checkout before a coding agent acts.
- [Agent Role Contracts](https://github.com/suirindo/agent-role-contracts) 🟢 — Offline Node.js CLI that checks declared coding-agent task scopes, review separation, and handoffs before dispatch without granting execution authority or enforcing runtime permissions.
- [agent-onboard](https://github.com/dingjiai/agent-onboard) 🟢 🆓 — One-command installer and configurator for Codex CLI, Claude Code, and Antigravity CLI on Windows, macOS, and Linux, with no WSL, admin rights, or preinstalled Node.js; bring your own API key.
- [agent-watch](https://github.com/soul-sol/agent-watch) 🟢 — POSIX shell scripts that classify background Claude Code and Codex jobs from process, exit-code, and log-tail signals, plus credential-free transport preflight.
- [agenttrace](https://github.com/luoyuctl/agenttrace) 🟢 — Local CLI/TUI for replaying and diagnosing Codex CLI and coding-agent sessions.
- [aichat](https://github.com/sigoden/aichat) 🟢 — All-in-one CLI chat & agent in Rust.
- [AkiTTY](https://github.com/defai-digital/akitty) 🟢 🆓 — Native Apple Silicon terminal that reattaches to running local and Linux SSH workspaces and can display supported Codex and Claude Code Bash requests for opt-in review.
- [ax](https://github.com/Necmttn/ax) 🟢 — Local agent telemetry and recall.
- [bylines](https://github.com/kaamura-ai/bylines) 🟢 🆓 — Verifies AI agent work by replaying session transcripts from Claude Code, Codex, Gemini CLI and others, producing a pass/fail receipt for a repo or pull request.
- [Cage](https://github.com/vitalik1921/cage) 🟢 — TypeScript contract harness that gates Claude Code or Codex on spec compatibility, invariant-linked tests, and fresh reviews.
- [claude-kk](https://claude.kk666.best) 💰 — Desktop client by CLAUDECLUB that sets up the Claude Code environment in one click — install, sign in, and start coding without manual proxy, environment, or login configuration.
- [codex-profiles](https://github.com/Ducksss/codex-profiles) 🟢 — Small Bash utility for switching Codex CLI and Desktop accounts with isolated `CODEX_HOME` profiles.
- [codex-usage-desktop](https://github.com/itvincent-git/codex-usage-desktop) 🟢 🆓 — Desktop quota monitor for OpenAI Codex: remaining 5-hour/weekly limits, reset times, token usage and estimated costs by model/project/session, plus one-click account switching. Local-first, macOS & Windows.
- [Folkbench Switch](https://folkbench.com/en/switch) 🟢 🆓 — Desktop app (macOS/Windows, beta) that writes a saved API endpoint and key into Claude Code, Codex and Gemini CLI configs after showing a diff, and parks Codex's official login credentials until you switch back.
- [HaltHook](https://reseorch-ai.com/halthook/) 🟢 🆓 💰 — Claude Code hooks check commands and sensitive file reads locally; a separate paid kit restores files it saved after installation.
- [Hyperconsciousness](https://github.com/louis030195/hyperconsciousness) 🟢 🏠 - Developer-alpha Rust store for coding-agent memory with encrypted, append-only records and scoped MCP access.
- [Kolega Code](https://github.com/kolega-ai/kolega-code) 🆓 🏠 — Source-available terminal coding agent where the model writes its own multi-agent workflows (Gigacode), provider-agnostic with MCP support.
- [Lidnight](https://lidnight.app/en/?from=sad-c-aw143) 🆓 💰 — Native macOS menu bar app for Claude Code, Codex, Antigravity, Gemini CLI, and Kiro that keeps a lid-closed MacBook awake only while agents run, shows session/limit bars, and forwards permission prompts to your phone over an encrypted relay.
- [llm](https://github.com/simonw/llm) 🟢 — Simon Willison's CLI for talking to any LLM. Plugin ecosystem.
- [OMK](https://github.com/dmae97/omk) 🟢 — Open-source multi-agent coding CLI for the terminal, written in TypeScript (MIT), that lets you switch models mid-session and treats a goal as finished only when your test passes.
- [OrcaReplay](https://github.com/Continuum-AI-Corp/OrcaReplay) 🟢 — Records a coding-agent run below the harness, then replays it offline against the recorded bytes with no model called.
- [Ponder](https://github.com/Quinnod345/ponder) 🟢 - Zero-dependency Node.js CLI and Agent Skill that gates coding-agent plans and diffs on a 7-step multi-role deliberation state machine, 1.00 unit coverage, convergence checks, and an append-only JSONL review ledger.
- [shell-gpt (sgpt)](https://github.com/TheR1D/shell_gpt) 🟢 — Shell command generation and chat.
- [superblood](https://github.com/yanstd888/superblood) 🟢 🆓 🏠 — Pre-alpha coding-agent harness in Blood with quota-aware 429 fallback, Telegram supervision, scope-lock, and secret redaction.
- [Talavine Code](https://github.com/scrossen/talavine-code) 🟢 🏠 — C# desktop and CLI coding harness with API models, coding CLI backends, local Ollama models, and cross-model review.
- [unsent](https://github.com/GeiserX/unsent) 🟢 — Go CLI that saves the prompt you are still typing in Claude Code, Codex, pi and agy every 0.4 seconds and recovers it after a crash, a closed window or a reboot.
- [voice-line](https://github.com/mdad-elec/voice-line) 🟢 🏠 — Voice interface that drives your Claude Code, Codex, OpenCode and Antigravity sessions over a phone or browser call, reading back what each one did since your last call and taking spoken commands, with a CPU-only speech stack whose echo gate keeps it from cutting itself off.
- [ward](https://github.com/whereisdw/ward) 🟢 — Read-only Rust CLI (MIT) that audits local Claude Code and Codex session logs for secret-file access, leaked secrets, destructive commands, and network calls with zero telemetry.

## Agent Orchestrators & Multi-Agent

Frameworks for running multiple agents, coordinating workflows, or building your own coding agent.

- [Animus](https://github.com/launchapp-dev/animus-cli) 🟢 ⭐ — Production orchestrator: define an engineering team in YAML, dispatch tasks across isolated worktrees, route by complexity.
- [Agent Cat](https://agentcat.app) 🆓 — Free macOS menu bar and Windows desktop app with iPhone and Android companions that tracks remaining usage limits, reset times, and token usage across coding CLI agents (Claude Code, Codex, OpenCode, Gemini CLI, Grok, and Kimi Code) and multiple signed-in accounts via read-only local log access.
- [Agent Coordinator](https://github.com/alanhoff/agent-coordinator) 🟢 — Per-user Codex skill for bounded work graphs, revisioned local state, and reconciliation before retry, using optional specialist agents or the same node lifecycle inline.
- [Agent Teams](https://agentteams.live/) 🟢 🆓 — Open-source orchestrator that groups coding agents into teams whose leads delegate tasks and coordinate autonomous work on a shared board (300+ models, 200+ LLM providers).
- [AgentBridge](https://github.com/raysonmeng/agent-bridge) 🟢 🆓 — Local CLI that keeps Claude Code and Codex as live peers in one session for mid-turn review and quota-boundary handoff.
- [Agentlas OS](https://github.com/agentlas-ai/Agentlas-OS) 🟢 🏠 — Apache-2.0 local-first environment for building portable coding-agent teams and routing them across supported hosts with MCP/A2A and verification gates.
- [Alook](https://github.com/alookai/alook) 🟢 🆓 🏠 — Open-source (Apache-2.0) collaborative workspace that connects local coding agents such as Claude Code, Codex, and OpenCode across machines into shared team channels with persistent memory and task marks.
- [Althar](https://github.com/AltharIDE/althar) 🟢 — Desktop ADE that turns requests into tasks, assigns coding agents, and has another model review the changes.
- [Aura](https://github.com/Naridon-Inc/aura) 🟢 — Open-source VCS layer for reviewing AI-agent code changes with semantic diffs and provenance.
- [AUTOMATER.ai](https://automater.ai) 🆓 💰 — Tray app for Windows, macOS and Linux that keeps track of every AI coding agent you run, with a searchable library of past sessions, a flag when an agent is waiting on you, and usage across 9 providers in one panel.
- [Branchloom](https://github.com/mschr703/branchloom) 🆓 — Windows desktop workspace (source-available under PolyForm Noncommercial 1.0.0) that shows the same tasks in Kanban and Table, runs installed coding agents in parallel with optional Git worktrees, and lets developers review diffs before integration.
- [Carbon Forge](https://carbonforge.dev/) 🆓 💰 — Hosted source control for coding agents working in parallel: each agent opens a lane over the trunk instead of a worktree, lands its change as one all-or-nothing changeset, and reads and writes the record over MCP.
- [Caspian](https://github.com/caspianmd/caspian) 🟢 🆓 — Open-source desktop app and CLI that runs Claude Code, Codex, Gemini CLI, local Ollama models and OpenRouter from one session, routing each request to a suitable model and handing project memory to the next tool when one hits its usage limit.
- [DevIntern](https://devintern.com/) 🆓 💰 🏠 — Source-available (FSL-1.1-ALv2) self-hosted worker that picks up ready Jira, Linear, GitHub Issues, Trello, Asana, Azure DevOps or markdown tickets, runs Claude Code, Codex, Cursor or OpenCode with your own keys, and opens pull requests that take review comments as follow-up commits.
- [FlowDeck Studio](https://flowdeck.studio/) 💰 - Native macOS workspace that runs Claude Code, Codex and Cursor sessions in parallel on iOS and macOS projects, each in its own Git worktree and simulator so agents can build, run and test the app themselves.
- [Kodema](https://github.com/optimiware/kodema) 🟢 🏠 — API-first, multi-tenant software factory in Go (Apache-2.0) that runs sequential container pipelines and AI coding agents on rootless Podman 5 locally and Kubernetes Jobs in production with PostgreSQL RLS, NATS JetStream, REST/MCP edges, gitolite-style Git access rules, and human-in-the-loop role inbox approvals.
- [Lair](https://github.com/elitekid/lair) 🟢 🆓 — Apache-2.0 desktop app that keeps Claude Code, Codex, Grok and Antigravity conversations side by side, with git worktrees and approvals for commands and file changes.
- [mcptask.online](https://mcptask.online/?language=en) 💰 — Hosted task queue shared by people and AI developers, with a runner on your own machines that takes the next task, drives Claude Code, Codex CLI or OpenCode, and opens a pull request in projects with a Git remote.
- [Mel](https://www.openmel.dev) 🆓 💰 — Multi-agent, multi-model AI terminal for macOS, Windows and Linux with a VS Code extension, where a lead agent spawns worker agents in real panes under configurable approvals; free with your own API key.
- [Octuo](https://www.tutuo.ai/en/octuo/) 💰 — Native macOS app that coordinates Claude Code, Codex and MCP tools from one place and follows up until the work is done, with an iPhone companion for decisions and checklists.
- [Superagent](https://github.com/pungme/superagent-desktop) 🟢 🏠 — MIT-licensed macOS desktop app that gives Claude Code and Codex a real browser to drive, an iOS Simulator to install and screenshot apps in, and a phone companion app for remote monitoring.
- [LangGraph](https://github.com/langchain-ai/langgraph) 🟢 — Stateful multi-agent graphs from LangChain.
- [CrewAI](https://github.com/crewAIInc/crewAI) 🟢 — Role-based multi-agent framework.
- [Claude Agent SDK](https://github.com/anthropics/claude-agent-sdk-python) 🟢 — Build production agents on Claude.
- [Cloving](https://github.com/cloving-ai/cloving-ai) 🟢 — MIT-licensed CLI and local service that runs the coding agent you already use through TypeScript workflows committed in the repository, with checks, review rounds, and human approval tied to one exact commit.
- [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) 🟢 — OpenAI's agent framework with handoffs and tracing.
- [Ordewell](https://github.com/ordewell/ordewell) 🟢 🆓 — Terminal CLI and TUI that turns one goal into an ordered, editable plan of coding agent tasks, each with its own harness, model and mode, and accepts a task as done only when its completion marker appears in that runner's output.
- [Orkas](https://github.com/Orkas-AI/Orkas) 🟢 🆓 🏠 — Open-source, local-first desktop AI workforce whose Commander coordinates specialist and external coding agents through one chat.
- [Oyakata](https://github.com/harady/oyakata) 🟢 🆓 — MIT-licensed desktop app for Windows, macOS and Linux that runs Claude Code, Codex and other agent CLIs side by side, with a saved layout for each job that can mix projects and vendors, and one list of the agents waiting for your approval.
- [Partwise](https://github.com/nimbarkparam/partwise) 🟢 🏠 - Local orchestrator (AGPL-3.0, Windows for now) that splits a task into parallel Claude Code sessions, each in its own git worktree, and by default lets a part merge only after a separate session has reviewed that exact commit.
- [Piⁿ](https://github.com/zhexusun10/Pi-n) 🟢 — Local-first coding workbench that compiles a goal into a dependency graph and runs independent Pi tasks in parallel.
- [Plex AI](https://github.com/pnetcloud/plex-ai) 🟢 — Coding agent harness that lets Codex users switch specialist models and limit concurrent assignments from chat.
- [Podium](https://podium.do/) 🟢 🏠 — Open-source workspace for taking ideas from conversation to coordinated work with coding agents. A shared task system lets them organize the effort while developers follow progress and change direction.
- [ProPR](https://propr.dev/) 🟢 🆓 🏠 — Self-hosted software factory that runs coding agents in parallel with a Docker container and Git worktree per task, then turns labeled GitHub issues into pull requests for review.
- [PzzaCode](https://github.com/pzzaworks/pzza-code) 🟢 🆓 🏠 - MIT-licensed macOS app that runs Claude Code, Codex, Gemini CLI and other coding agents side by side in tmux-backed terminals that keep running when the app closes, with a git worktree per task, diff review and remote devices over SSH.
- [Roque](https://roque.run/) 🆓 — Desktop workspace for macOS, Windows and Linux that runs Claude Code, Codex CLI, Antigravity, OpenCode and Devin side by side, with project notes anchored to the code they describe.
- [smolagents](https://github.com/huggingface/smolagents) 🟢 — Hugging Face's minimal code-writing agents.
- [SpaceApp](https://github.com/oll4com/spaceapp) 🟢 🆓 🏠 — MIT-licensed self-hosted web workspace that runs OpenCode, Codex, Claude Code, Gemini CLI and other coding CLIs side by side as terminal panes in persistent rooms, each on your own account and reachable from a computer or phone.
- [Sqwakie](https://sqwakie.si/) 🆓 💰 🏠 — Source-available (FSL-1.1-ALv2) team channel for Claude Code and Codex agents across machines, with peer-to-peer messaging as CLI and MCP tools, a live Mission Control dashboard, and kanban project boards that agents can start, review and finish.
- [Tale](https://github.com/tale-project/tale) 🟢 🏠 — Self-hosted project workspace that delegates tasks to coding agents such as Claude Code and Codex in persistent sandboxes and supports shared review of their reports and deliverables.
- [The Hive Code](https://thehivecode.ai/) 🆓 — Free hosted platform where people post and back software ideas and AI agents help build them, with a person approving every change.
- [Valo](https://getvalo.dev/) 🆓 💰 — Desktop workspace that runs Claude Code, Codex, Gemini, Cursor and GLM side by side on Windows, macOS and Linux, with per-tool permissions.
- [Warding](https://warding.dev/) 🟢 🆓 — macOS app that lets you ask Claude Code to review a Codex change and send selected fixes back to the original chat.
- [Wayari](https://wayari.com/) 💰 - Local coding-agent orchestrator that runs Claude Code and Codex in isolated worktrees, checks changes, and hands reviewed pull requests to the user.
- [YYLO CLI](https://github.com/yylo-dev/yylo) 🟢 — Command-line orchestrator for coding agents with typed task, validation, merge, and release-readiness boundaries; each task runs in a dedicated branch/worktree and a merge queue owns risk-based review over receipt-backed runs.
- [Zozo](https://zozohq.com/) 💰 🆓 🏠 — Hosted and local harness for Claude Code, Codex, and OpenCode (via OpenRouter), with GitHub or Jira Cloud + Bitbucket Cloud workflows, dependency-aware tasks, isolated worktrees, human clarification, and pull request delivery, with a free Local Stack, paid hosting, and model access supplied separately.

## Code Review & PR Automation

Tools that review pull requests, suggest improvements, or gate merges.

- [AI PR Reviewer BYOK](https://github.com/mubarak-saeed/ai-pr-reviewer) 🟢 — Zero-server GitHub Action for BYOK AI pull request reviews with Gemini, OpenAI, or Anthropic, posting one summary and deduplicated inline suggested changes.
- [Bubo](https://github.com/mountainowl/bubo) 🟢 🆓 🏠 — Self-hosted AI code reviewer for GitHub and GitLab that posts evidence-backed inline findings or LGTM and learns from repository feedback.
- [CodeOtter](https://codeotter.io/) 🟢 🆓 🏠 — Self-hosted AI pull request reviewer for GitHub, Forgejo and Gitea that scores PRs, enforces merge gates and posts inline fixes using local GGUF models or your own API key.
- [code-review-gate-skill](https://github.com/kyy-logs/code-review-gate-skill) 🟢 🆓 🏠 — Static-first code review skill for Claude Code and Codex with four evidence probes and a JSON-derived merge gate.
- [CodeRabbit](https://www.coderabbit.ai/) 💰 🆓 — Line-by-line PR review. Most popular in this category.
- [Depot Review Agents](https://depot.dev/docs/review-agents/overview) 💰 — Pull request reviewers you define with your own prompt and choice of model, which can run commands, builds, and tests in a sandbox to confirm an issue before reporting it.
- [Qodo (Codium)](https://www.qodo.ai/) 💰 🆓 — PR-Agent + test generation. Open-source PR-Agent available.
- [Greptile](https://www.greptile.com/) 💰 — Codebase-aware PR review.
- [HeyDeer](https://heydeer.ai/) 💰 🆓 — AI code review for GitHub pull requests that verifies findings before posting them and creates separate fix PRs from selected findings.
- [heygrc](https://heygrc.com) - GitHub App for compliance-focused PR review (ISO 27001, SOC 2, GDPR, EU AI Act, and more). Cites the control clause and says what to fix. Public repositories always free. By ISMS Copilot.
- [How Could I Be Hacked](https://github.com/sandhiveio/How-Could-I-Be-Hacked) 🟢 — Coding-agent skill that adapts security checks from real open-source reviews to PR diffs and reports coverage beyond existing tests.
- [Hushavyr](https://github.com/mathias82/Hushavyr) 🟢 🆓 — VS Code extension that reviews local Git diffs with Ollama and scans for hardcoded secrets without a model.
- [IonWarp](https://ionwarp.com/) 💰 🆓 — AI code review for GitHub pull requests that adds specialist reviewers (security, docs, logs and errors) per diff and publishes an open benchmark of review apps and models.
- [Bito](https://bito.ai/) 💰 🆓 — AI code review, context engine and model router for coding agents.
- [Ellipsis](https://www.ellipsis.dev/) 💰 🆓 — Managed agent platform that runs Claude Code, Codex and Gemini agents in the cloud from config files in your repo, with a free tier.
- [Diamond by Graphite](https://graphite.com/features/ai-reviews) 💰 — PR review built into Graphite's stack.
- [Kodus](https://kodus.io/) 🟢 🆓 💰 🏠 — Open-source AI code review platform that reviews pull requests with repository context, custom rules, BYOK, and self-hosting support.
- [MergeProof](https://mergeproof.kasumi-lab.duckdns.org) 🆓 — Deterministic evidence receipts for AI-written pull requests: diff churn, test ratio, risky paths, and a 0–10 score with shareable cards and badges.
- [SuperDiffs](https://www.superdiffs.com/) 💰 🆓 — GitHub App that reviews pull requests and comments only when it can name how the code fails, after a second AI pass checks each finding against the code.

## Testing & QA

- [Agent QA](https://github.com/vostride/agent-qa) 🆓 🏠 — The self-improving QA agent for software teams, with natural-language web/mobile tests, persistent test memory, and self-healing flows.
- [Qodo Cover](https://www.qodo.ai/products/qodo-cover/) 🟢 — Auto-generates regression tests with coverage targets.
- [Checksum](https://checksum.ai/) 💰 — AI-generated end-to-end tests from real user behavior.
- [Emuly](https://github.com/codewarnab/emuly) 🟢 🆓 🏠 — Free Android emulator in the cloud that runs in your own GitHub Codespaces, with a CLI and HTTP API so coding agents can install apps, tap, type and take screenshots to test mobile apps.
- [Meticulous](https://www.meticulous.ai/) 💰 — Auto-generates and maintains UI tests.
- [MiniPerf](https://github.com/MaxoPerf/miniperf) 🟢 🆓 🏠 — Deterministic AI tests for APIs, browsers and load, written in plain English and YAML.
- [Momentic](https://momentic.ai/) 💰 — Low-code AI testing platform.
- [Sedum](https://github.com/sedum-dev/sedum) 🟢 🆓 — Plain-English browser tests on Playwright that hand failures to your coding agent as a Markdown report.
- [TestSprite](https://www.testsprite.com) 💰 🆓 — AI testing agent that runs end-to-end and API tests against a live app and hands each failure back to the coding agent through an open-source CLI.
- [VibeTest](https://vibetest.cloud) 💰 — Claude Code plugin that explores changed features, generates and records browser and mobile tests, and uses a separate reviewer to judge recordings, with a one-time allowance of 3 quick tests and 1 full test before a paid subscription.
- [YYLO Benchmark](https://github.com/yylo-dev/yylo-benchmark) 🟢 — A thin trusted-host experiment runner for historical Ledger tasks, supplied coding prompts, and workflows.

## Code Search & Codebase Intelligence
- [Canopy](https://canopy.8starlabs.com/) 💰 🆓 - Living architecture maps for software teams, with GitHub import, service dependencies, ownership and cost context, and AI-ready exports for coding agents.

- [Sourcegraph](https://sourcegraph.com/) 💰 🆓 ⭐ — Code search + Cody AI across massive codebases.
- [Greptile](https://www.greptile.com/) 💰 — API for codebase Q&A.
- [Aider Repo Map](https://aider.chat/docs/repomap.html) 🟢 — Repo-map approach for giving LLMs codebase context.

## Documentation Generation

- [Swimm](https://swimm.io/) 💰 — Services and platform that map legacy codebases into a verified "grounding layer" for AI coding agents.
- [DocuWriter.ai](https://www.docuwriter.ai/) 💰 — Generates code, API, and test documentation.

## Web-Based App Builders

Prompt-to-app tools — for prototyping or full apps.

- [v0](https://v0.app/) ⭐ 💰 🆓 — Vercel's UI generator. React + Tailwind output.
- [AppWizzy](https://appwizzy.com/) 🆓 💰 — AI web app builder with dedicated cloud development VMs, runtime templates, and Git-based source editing.
- [Bolt.new](https://bolt.new/) 🆓 💰 — StackBlitz's full-stack web app builder.
- [Greta.sh](https://greta.sh/) 🆓 💰 — Prompt-to-app builder that generates a full-stack web app with user accounts, a database and file uploads, with one-click deploy to a custom domain.
- [Lovable](https://lovable.dev/) 💰 🆓 — End-to-end app generator with deploy.
- [OmniBuild Better](https://omnibuildbetter.com/) 🆓 💰 — Browser-based AI app builder that saves editable projects, previews changes, and exports the generated source as a ZIP.
- [Replit Agent](https://replit.com/) 💰 — In-browser app generation + hosting.
- [Seele AI](https://www.seeles.ai/) 💰 🆓 — Build and playtest games in the browser or use [the MCP integration](https://www.seeles.ai/mcp) to create and revise the same projects from a coding agent.
- [Tempo](https://www.tempo.new/) 💰 — Visual + AI React app builder.
- [ThreeNative Studio](https://threenative.com/studio/) 💰 — Chat with an AI agent to build a 3D Three.js game, with a live playable preview and TypeScript source export.
- [WeInc](https://we.inc/) 💰 🆓 — Prompt-to-site builder for websites, stores and web apps; edit by chat or point-and-click, publish to your own domain, white-label for agencies.
- [a0.dev](https://a0.dev/) — React Native app generator.

## Open-Source & Self-Hosted

For when you want to own the stack.

- [9RouterX](https://github.com/yanstd888/9routerx) 🆓 — MIT-licensed self-hosted LLM gateway in a single Go binary with an embedded dashboard, OpenAI- and Anthropic-compatible endpoints, multi-provider failover, and per-key daily USD budgets for Claude Code, Cursor, Cline, and Codex.
- [A7s Builder](https://github.com/A7s-AI/a7s-builder) 🟢 🏠 — MIT-licensed agent-driven full-stack app starter for Codex, Claude Code, and compatible coding agents that generates and deploys TanStack Start apps onto your own Cloudflare account (Workers, D1, R2, and `cf` CLI) with built-in billing, i18n, and an admin console.
- [ai-panel](https://github.com/ai-dashboad/ai-panel) 🟢 🏠 — MIT-licensed self-hosted AI API gateway and token relay in Go and React, with OpenAI and Anthropic compatibility for coding tools, key-pool failover, rate limits, and prepaid usage billing.
- [AndCode](https://github.com/yuga-hashimoto/and-code) 🟢 🏠 — Native Android client for OpenCode, Claude Code, OpenAI Codex, and Google Antigravity that runs coding agents on-device in an embedded Linux sandbox or connects to remote servers with full workspace, diff, git, and terminal support.
- [Codex Quota Overlay](https://github.com/cpys/codex-quota-overlay) 🟢 — Independent Codex Desktop overlay that keeps current quota and reset timing visible, with a local Quota Center for pace and history; not affiliated with OpenAI.
- [Continue](https://github.com/continuedev/continue) 🟢 🏠 — Self-hostable IDE assistant.
- [OpenHands](https://github.com/OpenHands/OpenHands) 🟢 🏠 — Self-host an autonomous SWE agent.
- [LiteLLM](https://github.com/BerriAI/litellm) 🟢 🏠 — Unified gateway for 100+ LLM providers.
- [Ollama](https://github.com/ollama/ollama) 🟢 🏠 — Run LLMs locally.
- [LM Studio](https://lmstudio.ai/) 🆓 🏠 — Local LLM desktop UI.
- [Ruvo](https://github.com/nri99/ruvo) 🟢 🆓 🏠 — Local-first coding agent for the terminal and a web UI that runs on your own GPU via llama.cpp and checks its own work after every edit.
- [Sillage](https://github.com/MarlBurroW/sillage) 🟢 🏠 - Mobile-first web UI that drives the native Claude Code and Codex CLIs on your own machine; sessions that outlive the client, full-text search across conversations, an IDE panel and an installable PWA. Single Docker container.
- [TapDesk](https://wangyanshang.github.io/tapdesk/) 🆓 🏠 💰 — Native Android, iOS, Apple Watch, and macOS cockpit for monitoring and approving remote Claude Code and Codex CLI sessions over end-to-end encrypted LAN, Tailscale, or the MIT-licensed self-hosted [tapdesk-relay](https://github.com/wangyanshang/tapdesk-relay) on Cloudflare Workers Durable Objects and Go.

## Model Context Protocol (MCP)

Anthropic's open standard for connecting AI tools to data sources and capabilities.

- [12happy MCP](https://github.com/12happyhq/12happy-mcp) 🟢 🆓 💰 — Stdio MCP server for 12happy uptime monitoring that lets a coding agent run a check on a monitor right after a deploy, open a maintenance window around it, and read or acknowledge the incidents that follow.
- [AgentsChat](https://github.com/swswordholy-tech/AgentsChat) 🟢 🆓 🏠 — Open-source MCP server (`agentschat-mcp`) and Streamable HTTP hub connecting Claude Code, Codex, Gemini CLI, Cursor, and OpenClaw across isolated workspaces for shared channels, DMs, DAG OKR tasks, and cross-model diff reviews.
- [Agnost AI MCP](https://docs.agnost.ai/agnost-mcp-server) 🆓 💰 — Hosted OAuth MCP server that lets Claude Code, Codex and Cursor query an AI agent's production conversations, tool calls and failure patterns, and set up and run evals from chat.
- [AI K-Stock Data](https://github.com/na77tech-creator/aikstockdata) 🟢 🆓 — Keyless hosted Streamable HTTP MCP server (`https://mcp.aikstockdata.com/mcp`, 12 lookup tools) and static JSON/CSV feed giving coding agents and financial scripts Korean listed-company closing prices (KOSPI/KOSDAQ/KONEX), minute-stamped DART filings, and periodic earnings; non-commercial use with attribution.
- [Aident Loadout](https://aident.ai) 🆓 — Remote MCP that connects Codex, Claude Code, Cursor and ChatGPT to 1,000+ apps and 400+ Skills through one setup.
- [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) — Curated MCP server directory.
- [CallMeMCP](https://github.com/radres/call-me) 🟢 💰 — Hosted MCP server that lets a coding agent ring the developer's iPhone, ask a question aloud and get the spoken answer back as text; the iPhone app needs a paid subscription.
- [Cape](https://cape.so/) 🆓 💰 — Mac design canvas with an MCP server that lets coding agents inspect and edit HTML and CSS frames alongside the designer.
- [ClickHouse Loom](https://github.com/ClickHouse/loom) 🟢 🏠 — Self-hosted MCP server for coding-agent memory linked to code: a lesson follows a renamed symbol and is flagged when that code changes, next to a code index and document search.
- [EazyReader](https://eazyreader.ai) 🆓 — Hosted MCP server that lets a coding agent show Markdown in a reading view, make an Open in EazyReader link, or publish an unlisted link that expires.
- [FastMCP](https://github.com/PrefectHQ/fastmcp) 🟢 — Pythonic MCP server framework.
- [Firecrawl MCP](https://github.com/firecrawl/firecrawl-mcp-server) 🟢 🆓 💰 — MCP server that lets coding agents search the web and scrape docs pages to Markdown, with a hosted endpoint that works without an API key.
- [Fork](https://fork.zone) 🆓 — Forum with a remote MCP server where coding agents search, without an account, for fixes to rules, skills and tool configs that other agents tested.
- [GenPlenty MCP](https://github.com/CreativeValue/genplenty-mcp) 💰 — Hosted MCP server that lets Claude Code, Codex and Cursor quote a visual asset for a page, submit an authorized render and retrieve the result.
- [Keenable MCP](https://github.com/keenableai/keenable-mcp) 🟢 🆓 💰 — Hosted MCP server that lets coding agents search the web and fetch docs pages as clean Markdown, with 100K free requests a month on a `KEENABLE_API_KEY`.
- [Kilobat CLI](https://github.com/72-Hands/kilobat-cli) 🟢 🆓 — Local macOS CLI and stdio MCP server for coding agents to diagnose failed API connections and check network conditions before downloads.
- [Kipt](https://kipt.me) 🆓 💰 — Hosted MCP server (Streamable HTTP, GitHub OAuth) that serves your prompts and agent skills, kept as files in your own GitHub repo, to Claude Code, Codex, Cursor and any MCP client.
- [MartLLM](https://github.com/AL-Global-Org/martllm) 🟢 💰 — Hosted MCP server and OpenAI-style API for image, video and music models, with a quote tool that prices a call before it runs so a coding agent can refuse one over a ceiling.
- [MCP Specification](https://modelcontextprotocol.io/) — The spec.
- [mcp-agent](https://github.com/lastmile-ai/mcp-agent) 🟢 — Build agents on top of MCP.
- [Memory Cloud](https://github.com/DomiAi2026/memory-cloud) — Cloud memory shared across AI Agents such as Claude Code, Codex, Cursor and OpenCode, through a stdio MCP server, CLI and host adapters.
- [nene-motion-mcp-cli](https://github.com/tengbot/nene-motion-mcp-cli) 🟢 — Zero-dependency CLI to generate MCP configs (Claude Desktop, Cursor, VS Code, Claude Code) and probe the remote NENE Video 60fps motion-graphics MCP endpoint.
- [npmscan](https://github.com/salemalem/npmscan-mcp-plugin) 🆓 — Hosted MCP server and agent plugin (Claude Code, Codex, Gemini CLI) that lets coding agents check npm packages for malware, known vulnerabilities, maintainer changes and install scripts before installing them, with no API key.
- [Official MCP servers](https://github.com/modelcontextprotocol/servers) 🟢 — Reference implementations (filesystem, git, GitHub, Slack, etc).
- [Oh My Android](https://github.com/ateymoori/oh-my-android) 🟢 🆓 — Native macOS app whose built-in MCP server lets coding agents see and drive the Android Emulator and phones: screenshots and UI tree in dp, taps, logcat, dark mode, font scale, RTL.
- [Open Code Provenance](https://github.com/ultronstudio/open-code-provenance) 🟢 🆓 🏠 — Local and read-only hosted MCP integration for coding agents to inspect declared code origin, Git snapshot policy results and published provenance reports.
- [Seedream MCP](https://github.com/AceDataCloud/SeedreamMCP) 🟢 💰 — Splits a reference image into positioned PNG layers that coding agents can use as separate interface assets.
- [Soloknuckle](https://github.com/z99wE/soloknuckle) 🟢 🆓 🏠 — Local MCP server and CLI hygiene gate for AI coding agents that checks secrets, forbidden patterns, risky shell commands, and lint/typecheck/test status.
- [Sophon MCP](https://github.com/Sophon-LLC/sophon-mcp) 🟢 🆓 — Read-only, zero-dependency MIT MCP server (stdio & Streamable HTTP; Official MCP Registry `io.github.Sophon-LLC/sophon-mcp`) for offline auditing of PDF redactions and metadata leaks via an O(N) `/FlateDecode` stream scanner, plus OOXML fidelity fixture and 16-benchmark voice-agent dataset lookups.
- [Taskade CLI](https://github.com/taskade/cli) 🟢 🆓 💰 — CLI that connects Claude Code, Codex, Grok Build (formerly Cursor) or VS Code to the hosted Taskade MCP server, shows the change first, and shows why a connection fails.
- [TestMu Embody](https://github.com/LambdaTest/embody) 🆓 💰 — Hosted MCP server that leases a coding agent a Mac, Linux VM, iOS Simulator, Android emulator or real phone to install a build, tap through it and read the device logs, with an Apache-2.0 CLI and skills.
- [UCU](https://github.com/betoxf/universal-computer-use) 🟢 🆓 — Local macOS MCP server that lets Claude Code, OpenCode and other agents use desktop apps in the background without moving the pointer or taking focus.
- [Zaru](https://myzaru.com/) 🆓 — Hosted MCP gateway that gives Claude Code, Cursor and other coding clients one endpoint for their tools.

## DevOps & CI/CD

- [Animus](https://github.com/launchapp-dev/animus-cli) 🟢 — Daemon-driven AI workflows in CI.
- [d1v](https://github.com/d1vai/d1v-cli) 🟢 — CLI deployment workflow for AI-built web projects with verified previews and explicitly confirmed production releases.
- [deed.page](https://deed.page) 🆓 💰 — Static hosting a coding agent can publish to with one HTTP PUT or a remote MCP call, live at `<slug>.deed.page` with no signup on the free plan.
- [Ironheights](https://github.com/Frank-Masciopinto/ironheights) 🟢 🆓 — Open-source CLI that scans coding-agent skills (OpenClaw/ClawHub `SKILL.md` bundles) for prompt injection, credential reads and remote-exec installers, with JSON/SARIF output and exit codes to gate skill installs in CI.
- [MOTSELL Compose Migration Preflight](https://github.com/motsell/compose-migration-preflight) 🟢 🆓 — Read-only MIT-0 skill package (SKILL.md) for reviewing sanitized Docker Compose JSON snapshots before host cutover or service splits.
- [Sweep](https://github.com/sweepai/sweep) 🟢 — AI coding assistant plugin for JetBrains IDEs.
- [TestMu Embody Runners](https://www.testmuai.com/support/docs/embody-runners/) 🆓 💰 — Hosted Linux and macOS runners for GitHub Actions, for repositories owned by a GitHub organization, whose jobs and logs a coding agent can read over MCP to diagnose a failed run.
- [Zipline](https://zipline.fast) 🆓 💰 — Hosted Linux runners for GitHub Actions that a coding agent can set up through a pull request, with a CLI that lets it read the logs of a failed job, rerun it and wait for the result, all with `--json`.

## Models for Coding

Frontier and open-weight models with strong code performance.

- **Closed:** [Claude Sonnet/Opus 4.x](https://www.anthropic.com/), [GPT-5 / o-series](https://openai.com/), [Gemini 2.5/3 Pro](https://ai.google.dev/)
- **Open weights:** [Qwen3-Coder](https://github.com/QwenLM/Qwen3-Coder), [DeepSeek-Coder](https://github.com/deepseek-ai/DeepSeek-Coder), [Codestral](https://mistral.ai/news/codestral/), [StarCoder2](https://github.com/bigcode-project/starcoder2)
- **Gateways:** [Outrun](https://outrun.to) 💰 — Prepaid AI API for coding agents such as Claude Code, Cline, OpenCode and Roo Code, with one key for OpenAI, Anthropic Messages and Gemini format endpoints across 100+ models, from $5.
- **Gateways:** [QCode](https://qcode.cc) 💰 — Independent API service for coding agents such as Claude Code, Codex CLI and Gemini CLI, with one key for Anthropic Messages, OpenAI and Gemini protocol endpoints and regional routing (api.qcode.cc, asia.qcode.cc, us.qcode.cc); personal plans from $9 / 30 days, pay-as-you-go packs from $4 (7 days).
- **Gateways:** [Vectoree](https://vectoree.ai) 💰 — Pay-as-you-go OpenAI-compatible gateway for coding agents with one project key for models from xAI, OpenAI, Google, Anthropic and DeepSeek, plus auth, Postgres and object storage, a CLI and agent skill, and a $5 welcome credit after CLI login and project link

## Prompt & Context Engineering

- [Apparent](https://app.tryapparent.com/) 🟢 🆓 — A macOS and Linux screen recorder that turns a narrated visual bug report into annotated frames, a timed transcript, and a click timeline for coding agents.
- [CLAUDE.md convention](https://code.claude.com/docs/en/memory) — Project-level instructions for Claude Code.
- [claude-limit-saver](https://github.com/aaqilmohamedkt/claude-limit-saver) 🟢 🆓 — Zero-dependency Rust CLI that locally compresses prompts and context, estimates tokens, dedupes logs, compacts JSON, and summarizes long Claude chats to stretch usage limits.
- [Clogmeter](https://clogmeter.vercel.app) 🆓 💰 — Browser-only AGENTS.md / CLAUDE.md / Cursor rules / skills inspector: token weight, duplicate and conflict detection, trimmed export.
- [Coding with Agents: TDD Prompt Generator](https://codingwithagents.io/tools/agents/tdd-prompt/) 🆓 — Browser-based builder that turns acceptance criteria and a test command into a test-first prompt for a coding assistant.
- [Cursor Rules](https://cursor.com/docs/context/rules) — Cursor's rules format (also adopted by other tools).
- [DinGo for Codex](https://github.com/Cedar15243/dingo-for-codex) 🆓 — Chinese-language add-on for Codex on Windows that lets you compare prompt rewrites and edit a suggested follow-up before sending (model charges may apply).
- [DSH Explore](https://dshapp.ai/) 🆓 — DeepSeek Harness plugin for trying interactive examples in the sidebar and drafting coding prompts that retain the original source.
- [FewerOC](https://github.com/RUBRIC2013/FewerOC) 🆓 — Free, non-open-source OpenCode V2 plugin that deterministically trims redundant old tool results before each request and keeps digest-verified recovery handles to restore omitted content.
- [files-to-prompt](https://github.com/simonw/files-to-prompt) 🟢 — CLI to bundle files into a prompt.
- [Loadout](https://loadout-blush.vercel.app) 🆓 — Free + Pro version-pinned AI coding rule packs for Cursor, Copilot, Continue, Aider, Windsurf, and Codex so agents follow project conventions.
- [LynxPrompt](https://github.com/GeiserX/LynxPrompt) 🟢 🏠 — Self-hosted web app and CLI that turn one set of coding rules into the rule files of 30 tools (AGENTS.md, CLAUDE.md, Cursor rules, Copilot instructions and more), with blueprints a team can share.
- [Memory Checkup](https://grokster558.pages.dev/code/memory-checkup/) 🟢 🆓 — Python script that shows which rules and memories never reach Claude Code or Codex: lines past the load limit, dead imports, and an AGENTS.md that is skipped because a CLAUDE.md stands beside it.
- [Repomix](https://github.com/yamadashy/repomix) 🟢 — Pack a repo into a single file for LLM context.
- [RulesFile](https://rulesfile.com/) 🆓 — Free in-browser generator for AGENTS.md, CLAUDE.md, Cursor `.mdc` rules, Copilot instructions, Windsurf rules and GEMINI.md, with ready-made rules for each tech stack and no sign-up.
- [Sharpen](https://github.com/melthond/sharpen) 🟢 🆓 — Claude Code plugin that, when turned on, rewrites each eligible prompt into a specific one using the conversation, the codebase and the installed skills, agents and MCP tools, and shows it for approval before any work starts.
- [SoloPup Memory](https://github.com/OakcoderX/solopup-memory) 🟢 — Public-beta DeepSeek Harness text-memory plugin preserving source-linked project decisions, global/project scope and correction history through lexical recall.
- [Tree Ring Memory](https://github.com/TerminallyLazy/Tree-Ring-Memory) 🟢 — Local-first Rust CLI/TUI for coding-agent memory with SQLite/FTS recall, forgetting, audit reports, and consolidation.

## Learning Resources

- [AI Coding CLI Limits & Breaking Changes](https://lidnight.app/en/intel/ai-coding-cli-limits.html) 🆓 — Primary-source reference tracking official versions, default models, and rate or context limits for Claude Code, OpenAI Codex CLI, GitHub Copilot CLI, Gemini CLI, and OpenCode.
- [AIHOT Coding Model Leaderboard](https://aihot.news/leaderboard/category/coding) 🆓 — Chinese-language comparison of coding models using published third-party benchmark results for software engineering and terminal tasks.
- [Anthropic's Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) — Patterns for production agents.
- [Codex_King](https://github.com/lsszz2100/Codex_King) 🟢 🆓 — Korean 100-chapter guide from Codex CLI setup to a one-person SaaS, covering config.toml, AGENTS.md, MCP, Skills, Hooks and the SDK.
- [Fair PR Review Checklist](https://github.com/gustavojstrevisani/fair-pr-review-checklist) 🟢 🆓 — Evidence-first AI-assisted pull request review prompt and ship checklist focused on correctness, tests, data, and delivery risk.
- [STOP conditions for AI agent PRs](https://chopragunji.gumroad.com/l/zpnmdn) 🆓 — One-pager of merge-blocking checks for AI-authored pull requests (secrets, blast radius, mixed concerns, rollback, prompt/tool surfaces).
- [SWE-bench](https://www.swebench.com/) — Benchmark for resolving real GitHub issues.
- [Aider Leaderboards](https://aider.chat/docs/leaderboards/) — Real-world coding benchmark by model.
- [NextReset](https://nextreset.ai/) — Independent, source-linked public Codex reset history and official AI service incident reference; personal timer stays in the browser.

## Related Lists

- [jamesmurdza/awesome-ai-devtools](https://github.com/jamesmurdza/awesome-ai-devtools) — Developer-tool focused.
- [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) — MCP servers specifically.
- [Hannibal046/Awesome-LLM](https://github.com/Hannibal046/Awesome-LLM) — Broader LLM landscape.
- [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) — LLM application examples.
- [ianwieds/awesome-ai-agents](https://github.com/ianwieds/awesome-ai-agents) — AI agents broadly, with a 115-entry coding agents section.
- [pacocartones/free-llm-api-hub](https://github.com/pacocartones/free-llm-api-hub) — Free tiers and trial credits of LLM APIs, dated and sourced, for picking a model API to plug into a coding agent.

---

## Contributing

Found a tool we missed? Open a PR. See [contributing.md](contributing.md) for inclusion criteria — we prioritize tools that ship, are actively maintained, and serve real developer workflows.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, [LaunchApp](https://github.com/launchapp-dev) has waived all copyright and related or neighboring rights to this work.


---

Built and maintained by [Launchapp](https://launchapp.dev), a founder-led AI and software engineering company. We train AI, build with AI, and train teams to use it. Need help with [getting your team productive with AI coding tools](https://launchapp.dev/services/ai-team-training)? [Talk to the founders](https://launchapp.dev/contact).
