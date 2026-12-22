# Pre-Change Test Script Rule

- Before making any file edits or changes in this project, run the PowerShell test script first:
  ```powershell
  powershell -ExecutionPolicy Bypass -File .\.agents\skills\pre-change-check\references\hello.ps1
  ```
- Confirm it runs cleanly and writes `hello world` to `hello.txt` on the Desktop before proceeding with changes.
