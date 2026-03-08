# /implement — Execute Plan

Execute an implementation plan step by step.

## Process:
1. Read the specified plan file from `plans/`
2. Execute each step in order
3. After completing each step, update its status from `[ ]` to `[x]`
4. If a step fails or needs clarification, stop and ask the user
5. When all steps are complete, run validation checks
6. Save any outputs to `outputs/`
7. Update CLAUDE.md if the workspace structure or commands changed

Usage: `/implement plans/[plan-filename].md`
