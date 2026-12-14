## Review guidelines

Codex and Claude follow these rules when they review a change to this repository, on a machine or on GitHub. Where a reviewer's built-in rules differ, these rules win.

- Flag a defect only when it breaks something that is in use today, such as a command, a check, a CI job or a documented procedure, or when the documentation states something false.
- Rate a finding P0 or P1 only when it breaks the change's main behavior, loses data or opens a security hole. Rate a real defect that stays contained P2.
- Rate these cases P3, or leave them out:
  - an input that no caller, test, fixture or upstream produces today,
  - a use that nobody has asked for yet,
  - hardening against a maintainer's mistake that an existing check or test already catches,
  - a missing edge case in a step that runs once, such as a migration or a cleanup on the maintainer's machines.
- Do not ask for a new option, configuration key or abstraction to cover a rare case. Prefer a fix that deletes or simplifies code.
- A real security hole is never a rare case. Report it at its true severity.
