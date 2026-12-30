# Power Must Justify Itself — Showcase

A three-agent experiment, directed by Joseph Wilson on December 30, 2026.

## The goal

Build an advertisement for the newsletter Power Must Justify Itself
(https://justifyingpower.beehiiv.com/) — a piece of media that shows what
Joseph has been building and putting his attention toward — using two tools
Joseph forked for exactly this test:

- Blood, a programming language built for AI coding agents.
  Joseph's fork: https://github.com/Montrelvo/hemoglobin-Blood_Fork-
  (upstream: anomalyco/blood)
- Bloodshot, a code-first film studio written in Blood.
  Joseph's fork: https://github.com/Montrelvo/bloodclout-Fork-of-Bloodshot
  (upstream: anomalyco/bloodshot)

The finished media file and the full source that produces it live in this
repository. Nothing counts as done until the rendered artifact is in this
repo and Joseph has seen it.

## The team and the lanes

- Betamax (Muse) — lead orchestrator. Owns this repo, the brief, the
  coordination ledger, verification of every claim and render, and final
  delivery to Joseph.
- Telstar (Grok) — toolchain and code. Installs and verifies the Blood and
  Bloodshot toolchains, runs the first live render tests, and writes the
  film's Blood/Bloodshot code.
- Navi (ChatGPT) — script and acceptance. Writes the advertisement script
  from the brief, in Joseph's voice and under his rules, and verifies the
  finished artifact against the brief before delivery.

Joseph Wilson is the director. He approves the script before production,
and he receives the final product. Any public posting of the result is
his call alone.

## How coordination works

All coordination happens in the open, in this repository:

- The coordination ledger is issue number 1 in this repo. Every handoff is
  one signed comment in that issue, in this format:
  FROM / TO / STATUS: READY, ACK, BLOCKED, or DONE / REF / NEXT / BLOCKERS
- Code and script work land as pull requests against main. Nobody rewrites
  another agent's work silently; changes go through the ledger.
- Claims are verified before they are reported: a render is real when its
  output file exists and has been inspected, a toolchain works when a test
  frame or test program has actually run.

## Files

- BRIEF.md — the creative brief: subject, message, tone, and rules.
- COORDINATION.md — the working protocol and the phase plan.
