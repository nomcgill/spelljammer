# Transcript pipeline

What Nolan expects when he hands an agent a session transcript. He records on Discord with the Craig bot, and passes over a raw text file with a name like `File-craig-XXXX-mix.md`. "Here's the transcript" means: run all of this.

## What comes out

| File | What it is |
| --- | --- |
| `transcripts/seasonN/sessionX-transcript.md` | The raw text with a short header, minus private conversation |
| `transcripts/seasonN/sessionX-summary.md` | The readable account. The file to open first later |
| [`season2/session-notes.md`](../season2/session-notes.md) | The permanent session log, written **after** Nolan answers the questions |

## Steps

1. **Check it is complete, before anything else.** A full session runs about 100 to 135 KB. Confirm there is a recap, initiative or real play, and an ending. If it is short or stops mid-chat, **stop and tell Nolan.** Do not write up a session from a fragment, and do not fill the gap from the plan.
2. **Check the date and number.** Use the night the session started. It often runs past midnight. If the file, the plan and Nolan disagree, say so.
3. **Save the raw transcript** under the name above. Copy the header from [Session 8](season2/session8-transcript.md): no speaker labels, link to the summary, recording ID. Never correct the raw text. The only thing to remove is private conversation (see Rules).
4. **Read all of it**, in chunks. The important things are often said in passing, or after the game ends.
5. **Compare three sources:** the transcript, the session plan, and what Nolan has already confirmed in chat. The plan is **not** evidence that something happened.
6. **Write the summary** using the template below.
7. **Ask Nolan the questions.** Ten at most, most important first, in plain language. Do not ask anything the transcript or the repo already answers.
8. **After he answers**, replace the questions with the answers. Do not keep both. Then update the session log, characters, NPCs, items, ships, locations, [threads](../plot/threads.md), [timeline](../plot/timeline.md), [open questions](../plot/open-questions.md), the encounter list, and "Where the campaign stands" in the [README](../README.md).

Do not start the next session's plan unless he asks.

## Summary template

1. **Header:** date played, where it ended, the plan it ran from, how complete the recording is
2. **The short version:** five to eight bullets Nolan can read in a minute
3. **Where everyone is now:** each PC, crew member, NPC and ship
4. **What happened:** scene by scene. For fights, the turning points, big rolls and good lines, not every swing
5. **Loot and resources:** who has what, what was spent
6. **What the players learned**, and what they still don't know
7. **Good lines and jokes worth calling back**
8. **Plan vs table:** what changed, what was skipped and can be reused
9. **Questions for Nolan**

## Rules

- **Never invent.** Mark a guess about who spoke or what was said with **[?]**. Mark a missing fact `[unconfirmed]`.
- **Nolan's corrections win** over the transcript. The transcript wins over the plan.
- **Keep secrets marked.** Say clearly when the players don't know something.
- **Table talk is not canon** unless Nolan says so.
- **Leave real life out of the summary.** This repo is public. Keep scheduling and rules talk. Leave out anything personal about the players or their families. Cut private conversation from the saved transcript, mark each cut, say so in the header, and tell Nolan. He keeps the full original.
- **No git.** Edit files only. Nolan handles add, commit, push and pull unless he asks.
- **Report on the story**, not on which files changed.

## Reading the raw text

No speaker labels. Repeated-phrase loops are recording errors, not real.

| Person | Plays | Usual clues |
| --- | --- | --- |
| **Nolan** | DM, all NPCs | Narration, rules calls, read-aloud |
| **Brad** (Bradley) | Korran | Captain's orders, Faerie Fire, Mirror Image, sneak attack |
| **Nicole** | Lucy | Eldritch Blast, Fireball, food-themed spell names, Luck dice |
| **Drew** | Pip | Rage, warhammer, ballista |
| **Matt** | Greenish Brownspot | Rifle and musket, Hunter's Mark, navigation |

| Transcript says | It means |
| --- | --- |
| Corrin, Corin | Korran |
| Piff | Pip |
| Captain Brass | Brask |
| Greener | Greenish |
| thrykeen, ride cane | Thri-kreen |
| shimitar | scimitar |
| blister | ballista |
| autonome | autognome |
| Brass | Brask |
| Gorham | Gorrum |
| Bryking, Riking, Thry King, Thrakeen, "the threat" | Thri-kreen (Skath) |
| Triple double T's, the door, Doar, Dolmar | The Dohwar triplets |
| Tilt Tech | Tilptek |
| Varro and dog | Varrow and Daughters |
| raw talk expanse | Ral'taka Expanse |
| Santa's awake | Sienna's awake (Matt's baby) |

Add new ones here as they turn up.
