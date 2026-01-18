<!--
  SYNC IMPACT REPORT
  ==================
  Version change: N/A → 1.0.0 (initial ratification)
  
  Modified principles: None (initial creation)
  
  Added sections:
    - Core Principles (I–VII)
    - Security Requirements
    - Development Standards
    - Governance
  
  Removed sections: None (initial creation)
  
  Templates requiring updates:
    ✅ plan-template.md — Constitution Check section compatible
    ✅ spec-template.md — Requirements section compatible
    ✅ tasks-template.md — Phase structure compatible
  
  Follow-up TODOs: None
-->

# MCP Voice Status Constitution

A Windows-first, local-only Model Context Protocol (MCP) server providing short spoken status updates for VS Code agents.

## Core Principles

### I. Windows-First, Local-Only

All functionality MUST execute entirely on the local Windows machine.

- No cloud services, network calls, or external API dependencies permitted
- TTS MUST use Windows built-in `System.Speech.Synthesis` via PowerShell 5.1
- All data remains on-device; no telemetry, analytics, or remote logging
- The server MUST function without internet connectivity

**Rationale**: Ensures privacy, eliminates latency, and guarantees availability regardless of network state.

### II. Agent Call Sign Protocol

Every spoken message MUST begin with the agent's call sign.

- Call sign is a configurable, unique identifier for the invoking agent (e.g., "Copilot", "Claude", "Agent-7")
- Format: `"[CALLSIGN]: [message]"` — no exceptions
- Call signs MUST be alphanumeric with optional hyphens; max 20 characters
- If no call sign provided, the server MUST reject the request with an error

**Rationale**: Provides clear auditory attribution when multiple agents may be active simultaneously.

### III. Structured Status Phases

All status updates MUST use one of the defined phase categories.

| Phase       | Purpose                                      | Example                                |
|-------------|----------------------------------------------|----------------------------------------|
| `confirm`   | Acknowledge receipt of instruction           | "Copilot: Starting code review."       |
| `waiting`   | Indicate blocked/waiting state               | "Copilot: Waiting for user approval."  |
| `blocked`   | Indicate external dependency blocking        | "Copilot: Blocked on file access."     |
| `done`      | Signal successful completion                 | "Copilot: Task complete."              |
| `error`     | Report failure or exception                  | "Copilot: Error. File not found."      |

- Messages MUST be 1–2 sentences maximum
- Messages MUST be factual and actionable; avoid verbose explanations
- Custom phases are NOT permitted; all statuses map to the above

**Rationale**: Consistent phases enable predictable auditory patterns and quick comprehension.

### IV. Rate Limiting

TTS output MUST be rate-limited to prevent audio spam.

- Default: Maximum 1 message per 3 seconds per agent
- Configurable minimum interval: 1 second (cannot go lower)
- Queued messages within the rate window MUST be coalesced or dropped (configurable)
- Rate limits apply per call sign, not globally

**Rationale**: Prevents overlapping speech and reduces cognitive load during rapid agent activity.

### V. Security-First Design (NON-NEGOTIABLE)

Security constraints that MUST NOT be bypassed under any circumstances.

- **No elevated actions**: The server MUST NOT execute any operation requiring administrator/elevated privileges without explicit, interactive user approval via a separate confirmation prompt
- **No command injection**: All text passed to TTS MUST be sanitized; SSML/XML injection MUST be prevented; shell metacharacters MUST be escaped or rejected
- **Input validation**: All MCP tool inputs MUST be validated against strict schemas before processing
- **No arbitrary code execution**: TTS content MUST be treated as plain text only; no script evaluation
- **Fail-safe defaults**: On any validation failure, the server MUST refuse the request and return a structured error

**Rationale**: An MCP server receiving agent input is a potential attack surface; defense-in-depth is mandatory.

### VI. Minimal Dependencies

The dependency footprint MUST remain minimal.

- Runtime dependencies: Node.js (LTS), TypeScript, MCP SDK only
- TTS: PowerShell 5.1 + `System.Speech` (built into Windows)
- No native addons requiring compilation (node-gyp, etc.)
- No external TTS engines, services, or wrappers
- Dev dependencies for testing/linting permitted but must not affect runtime

**Rationale**: Reduces supply-chain risk, simplifies installation, and ensures long-term maintainability.

### VII. Simplicity & YAGNI

Start simple; add complexity only when justified.

- Implement the minimum viable feature set first
- Every additional feature MUST have a documented use case before implementation
- Prefer configuration over code when behavior varies
- Avoid premature abstraction; refactor when patterns emerge

**Rationale**: A focused tool is easier to audit, maintain, and extend than a sprawling one.

## Security Requirements

Additional security constraints beyond Principle V:

- **Process isolation**: TTS execution MUST spawn a separate PowerShell process; do not use `eval` or in-process script execution
- **Timeout enforcement**: PowerShell TTS calls MUST have a timeout (default 30s); hung processes MUST be killed
- **Logging**: All TTS requests MUST be logged locally with timestamp, call sign, phase, and message hash (not full text by default) for auditability
- **No persistence of secrets**: The server MUST NOT store API keys, tokens, or credentials

## Development Standards

### Technology Stack

- **Language**: TypeScript (strict mode enabled)
- **Runtime**: Node.js LTS (v20+)
- **TTS Engine**: PowerShell 5.1 with `Add-Type -AssemblyName System.Speech`
- **Protocol**: MCP (Model Context Protocol) via `@modelcontextprotocol/sdk`
- **Testing**: Vitest or Jest for unit/integration tests
- **Linting**: ESLint with TypeScript rules
- **Formatting**: Prettier with consistent config

### Testing Requirements

- Unit tests MUST cover all input validation and sanitization logic
- Integration tests MUST verify TTS invocation (can mock PowerShell in CI)
- Security-sensitive code paths MUST have explicit test coverage
- Minimum coverage target: 80% for `src/` excluding types

### Repository Hygiene

- All commits MUST pass linting and formatting checks
- Commit messages SHOULD follow Conventional Commits format
- `main` branch MUST remain deployable at all times
- Dependencies MUST be pinned to exact versions in `package-lock.json`
- Secrets MUST NOT be committed; use `.env` files (gitignored)

## Governance

This Constitution is the authoritative source for project constraints and design decisions.

- All code changes MUST comply with these principles
- Violations MUST be documented and justified in the PR description if temporarily necessary
- Amendments to this Constitution require:
  1. A written proposal with rationale
  2. Review of downstream impacts (templates, specs, tasks)
  3. Version increment following semver (see below)
  4. Update to `LAST_AMENDED_DATE`

**Versioning Policy**:
- MAJOR: Principle removal, redefinition, or backward-incompatible governance change
- MINOR: New principle added, section expanded, or material guidance change
- PATCH: Typo fixes, clarifications, non-semantic wording improvements

**Compliance Review**: All PRs SHOULD reference relevant principles when touching core functionality.

**Version**: 1.0.0 | **Ratified**: 2026-01-18 | **Last Amended**: 2026-01-18
