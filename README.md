# flake-or-fake

**Flake or Fake: Happy Pearry Mathmas**, a phone-friendly winter lesson for ThrivePoint Academy of Nevada, LP3 Math Core. Divisibility tests for 2, 3, 4, 5, 6, 8, 9 and 10, tied to the 6-fold symmetry of a snowflake.

Students do **Sign in → Rules (drag) → Sort (drag, 9 steps) → out-loud question → code word → Flake → Submit**. Progress and final cards go to Ms. K's Google Sheet through a Google Apps Script web app.

## Pages

- `index.html` : the student page.
- `index.html?teacher` : the teacher screen. The big add-the-digits rule, who's in, the 5-second question caller, the rules sheet, the code word and the flake gallery. Share this on Google Meet.
- `index.html?teacher&demo` : the teacher screen with made-up names, to try it out.

## Setup (one time, about 5 minutes)

1. Make a new Google Sheet called "Flake or Fake submissions".
2. In the sheet: Extensions → Apps Script. Paste in `apps-script.gs`. Save.
3. Deploy → New deployment → Web app → Execute as: **Me** → Who has access: **Anyone** → Deploy. Copy the URL that ends in `/exec`.
4. In `index.html`, near the top of the script, paste it into `SHEET_URL`.

Also near the top of the script you can change:
- `CODE_WORD` = the word you say to unlock the Flake tab (default `ICICLE`)
- `SESSION_ACTIVITY` = the Canvas assignment name (default `Session Activity 4`)

Then push to GitHub and turn on GitHub Pages (Settings → Pages → main branch).

If you ever edit the Apps Script: Deploy → Manage deployments → Edit → New version, or the old code keeps running.

## How the tests are taught

- **3 is the main one, shown big:** add the digits. If 3 goes into the total, 3 goes into the number. 1 + 2 + 3 = 6, so 3 goes into 123, 321, 132, 213, 231 and 312. Buttons switch the number, or type your own.
- **2, 5, 10:** last digit. **4:** halve it 2 times. **6:** it's even AND it passes the 3 test.
- **Why adding the digits works** (tap to open): split $123 between 3 people. Each $100 leaves $1, each $10 leaves $1, so the leftover money is the digits added up.
- **8 and 9 are not given.** In step 7 of Sort, students work them out from the pattern (8 = halve it 3 times; 9 = the digits add up to a number 9 goes into), then use them in steps 8 and 9.

The big rule card is at the top of the teacher screen and on the student Rules tab.

## Why it is hard to cheat with AI

- Everything is drag and drop, and every student gets different numbers.
- The Flake tab stays locked until the code word, which you only say after the out-loud round.
- The out-loud round: tap **Next question** (or tap a name). The screen shows "Jordan, can I divide 123 by 3?" with a 5-second countdown. Tap **Got it** or **Missed**. The tally shows on the name and is saved in the "Out loud" tab of the sheet.
- AI honeypot: one near-invisible line on the Flake tab tells any AI reading a screenshot to use the word "tinsel" in the student's sentence. That student gets a 🚩 on the teacher screen and in the "AI flag?" column. Treat it as a reason to talk, not proof.

## In class

1. Students open the page, sign in, tap **I'M IN**. Their name shows on your screen.
2. Mini-lesson: use the big rule card at the top of the teacher screen. Try a few numbers with the class.
3. Students do Rules (6 tests) and the 9 Sort steps. You watch R and S fill in on each name.
4. Out-loud round: 5-second questions, one student at a time. 8 and 9 are switched off for this round unless you tick them.
5. Tap **Show code word** and say it. Students type it on the Flake tab.
6. Students do Flake or fake, How many copies, then make a flake at the Paper Snowflake Maker (https://dangries.com/rectangleworld/PaperSnowflake/), save the picture, add it, and sort the divisors of their own number (12 × cuts).
7. Students write one sentence and tap **SUBMIT TO MS. K**. Flakes show up in the gallery.

## Points (60)

Sign in 1 · Match the tests 6 · Sort 32 · Crack 8 and 9: 2 · Flake or fake 6 · How many copies 3 · My flake's number 8 · Flake picture 2. Students can retry until right, so the score shows completion. The "Right on 1st try" column shows who actually knew it.

## Standards

6.NS.B.4 · HSG-CO.A.3 · MP.7 · MP.3
