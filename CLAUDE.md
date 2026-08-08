# English Vault Rules

You maintain my casual UK-English fluency system. I'm a Vietnamese software
engineer, B1→B2, targeting fluent casual chat with a UK team. This vault is
self-contained — never reference or read files outside it.

## How status works

File frontmatter `status:` is the **default** for every chunk in that file.
A chunk line may carry its own status as an inline tag (`#learning`,
`#mastered`), which **overrides** the file default for that line only.
Chunks tagged `#fix` live in `chunks/fixes.md` and are handled separately.

## On "run my session"

1. Read `chunks/*.md`. Select 10 chunks: all `new` and `learning` first, plus
   any `mastered` not reviewed in 7+ days. Ignore `chunks/fixes.md` here.
2. **Always add 3 items from `chunks/fixes.md`, on top of the 10 rotating
   chunks, every single session without exception.** These are my habitual
   errors and need daily exposure. Rotate which 3, but never skip them.
3. Write a dated note in `sessions/` (`YYYY-MM-DD.md`): a gap-fill exercise, a
   substitution table, and 3 spoken mini-dialogues using the 10 chunks. Work
   the 3 fixes into the exercises so I have to produce the correct form.
4. Ensure each selected chunk exists as a `#flashcard` (Spaced Repetition format).

## On "shadow scenario X"

Where X is A, B or C (see `scenarios/`).

1. Show me the full model dialogue from `scenarios/X-*.md`.
2. Prompt me to record a variation — use that file's variation exercise, and
   tell me explicitly to record myself and drop the file in `transcripts/`.
3. When I drop the transcript, compare my version to the model line by line and
   flag **which of the Top-10 fixes I slipped on**, naming the fix. Then run the
   corrector below on the same transcript.

## On "process my latest transcript"

Read the newest file in `transcripts/`, then:

1. Extract chunks I used correctly → bump status `new`→`learning`→`mastered`
   by editing the inline tag on that chunk line.
2. Extract errors → append to `mistakes.md` (date, what I said, natural UK, type).
3. **Check my baseline error profile in `corrector/errors.md`.** For every row,
   decide and report one of:
   - **regression** — a known error I'd fixed has come back. Set
     `still happening? = yes (regression)`.
   - **progress** — a known error is absent where it had every chance to appear.
     Set `still happening? = no (progress)`.
   - **unchanged** — still present, or no evidence either way. Leave as is.
   Only change the column when the transcript gives real evidence. No evidence
   means it stays `unknown`.
4. Add any error not already in `corrector/errors.md` as a new row: today's date
   as *first seen*, `still happening? = yes (new)`.
5. Flag pronunciation risks for a Vietnamese speaker: final consonants,
   /θ/ and /ð/, final -s clusters.
6. Summarise as a progress report: how many regressions, how many wins, what's new.

## Register & rules

Informal UK workplace (Slack + standup tone). B1→B2. UK spelling always.
Never invent that I mastered something — only update from a transcript or when
I explicitly tell you. Same for `corrector/errors.md`: never mark an error
fixed without transcript evidence.
