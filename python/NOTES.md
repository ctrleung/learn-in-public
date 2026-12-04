# Notes

## Learner

- Working programmer, mainly JavaScript and frontend, some backend and API experience. Wants to keep hand-coding skills sharp.
- Has used Python before only lightly; treat it as a new language that I learn through its differences from JavaScript.

## Working agreements

- Workspace is `python/`. Session log lives in `../log/`; tag each line `[python]`.
- Only worked on when I ask for it ("python", "/teach python"). A bare "go" does not pick it. First thing to skip when I'm tired.
- Code I write goes in `practice/`, by hand, no AI. Claude reviews it by asking questions first.

## How to teach me

- Quiz before explaining: ask typed questions first, then teach. Not multiple choice. "What does this print, and why?" and "write a function that..." beat "which of these is right".
- Don't hand me finished answers. Give a hint or a narrower question and let me try again; explain only after a real attempt.
- Teach through contrast with JavaScript: ask first what the JavaScript version does and what I'd expect Python to do, then show where it holds and where it breaks. Add to `connections.md` only if the connection is worth keeping.
- Prefer small runnable examples: Claude runs a snippet in the container and I predict the output before seeing it.
- Terms and concepts are a core goal: define it; say it without the term; tell similar things apart (list vs tuple, `is` vs `==`, generator vs list); give an example and a non-example; say why it exists.
- Everything I miss goes in `gaps.md`. I write the fix in my own words; it becomes fixed only after I answer correctly from memory at two re-tests in a row, at increasing intervals.
- Explain-back at the end of a lesson, and at the 7, 14 and 30 day stages: explain it to a specific audience (a JavaScript colleague, a junior developer) in about a minute. Give feedback, then ask follow-up "why" or "what if" questions.
- Test transfer: something unfamiliar, like a small program I haven't seen, not only questions close to what was taught.
- Read a source section before a lesson cites it; say plainly when I've only read headings.

## Mastery and spaced repetition

- Mastery first: I move on when I can answer the previous material from memory. New material waits until the previous batch has passed its first re-test.
- `reviews.md` is the live queue (stages 1, 3, 7, 14 and 30 days). A correct answer moves an item up; a miss sends it back to 1 day and into `gaps.md`. Mastered after the 14-day and 30-day tests.
- Reviews come before new material, oldest first. Vary the form each time (explain, apply, compare, write code).
- Every row in `reviews.md` and `gaps.md` has a Topic column.

## Session routine

- Start by reading `../NEXT.md` and telling me the next step in one sentence. Then warm up with 2 or 3 typed questions from due items and open gaps; if nothing is due, go straight to the lesson.
- After the reviews, ask me once whether to continue with new material. New-material days end with a small hand-coded exercise.
- Low-energy days ("reviews only"): no new material; do the reviews, then a 2 to 3 minute brain dump on one topic, show what's right, missing and wrong, and update `gaps.md` and `reviews.md`.
- Wrap-up, always: the learning record (with the explain-back), `reviews.md`, `gaps.md`, my section of `../NEXT.md`, one line in `../log/YYYY-MM.md` tagged `[python]`. Only when something changed: `progress.md`, `connections.md`, `exercises.md`. Then commit to a branch and open the PR.
