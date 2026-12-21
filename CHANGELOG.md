# Changelog

## v2.2 (Dec 19 2026)
- Rule 10: every OUT opens with a 5-line SUM.
- Rule 11: queues need one GO listing the order.

## v2.1 (Dec 19 2026)
- Rule 9: one line per message when typing into a chat box (a newline sent half a task to Muse).

## v2 (Dec 19 2026)
Made from the first real exchanges (board user-tests, docs rebuild, planning).
- Goal stated: more detail per token. Cut filler, spend the savings on specifics.
- Plain ASCII and short words instead of Unicode symbols. Field use showed plain words often cost fewer tokens than `¦ ⟶ ✓ ✗ §`.
- `@` paths use `/` now, since `>` means "then".
- Header with version, sender and message numbers, plus `re#n`, so replies point at what they answer.
- `END n=<items>` catches messages that got cut off.
- Ids stay the same for the whole thread (`B4`, `T2`, `D1`). v1 renumbered each retest, so "#1" meant two different bugs.
- New states: `~` note, `⊘` won't fix or known limit, `⏳` waiting. v1 mixed "note#2" and `✓#1` with no rule.
- Named message types (TASK, ST, OUT, UT, FIX, Q/ANS, CORR, PLAN, HOLD/GO).
- Questions come with options and a default.
- Real-world actions in plain English inside «», and `⛔G` for human-only steps.
- `@brave` / `@cloud` / `@connector` say where browser work runs.
- `REF` names a link once. Times are written `d20 0900` in ET.

## v1 (Dec 19 2026)
`§` section, `¦` separator, `⟶` then, `✓` ok, `✗` bug, `?` question, `!` priority, `@` place, `#n` item; bug line `✗#n !! @view>element ¦ obs ¦ exp ¦ repro`; `ST ¦ task ¦ %done ¦ eta`; ends with END.

## v2.2 (Dec 19 2026)
QUEUE type; no GO between tasks; wait:G parks one task, not the queue; Claude auto-reads replies via a bridge script.
