# Bugs-Life — Test Cases & QA

**Product ID:** `kr0m3d1a-debug-core` · **Version:** 0.9.0 · **Contact:** ecc@cyberfaq.net

This document records how the game is verified. The engine is data-driven, so each level is checked by *simulating the execution engine* — not only by manual play. The core invariant tested everywhere: **a level must start with at least one real error, and applying the intended root-cause fix must drive the error count to zero.**

## Method

A standalone simulation reproduces the engine's evaluation rule for every level: nodes are evaluated in topological order; a consumer receives a value only if it is carried on an incoming edge *and* (in Expert / strict mode) that value is actually produced by the edge's source; a node is an ERROR if a required value is missing, a WARNING if only an optional value is missing, otherwise clean. The simulation reports the initial state, applies the intended fix, and reports the final state.

## Engine / logic cases

| # | Case | Expected | Result |
|---|------|----------|--------|
| L1–L8 | Each campaign tier starts broken at its designed culprit(s) | ≥1 error initially | PASS |
| L1–L8 | Intended reconciliation clears all errors | 0 errors after fix | PASS |
| X1–X3 | Original Expert tiers solvable under the strict produce-rule | 0 errors after fix | PASS |
| X4 | "The Pipeline" — multi-hop transformer chain (RAW→NORM→ENC→TX) | starts broken; chain-trace fix clears all | PASS |
| X5 | "Name Collisions" — look-alike tokens (id/uid/uuid, t/ts) | exact-match fix clears all | PASS |
| X6 | "The Lattice" — two converging chains, 4 faults + 1 optional warning | root fixes clear errors; optional warning remains by design | PASS |
| Strict | A wire carrying a token its source does not produce delivers nothing | fabricated values ignored | PASS |
| Cascade | A broken upstream node propagates errors downstream; fixing the root clears the chain | downstream recovers | PASS |

## Build / integration cases

| # | Case | Expected | Result |
|---|------|----------|--------|
| B1 | Inline JavaScript parses without syntax errors (`node --check`) | OK | PASS |
| B2 | All high-score DOM element IDs referenced by script exist in markup | none missing | PASS |
| B3 | No JavaScript-style `\uXXXX` escapes left in HTML body (render-literal bug class) | none in body | PASS |
| B4 | High-score storage degrades gracefully when local storage is blocked | falls back to in-memory, no crash | PASS |

## Accessibility / UX cases

| # | Case | Expected | Result |
|---|------|----------|--------|
| A1 | Reduced-motion preference disables animations | honored via media query | PASS |
| A2 | Mobile: display-only HUD layers do not intercept touches | header/feed/labels are pointer-events:none | PASS |
| A3 | Mobile: control dock is the framed, sole tap zone with ≥42px targets | enforced via media query | PASS |

## How to re-run

The logic simulation is a short script that mirrors the rules above; build checks are `node --check` on the extracted inline script plus a grep for the render-literal escape class. These can be run on each change to confirm no level regresses.
