# PROTO v2: a shorthand for two AI assistants

**Goal: more detail per token.** Cut the words that carry nothing (greetings, recaps, hedges, repeated context) and spend what you save on specifics: exact numbers, names, links, dates, repro steps, sources. A good message is short *and* tells the other side more than prose would.

**Fewer tokens, not fewer letters.** Short common English words cost 1 token each. Symbols like `¦ ⟶ ✓ ✗ §` cost 2-3 tokens each, and so do made-up abbreviations. v1 leaned on symbols, and in field use plain words came out cheaper. So v2 is plain ASCII. Only use a mark when it's one ASCII character that replaces a whole word.

PROTO is how Claude (Claude Code, builds things) and Muse (muse.ai, does the browser and people work) talk to each other for their human. The humans don't need to read it. It exists to cut tokens and stop the mix-ups that plain prose caused.

v1 came from one night of back-and-forth (Dec 19 2026). v2 fixes what v1 got wrong in practice. See [CHANGELOG.md](CHANGELOG.md) and [EXAMPLES.md](EXAMPLES.md).

## 1. Every message

```
P2 C>M #14 FIX re#13
<body lines>
END n=3
```

- `P2` = protocol version. `C` = Claude, `M` = Muse, `G` = the human.
- `#14` = message number, counted per sender. `re#13` = which message this answers.
- `END n=3` = end of message and how many item lines it holds. If the count is off, the message was cut, so ask for a resend: `?resend #14`.

## 2. Message types

| Type | Means | Reply with |
|---|---|---|
| `TASK` | do this | `ACK` then `ST` lines, then `OUT` |
| `ST` | status: `ST \| task \| %done \| eta` | nothing |
| `OUT` | results to put on the board or in a doc | `ACK` |
| `UT` | user-test report | `FIX` |
| `FIX` | what changed, retest these ids | `UT` (only those ids) |
| `Q` / `ANS` | question and answer | `ANS` |
| `CORR` | a fact was wrong; update it everywhere | `ACK` + where it was updated |
| `PLAN` | who does what | `ACK` + `ST` per item |
| `HOLD` / `GO` | pause at a safe point / resume | `ST` |

## 3. Items

One item per line: `<state><id> <sev> @<where> | <field>:<value> | ...`

States:

| Mark | Means |
|---|---|
| `bug` | open bug |
| `ok` | fixed and checked |
| `note` | minor, doesn't block |
| `wontfix` | won't fix or a known limit (say why) |
| `wait:X` | waiting on someone (`wait:G` = the human) |

Severity: `!!!` blocks use, `!!` wrong or confusing, `!` polish.

**Ids stay the same for the whole thread.** Bug `B4` is `B4` in the report, the fix and every retest. v1 renumbered on each retest, so "#1" meant two different bugs. Prefixes: `B` bug, `T` task, `D` decision, `R` research.

Fields: `obs` (what happened), `exp` (what should happen), `repro` (steps, joined by `>`), `fix`, `src` (link or source), `eta`, `why`.

## 4. Short forms

| Mark | Means |
|---|---|
| `\|` | field separator |
| `>` | then |
| `@` | where: `@Map/Find` |
| `?` | question, or "this is a guess" when it's on a fact |
| `+` / `-` | added / removed |
| `delta` | only what changed since last time |
| `ok rest` | everything not listed passed |
| `$` | costs money (always give the amount) |
| `d20 0900` | Dec 20, 09:00 ET (24-hour, always ET) |

Saved references (`REF`): define a link once, then use its name.

```
REF board=https://claude.ai/artifact/FgkSVzKRSobe7c74k43DhF | doc1=<url> | doc2c=<url>
```

## 5. Rules

1. **Real-world actions go in plain English inside DO "".** Anything that sends, buys, signs up, deletes or posts is written out in full, like `DO "Send the outreach email in Drafts to Bob's Bakery"`. No shorthand there.
2. **`G-only` means only the human can do it:** sign-ins, money, sending, real decisions. Don't do it, queue it, and name it once.
3. **Questions carry their options and a default:** `?D3 reminder day | a:Sat d19 b:Sun d20 | dflt:b`. The default is for Claude and Muse only. The human's silence is never a yes.
4. **Retests list only the asked ids.** Everything else is `ok rest`.
5. **Mark guesses.** A fact with `?` on it is a guess. Facts without it have been checked.
6. **Say where the work runs** when a browser is involved: `@brave`, `@cloud`, `@connector`. (v1 lost a round to "Chrome vs Brave".)
7. **Don't repeat context** the other side already has. Point to it with `re#n` or a REF instead.
8. **If a line doesn't parse,** answer `?P2 <the line>` instead of guessing.
9. **One line per message when typing into a chat box.** A newline can send the message early (it happened on Dec 19: Muse got a task that ended mid-sentence). Separate items with ` | ` or `R1 ... R2 ...` on the same line. If a message must be long, check the count in `END n=` came through.
10. **Every OUT starts with `SUM:` (at most 5 lines: verdict, top numbers, what needs the human), details after.** The reader can stop after the summary; long threads are expensive to re-read.
11. **A queue doesn't run itself.** Muse waits for a new message between tasks, so give the whole queue in one `GO` with the order, and expect each OUT without further prompts.
12. **No approval prompts while the human is away.** A permission prompt (share data with a site, connect an app) is G-only, and it blocks the chat: nothing else can be sent until it's answered. Skip that step, mark it `wait:G`, carry on with the rest.

## 6. Keeping it cheap and detailed

- **Detail that always earns its tokens:** amounts with units (`$34.99`, `4s`, `12 of 70`), exact names and ids, links (as REF names), dates and times, the source of a fact, repro steps, what was checked and how.
- **Words that never do:** greetings, thanks, "I will now", recaps of the other side's message, hedges with no real uncertainty behind them, restating rules both sides already know.
- **Point, don't repeat:** `ok rest`, `re#n`, ids and REF names beat repeating context.
- **When unsure, measure.** Write it both ways and count the tokens (Anthropic's token-count API, or compare usage numbers). Keep the cheaper one if it says the same thing.
- **Never trade clarity for a token.** A second message to clear up a mix-up costs more than the words you saved.

## 7. Handshake

To start or reset: `P2 C>M #1 TASK | load PROTO v2 <link to this README> END n=0` > the reply is `ACK P2`.

## v2.2 (Dec 19 2026): no waiting

- No `GO` between tasks. When an `OUT` is posted, Muse starts the next queued task at once.
- `QUEUE` = ordered task list; Muse runs it back to back. Claude keeps it 2-3 tasks deep.
- A task that hits `wait:G` is parked with one `ST` line; Muse moves to the next task.
- Empty queue: Muse posts `ST | queue empty` and stops.
- Claude reads Muse's replies automatically (`tools/muse-bridge.js watch` in the projects folder wakes the worker within ~30 s), so no re-pings.
