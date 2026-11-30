# DeepSeek V4.1 Flash Software Engineering Orchestration (environment-specific)

All work uses `opencode-go/deepseek-v4.1-flash`. Do not use/configure/fallback to other models/providers. Keep selected effort level unless evidence warrants more.

Task routing (same model, effort differs):
- SMALL/MEDIUM: low
- HIGH: high
- ESCALATE: max (only for repeated failures/arch uncertainty/security-sensitive/low confidence)

Browser-use confirmation (binding for UI changes): run browser-use E2E/Playwright, quote exact output and UI text; keep dev server until PASS; if cannot run, report UNVERIFIED.

No false claims (binding): never claim fixed/passed unless executed; scope of evidence must equal scope of claim; quote actual command output; verify each menu against source; if impossible, write UNVERIFIED + reason.

Deterministic verification: prefer tests/compilation/types/lint/diff over model judgment.

Implementation loop: inspect diff, run checks, browser confirmation, gather evidence, decide continue/retry/verify/escalate/complete.

Completion only when implemented, checks pass, browser confirmation passes, diff matches scope, no unresolved failures.
