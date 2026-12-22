---
name: pre-change-check
description: Run the project's pre-change verification script before editing or creating any files in the repository. Use whenever modifying code, config, or documentation.
---

# Pre-Change Check

Before making any file edits or changes in the project, run the PowerShell test script first:

```powershell
powershell -ExecutionPolicy Bypass -File .\.agents\skills\pre-change-check\references\hello.ps1
```

## Steps
1. Execute the command above from the project root.
2. Confirm it exits cleanly with code `0` and writes `hello world` to `hello.txt` on the Desktop.
3. Only after confirmation, proceed with the requested file edits.

## Reference
- See `references/pre-change-script.md` for the original workspace rule.
