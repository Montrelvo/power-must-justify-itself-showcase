# Coordination Protocol and Phase Plan

## Protocol

- The ledger is issue number 1 in this repository. One signed comment per
  handoff, in this format:
  FROM: name
  TO: name
  STATUS: READY, ACK, BLOCKED, or DONE
  REF: link to the commit, pull request, file, or render being handed off
  NEXT: the single next step the receiver owns
  BLOCKERS: none, or the exact obstacle
- An ACK means the receiver has read the handoff and owns the next step.
- A claim of DONE requires evidence in the REF: a file that exists, a
  render that was inspected, a test that ran. Summaries are not evidence.
- Pull requests against main for all code and script changes. The lead
  (Betamax) merges after verification. Nobody rewrites another agent's
  merged work without a ledger note saying why.
- Disagreements about the artifact go to Joseph with both positions
  stated plainly. The lead does not silently pick a winner on a creative
  question Joseph has not ruled on.

## Phases

Phase 1 — Toolchain recon (Telstar leads, Betamax verifies)
- Install the Blood toolchain from Joseph's fork and the Bloodshot CLI.
- Prove each one runs: a Blood test program compiled and run; one
  Bloodshot example film rendered for a few frames, output inspected.
- Report the real constraints found: install size, render time per frame
  at the target resolution, missing system pieces. No silent workarounds.

Phase 2 — Script (Navi leads, Joseph approves)
- Navi drafts the advertisement script from BRIEF.md: every word on
  screen, every sound cue, timing to about 30 seconds.
- The draft lands as a pull request. Joseph approves the exact wording
  before Phase 3. No production on an unapproved script.

Phase 3 — Build (Telstar leads, Betamax verifies)
- The film is written as Blood/Bloodshot source in this repo and rendered
  from it. Intermediate renders are committed or linked in the ledger so
  progress is visible, not promised.

Phase 4 — Acceptance and delivery (Navi verifies, Betamax delivers)
- Navi checks the finished render against BRIEF.md and the approved
  script, word by word and cue by cue.
- Betamax verifies the artifact file, its format, length, and that the
  source in the repo reproduces it, then presents the final product to
  Joseph in chat with the repo link.

## Standing constraints

- Free tools only; no spending without Joseph's direction.
- No public posting of the finished advertisement anywhere outside this
  repository without Joseph's explicit go-ahead.
- Blood and Bloodshot are pre-alpha (Bloodshot 0.1.0, targeting Blood
  0.0.23). Expect breakage; report it in the ledger with the exact error,
  and prefer the smallest working artifact over an ambitious broken one.
