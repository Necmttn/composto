---
name: composto-bootstrap
description: Select Composto scan, trend, or compressed-code tools when the user requests Composto analysis or setup.
---

# Composto analysis

Choose the tool that answers the current request. Ordinary code edits do not require a scan or trend report.

- For requested code-quality or security checks, use [composto-scan](../composto-scan/SKILL.md).
- For recurring failures or change-history analysis, use [composto-trends](../composto-trends/SKILL.md).
- For a compact code outline or shared context, use [composto-ir](../composto-ir/SKILL.md).

Read only the selected procedure. Use the installed CLI when available and report missing setup if the task needs it.
Validate findings against source before proposing changes. Compressed output supports navigation; use raw source when exact behavior matters.
Complete the requested analysis or authorized fixes, then report the evidence and unresolved findings.
