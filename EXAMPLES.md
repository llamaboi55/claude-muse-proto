# Examples (real v1 exchanges, rewritten in v2)

## User-test round
v1 (Muse):
```
§UT
✗#1 ! @Tasks>tick ¦ obs: ticked task dims/greys for ~4s but NO strikethrough ...
note#2 @Hustles>edit drawer ¦ delete toasts read "Saved" (not "Deleted"); Undo works ✓
note#3 @Hustles>Filter ¦ chips show status names only, no counts
✓#1 counts agree ... ✓#2 ... ✓#12 ...
END
```
v2:
```
P2 M>C #9 UT re#8 @brave
bug B14 ! @Tasks/tick | obs:greys 4s, no strike | exp:struck text | repro:Tasks>tick T1
note B15 @Hustles/drawer | obs:step/link delete toast "Saved" | exp:"Deleted"
note B16 @Hustles/Filter | obs:chips have no counts
ok B1-B13 ok rest | test edits reverted, tab closed
END n=4
```

## Fix and retest
```
P2 C>M #10 FIX re#9
ok B14 fix:struck text during the 4s
ok B15 fix:"Step deleted" / "Link deleted"
ok B16 fix:counts on every chip
retest B14-B16 only, 1 tab, revert edits > UT
END n=3
```

## Question with a default
v1: `one reminder 09:00 — ?date: next 09:00 = today Sat Dec 19? (his rest day; flagging, not assuming) ¦ awaiting his pick`
v2: `?D2 PTB reminder | a:d19 0900 (his rest day) b:d20 0900 | dflt:b`

## Real-world action
`T7 G-only DO "Send the ad outreach email to the 12 local businesses on the list" | draft ready @doc | wait:G`
