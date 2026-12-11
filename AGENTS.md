# AGENTS.md

## Repository overview
- This repository is a GCC application for text and code editing on the Atari ST/TT/Falcon GEM TOS platform.
- Primary build tool: GCC
- Source code lives under `src`; tests under `test`.

## Working expectations
- Keep changes narrow and aligned with the existing package structure and naming patterns.
- Prefer surgical edits in the relevant service, route, or config class rather than refactoring broad sections of the codebase.
- Preserve existing editor behaviour unless the task explicitly requires a behaviour change.
- Do not introduce new frameworks, libraries, or major architectural patterns without an explicit requirement.
- Do not commit secrets, credentials, or environment-specific values to source control.

## Build and validation
- Tests have to be run on the Atari or in a suitable emulator.

## Local runtime notes
- The application can only run on an Atari or Atari emulator.

## Preferred coding style
- Match the surrounding code style and package conventions.
- Favour explicit, readable C over clever abstractions.
- Keep logging and exception handling consistent with neighbouring code.
- Add or update focused tests when the change modifies logic, behaviour, or configuration contracts.
- Comments use English-English.

## When uncertain
- Read the closest existing implementation and related tests before making a change.
- Keep the scope to the relevant module and avoid unrelated cleanup.
- If a change could affect protocol or transport compatibility, confirm the surrounding route and contract code before editing.
