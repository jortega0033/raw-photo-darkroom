# RAW Photo Darkroom: instructions for coding agents

Scaffold only. The package layout, entry points and a smoke test suite exist; no product behaviour is implemented. CI (.github/workflows/ci.yml) runs the tests and the review-gate self-test on Linux and Windows. Commands marked planned are introduced by the ticket named. Do not claim a planned command works until that ticket has merged and you have run it.

## Product and source of truth

An offline digital-negative darkroom: open a small supported DNG, compare neutral and edited views, adjust exposure, white balance and a tone curve, save, undo and reopen edits, export PNG, and export a small batch with a manifest.

- [docs/PRD.md](docs/PRD.md): product requirements, user flow, success criteria, epic table and per-ticket scope.
- [docs/TECHNICAL_SPEC.md](docs/TECHNICAL_SPEC.md): runtime, DNG profile and limits, rendering contract, recipes and export, fixtures with expected pixel values. It is the authority for numbers and behaviour.
- [docs/architecture.md](docs/architecture.md): planned implementer map (modules, HTTP contract, data layout). It adds no requirements.
- Epic: https://github.com/jortega0033/raw-photo-darkroom/issues/1. Tickets are its children.
- The "Technical design" part of the PRD and the technical specification repeat the same text. Change both together.
- The README says no licence is selected. Do not add a licence file or copy code from another project without the owner's decision.

## Stack and constraints

- CPython 3.12 standard library only for import, render, storage and PNG output. The machine used for preparation has Python 3.13.14; code must also run on 3.12. No pip or npm dependency, no build step, no native decoder (rawpy only if the owner approves a staged source; the plan does not require it).
- SQLite (`sqlite3`) for projects and recipe revisions. Static HTML, CSS and JavaScript, no framework, no CDN, served from the Python process on `127.0.0.1` only.
- Offline: no external request from the server or the page. Verify with requests blocked.
- Python owns the pixel algorithm; the browser displays what the engine returns and sends settings. Preview and export use one renderer.
- Determinism: fixed processing order, no rounding of intermediate channels, one conversion to bytes with `floor(255v + 0.5)`. Pixel equality is claimed on a pinned runtime only; across environments report tolerances.
- Limits: input at most 8 MiB; at most 128 IFD entries and one IFD traversal; width and height even, 2 to 1024; white-balance gains 0.25 to 4; exposure -3 to +3 EV in quarter stops; batches of at most 10 revisions; one CPU job at a time.
- Privacy: skip EXIF, GPS, MakerNote, thumbnails and camera identity on read; never print them; exported PNG carries no source metadata; never show original absolute paths; generated project IDs and allowlisted output names only.
- Never crawl a directory. Only files the user selects are imported, and the source file is never modified.

## Commands

Status shows what was observed; planned rows name the ticket that makes them work.

| Purpose | Command | Status |
|---|---|---|
| Run all tests | `python -m unittest` from the repository root (`python3` on Linux) | works: scaffold smoke tests, grown by every ticket |
| Check the entry point | `python -m darkroom --version` | works |
| Start the app | `python -m darkroom --data-dir ./darkroom-data --port 8765` | planned: exits 2 with "not implemented yet: see #15" until ticket #15 |
| Generate fixtures | `python tools/make_fixtures.py --out tests/fixtures` | planned: exits 2 with "not implemented yet: see #11" until ticket #11 |

There is no linter, formatter or type checker: the stack allows no pip dependency. Ticket #2 and its children update this table and replace "planned" with the observed result.

## Module boundaries (files exist, logic comes from tickets)

From "Runtime and ownership" in the technical specification: keep engine, file parser, storage and HTTP modules separate. The dependency direction is HTTP to storage and engine; storage and engine to parser results; nothing imports the HTTP layer. Details in [docs/architecture.md](docs/architecture.md).

- Parser: bytes in, validated mosaic and metadata out, or a typed error. No file system, no HTTP.
- Engine: pure functions from mosaic, profile and recipe to pixels. No I/O, no clock, no randomness.
- Storage: data root, immutable objects by digest, SQLite projects and revisions, batch scratch. Owns revision compare-and-set.
- HTTP: routes, request limits, Host check, static files, error mapping. No pixel or format logic.
- Static page: labelled controls, pending and rejected states, keyboard stepping, clipping in text as well as image.

## Git workflow

- One branch per ticket, named `ticket-<number>-<short-slug>` from the latest `origin/main`. Never push to `main`.
- Open a pull request to `main` whose body says `Closes #<number>` and "Part of epic #1". Draft until the evidence below exists.
- Only the owner merges. Do not merge, release, publish or deploy.
- Small commits; end commit messages with the attribution line the session instructs.
- Agent roles are described in "Ticket implementation: agent roles" below. Loop Engineering is L1 report-only: see [LOOP.md](LOOP.md).

## Evidence required before a ticket is done

Report each item with the exact command and its observed output; state what was not run.

1. `python -m unittest` passes (once ticket #2 has introduced it), including new tests for every acceptance criterion and edge case in the ticket.
2. For pixel claims: the numbers in the technical specification fixture table, read back from the decoded output at corners and interior, not from the code under test.
3. For import changes: a negative fixture per rejection class with the specific error type and proof that no project or object remains.
4. For UI changes: the page loaded from `127.0.0.1` with external requests blocked, and a keyboard-only pass over the new controls.
5. For export changes: decode the PNG with an independent reader and check dimensions, chunk allowlist and source digest unchanged.
6. The reviewer and acceptance roles named in the pull request have returned a verdict on the final diff, after the last code edit.
7. No file outside the ticket's stated paths changed.
8. CI is green on the pull request (both operating systems), checked by the driver before `gh pr ready`, and `CHANGELOG.md` has a line for the change. The reviewer and acceptance roles run on the local evidence before the draft pull request exists; they do not need a CI result.
9. For UI changes, every changed screen was checked against `docs/ui-quality.md`; user-facing copy and docs went through the `unslop` skill.

## Ticket implementation: agent roles

The roles live in `.claude/agents/` (provenance: `.claude/agency-agents/README.md`). Each role file starts with a section "In this repository" written for this project; it and this file override the generic upstream text below it. When asked to implement, continue or finish a GitHub issue, follow the playbook in [`.claude/skills/implement-ticket/SKILL.md`](.claude/skills/implement-ticket/SKILL.md); `/implement-ticket <issue number>` starts it by hand.

Delegate to the roles without waiting to be asked; each description ends with a "Use proactively" trigger:

- **Before coding:** Software Architect.
- **While coding:** the implementing role that matches the files (Backend Architect for Python, Frontend Developer for the static page, Database Reliability Engineer for storage and recovery).
- **After coding:** each specialist whose trigger matches (Application Security Engineer for parser, upload and HTTP changes, Accessibility Auditor for UI, API Tester for routes, Performance Benchmarker for measurements).
- **On every ticket, before it is called done:** Code Reviewer, then Reality Checker. These two gates are never optional, whatever the size of the change.
- Read-only roles (`tools: Read, Grep, Glob`) cannot run commands: give them the diff, the acceptance criteria and the recorded command output.
- The session that wrote a change does not count as its reviewer. List each role that ran and its verdict in the pull request under "Agent roles run".

## Delivery workflow

- Start: the owner types `/next-ticket` ([.claude/skills/next-ticket/SKILL.md](.claude/skills/next-ticket/SKILL.md)); that is the go signal. Ticket work never starts on its own, and there is no scheduler. The work itself follows [.claude/skills/implement-ticket/SKILL.md](.claude/skills/implement-ticket/SKILL.md).
- Review gate: [.claude/hooks/role_gate.py](.claude/hooks/role_gate.py) blocks `gh pr create` and `gh pr ready` until Code Reviewer and Reality Checker have run after the last code edit; documentation-only changes pass. Start Claude Code with `ROLE_GATE=off` in the environment to switch it off for one session (owner only).
- Permissions: [.claude/settings.json](.claude/settings.json). Documented commands are allowed; force pushes, pushes to `main`, `gh pr merge`, releases and reads of `.env` are denied; edits to CI, agent configuration, `CLAUDE.md`, `AGENTS.md` and Loop files ask first.
- CI: [.github/workflows/ci.yml](.github/workflows/ci.yml) runs on Linux and Windows and must be green. The tests run unconditionally.
- Pull requests use [.github/pull_request_template.md](.github/pull_request_template.md). Each adds a line to [CHANGELOG.md](CHANGELOG.md).
- Ticket labels: `status:ready`, `status:blocked`, `status:in-progress`, `needs-decision`, `tracking`. Epic: #1. Big tickets are split into sub-issues of 1 to 4 hours, one pull request each; a `tracking` parent or a ticket with open sub-issues is never picked, only leaf tickets. The pull request of the last open sub-issue says `Closes #<sub-issue>` and `Closes #<parent>`.
- Waiting for CI: after the draft pull request is pushed, the session ends its turn with "Draft pull request #N is waiting for CI" and does not poll; when woken it reads `gh pr checks` once. Reviewers have no shell, so the diff and the check outputs go to `.claude/state/review/` in the ticket worktree. Acceptance steps that need a person are listed under "Owner checks" in the pull request.
- UI and copy rules: [docs/ui-quality.md](docs/ui-quality.md); skills `ui-ux-pro-max` and `unslop` under `.claude/skills/`.
- Visual system: Pipenzo Flow look tokens in [docs/design-tokens.md](docs/design-tokens.md); new UI uses them and adds no colour literals.
- Decisions the owner made, and where each is implemented: [docs/owner-decisions.md](docs/owner-decisions.md). An agent that finds one blocking a ticket stops and says so.
- Only the owner merges and releases ([docs/RELEASING.md](docs/RELEASING.md)). Security reports: [SECURITY.md](SECURITY.md).

<!-- sdlc-kit:tools start -->
## Tools: one per job

Each job has one tool. Do not run a second tool for the same job, and do not install other skills or plugins in a ticket. Where a user-level skill and a repository skill do the same job, use the repository one.

| Job | Tool | Rule |
|---|---|---|
| Ticket flow | `/next-ticket`, `/implement-ticket`, Loop triage | Leads. Other skills help inside a ticket; none of them picks, splits or merges tickets. |
| End-to-end technical spec | `/tech-spec` (owner-started): architecture, infra, backend, data, DevOps, frontend, security, privacy, observability, cost, one specialist per section | Before the first ticket and before a change to a boundary, data model, deployment or cost. |
| Specs and design documents | Elephant-Goldfish: Spec drafts with fresh-eyes reviewers (`/egm:egm-draft`, `/egm:egm-review`), and the drift report that compares documents with the code (`/egm:egm-drift-report`) | Its reviewers are extra readers, not a gate. |
| Test-first work | `tdd` | Use for any ticket that changes behaviour. |
| Hard bugs and slow paths | `diagnosing-bugs` | Before guessing at a fix. |
| Module boundaries | `codebase-design` | When a ticket adds or changes an interface or a seam. |
| Open logic or UI question | `prototype` | Throwaway code on its own branch, never merged. |
| Milestone retrospective | `/retro` (owner-started; reads `writing-for-agents`) | After each milestone: propose changes to checks, standards and `CLAUDE.md`; the owner decides. |
| Code security review | `/security-audit` (owner-started, Cloudflare): reads the code for exploitable bugs and proposes the smallest fix | Before a release and on changes to auth, permissions, data access or parsing, only on this repository's own code. Without an OS sandbox (no network, empty environment) it only reads source; never give it real secrets. Start with the `quick` profile or a budget: one run finds about half of what several find. Its validators need WSL, Linux or macOS. |
| Code quality | Code Reviewer and Reality Checker | The gates decide; nothing replaces them. |
| UI | `ui-ux-pro-max` to start a screen, `docs/ui-quality.md` to check it | Binding for every changed screen. |
| Copy | `unslop` | User-facing text, documentation and pull request text. |

Third-party tools and their licences: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Stop rules

These limits override any "repeat until", "look again", "NEEDS WORK by default" or "only after both gates passed" wording in skills, playbooks and role files.

- One prompt, one ticket. When the ticket is handed off, end the turn. Never start another ticket on your own.
- A finding is material only if it is a bug, a security problem, a failed acceptance criterion or a failing check. Everything else goes into the pull request as a follow-up and does not reopen the work.
- Specialist reviewers (the roles run after coding, before the gates) run once.
- Code Reviewer and Reality Checker run at most two rounds each; round two is the review after the last fix. After round two make no further code edits. If a material finding is still open, hand off anyway as the playbook says (a draft pull request, or a report when no pull request was asked for or GitHub cannot be reached): both gates having run on the current diff is enough. List the finding under "Open findings" and end the turn.
- Reality Checker checks only the ticket's acceptance criteria against the evidence and passes when every criterion has evidence. "NEEDS WORK by default" and "2-3 revision cycles" in its role file do not apply.
- CI: at most one fix push per ticket. It gets one review round of each gate on the new diff; if CI is still red after that, stop and report.
- Stuck: when the same check fails three times in a row, or a fix undoes an earlier fix, stop and report what blocks you.
- Never poll, sleep or watch. To wait for something outside the session, end the turn.
<!-- sdlc-kit:tools end -->
