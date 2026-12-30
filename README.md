# Which Fishwife tin is for whom?

**A product marketing case study: giving each of Fishwife's 16 tins one clear job, so a shopper can pick one.**

**[See the page](https://sadiegberg.github.io/fishwife-brand-study/)**

![The 16 tins on a shelf, sorted by job](shelf.jpg)

This is an independent project, not work for Fishwife. The tins were drawn for this page and are not Fishwife's artwork.

## The problem

People like Fishwife's tins, but the product pages don't help anyone choose.

- **The pages sound alike.** Fifteen of the 16 carry the same block of features. Three of the four albacore tunas share the same serving ideas.
- **Beginners get stuck.** The FAQ's first pick for newcomers is sold out until early 2027. Its other single-tin pick costs $40 for three.
- **Customers talk about eating it.** About 61% of recent reviews mention taste and 25% mention food they ate it with. About 1% mention sourcing, which almost every page explains.

## What I made

- **A shelf** of all 16 tins sorted into seven jobs, such as "First try" and "Quick lunch". Tap a tin to see who it's for and what customers say.
- **One line for each job**, as a simple message guide.
- **Two rewritten product pages**, shown next to a summary of the current ones.
- **A voice quiz** that matches a person to a tin. An AI interviewer asks questions out loud, follows up on the answers, and explains the match using the person's own words.

## The quiz

The live conversation needs AI and voice services, so it runs only inside Claude. The page shows a recording of me taking it, plus an example result from a made-up person.

[![My quiz result: The Enthusiastic Storyteller](docs/quiz-demo.jpg)](https://sadiegberg.github.io/fishwife-brand-study/#quiz)

**[Watch the recording](https://sadiegberg.github.io/fishwife-brand-study/#quiz)** (5 minutes, with sound). You'll hear the interviewer; my answers are silent and appear on screen. The interviewer's voice was recorded separately and added afterward.

The questions, tin characters and rules for the AI are in [`docs/quiz.js`](docs/quiz.js). A quote appears in a result only if the person really said it. The characters are invented for this project, and the result is for fun, not a personality assessment. The format was inspired by Listen Labs' personality test.

## Limits

- The jobs are my proposal, not Fishwife's. Tuna in Olive Oil and Gold Label rest most on my own judgment.
- The reviews come from Fishwife's own site, so they lean positive.
- I read up to 45 of the newest reviews for each tin and counted keywords, so the shares are approximate.
- Prices and stock are from December 29, 2026.

## Files

| File | What it is |
|---|---|
| `docs/index.html` | The page |
| `docs/quiz.js` | The quiz questions, tin characters and AI instructions |
| `docs/quiz-demo.mp4` | The recording of me taking the quiz |
| `data/tins.csv` | Price, size, review counts and stock for each tin |
| `data/review_tags.csv` | 720 review entries (698 different reviews) with stars, month and theme codes. No names or review text |

Theme codes: V taste, R eaten with food, Q quality, T straight from the tin, H health or protein, C price, P packaging, G gift, S sourcing, N new or surprised, F not fishy. The "new or surprised" count is the least reliable.

The page is live at <https://sadiegberg.github.io/fishwife-brand-study/>.
