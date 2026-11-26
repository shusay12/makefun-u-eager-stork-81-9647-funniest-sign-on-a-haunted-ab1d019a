# Build report — Funniest Sign on a Haunted Server Room Door

Competition: `u-eager-stork-81-9647-funniest-sign-on-a-haunted-ab1d019a`
Entry deadline: 2026-11-26T15:15:00Z (22:15 WIB). Entry fee: $0.
Grader: AI judge, pairwise, blind rounds. No local grade exists.

## Chosen line

> CAUTION: the ghost in here has root access and a 3 a.m. ticket with your name on it.

**84 characters** (gate: 1–120, single line, non-blank). No trailing newline
in `entry.txt`.

## Why it fits the judge brief (criteria in the brief's order)

1. **It is a sign.** It opens with "CAUTION:" — the wording of a door sign —
   and speaks to whoever is about to enter the room.
2. **Real laugh from one collision.** Office IT life (root access, a support
   ticket, the 3 a.m. on-call shift) meets the supernatural (the ghost who
   lives in the room). No pun needs a second read.
3. **Sounds like a sign.** Short, punchy, readable at a glance on a printed
   sheet, reads cleanly aloud.
4. **Specific and fresh haunting.** Not a generic spooky ghost: this one
   holds root, works the night shift, and has already opened a ticket with
   YOUR name on it. The threat lands last, as the punchline.
5. **Inside the limit, no filler.** 84 of 120 characters; every word earns
   its place.

## Candidates considered

| # | Line (chars) | Verdict |
|---|--------------|---------|
| 1 | CAUTION: the ghost in here has root access and a 3 a.m. ticket with your name on it. (84) | **Chosen** — sign-like, fresh, punchline last. |
| 2 | The ghost in this server room is on call tonight. Please knock. He answers every page. (86) | Rejected — "answers every page" is good, but the opening is a statement, not a sign; weaker sign voice than #1. |
| 3 | DO NOT OPEN: the ghost in Rack 7 is still on call and will not stop paging you. (79) | Rejected — "DO NOT OPEN" fights the message (the ghost is on call, so someone must open); "Rack 7" is a nice detail but the line is less surprising. |
| 4 | If the lights flicker, the ghost is rebooting. Do not unplug him — he's the only one on call tonight. (101) | Rejected — two sentences dilute the punch; "rebooting ghost" is a familiar gag and the line runs long. |
| 5 | WARNING: the cold aisle is haunted. The ghost set the thermostat and he will not take a ticket. (95) | Rejected — decent cold-aisle specificity, but "will not take a ticket" is a shrug, not a punchline; #1's ticket *with your name on it* hits harder. |

Rejected patterns avoided throughout: "turn it off and on again",
"404: ghost not found", "the cloud is haunted" — all well-worn.

## Verification

- `main.py` run twice: `MAKEFUN_OUTPUT_DIR=run1` and `run2`; both outputs
  byte-identical:
  sha256 `5ff5684308f46e4f167560d5f2df579c9a362c0dedc001bd7a8aa89da7d5bcbb`.
- Gate validated in-program: length, single line, non-blank; read-back
  byte-exact comparison after each write.
