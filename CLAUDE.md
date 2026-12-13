# Vexlow Workshop development guidance

## Working efficiently
- Confirm the assigned scope, branch and starting commit. Read only relevant documentation and source; use targeted searches. Use Graphify when available and its index matches the work; verify conclusions against source. Fall back to ordinary search when needed.
- Avoid rereading unchanged files, generated output and unrelated dependencies unless the task or uncertainty warrants it. Do not force a particular implementation sequence or delegate work without a reason.
- Use focused checks during iteration and satisfy all applicable required checks at the acceptance milestone. Reuse valid CI evidence for the exact commit and environment; do not treat cached or skipped tests as fresh execution or CI as independent acceptance.
- Prefer concise command results and test summaries. Preserve complete required logs, diagnostics and artifacts; inspect raw evidence when necessary. Never conceal warnings, failures, skips or missing evidence.
- Keep routine updates short. At handoff report exact branch and commit, changes, tests and evidence, limitations, unresolved findings and approval status. Start a fresh session only at a documented, suitable milestone; preserve unresolved context.
- Existing security, testing, independent review and owner authorization requirements take precedence. Do not weaken them to save usage. No merge, deployment, publishing or distribution without explicit owner authorization. Do not commit secrets or customer data.

## Project navigation
- Start with README.md and use docs/ARCHITECTURE.md and feature documentation when relevant to the task.
- Preserve existing test, compatibility and release requirements. A successful APK build does not authorize distribution.
