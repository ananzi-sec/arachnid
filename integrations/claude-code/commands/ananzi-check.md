---
description: Run the ANANZI check on this workspace (local, read-only, offline)
argument-hint: "[path ...]"
---

Run the ANANZI check by calling the `ananzi_check` tool from the `ananzi` MCP
server. If paths were given ($ARGUMENTS), pass them as `paths`; otherwise check
the whole workspace.

Then report the result:

- If the tool says the check FAILED or did not run, say so and give the reason.
  Do not call the code clean.
- For each finding, give the file and line, why it matters and what to do.
  Never print, guess or reconstruct the matched secret text.
- If there are no findings, say "no findings for the rules checked" and list
  anything skipped. Do not say the code is safe or secure: this is detection,
  not prevention.
