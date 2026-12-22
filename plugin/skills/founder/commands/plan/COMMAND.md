---
title: write the business plan
ask: Write my business plan
description: >-
  Your business planner. Compiles everything the other founder skills wrote (the board's verdict, the competitors, the
  buyer panel, pricing, the offer, the CFO's numbers, marketing, brand, operations and the launch plan) into one
  business plan with a verdict at the top that is computed from the numbers, never written by hand: Profitable, Not
  yet (with the failing numbers) or Incomplete. Adds an executive summary and a one-page version for a partner, lender
  or investor. Use when the user says "write my business plan", "put it all together", "is it profitable", "give me
  the plan", or at the end of the founder pack.
---

# Write the business plan

**Needs the full install:** the scripts named here are not in this plugin. When the work needs one, tell the person it needs the full install: https://github.com/bmacbuilds/founder-skill

The last step. One document a founder can act on, or hand to a partner or a
lender, built only from what the pack found.

Tool in this folder:

```bash
python3 "<this command's folder>/compile.py" --dir founder
```

## In a chat with no files: one screen, then stop

Steps 2 to 4 write files. In a chat there are none, so never write them into the reply:
nobody reads a 1,500-word plan on a phone. Work Step 1's four checks by hand, reply with
this and nothing else, in 200 words or fewer, and stop:

```markdown
**Verdict: <Profitable, Not yet or Incomplete>.** <One line on what that means.>

1. <✓ or ✗> Each <unit> earns <price> - <what one costs> = <what is left>.
2. <✓ or ✗> Year 1: <the sum, on their numbers> = <operating profit or loss>.
3. <✓ or ✗> Break-even is <n> a <week>, and you can make <capacity>.
4. <✓ or ✗> People buy: <the sales they report, or the panel's count, or "not tested yet">.

Checked by hand, not by the tool. Not counted: <their own pay, tax, any cost they did not give>.

**This week:** <the one thing to do>

Not done yet: <every command that has not run, in one line>

<One question: the full plan, the half-page summary or the one-pager?>
```

"Write my business plan" gets this one screen first. The summary (Step 2), the full plan
(Step 3) and the one-pager (Step 4) are each a later reply, written only when they pick it.
Never in this reply: a summary, a table, a price they did not ask about, an hourly-pay or
risk table, a 90-day plan, a second "final" verdict, or a section for a command that has
not run.

## Step 1: see what is there

```bash
python3 "<this command's folder>/compile.py" --dir founder --check
```

prints the verdict and each check. The checks, all computed:

1. Each unit earns money before fixed costs (`founder/numbers.json`).
2. Year 1 makes an operating profit.
3. The break-even fits inside capacity, if a capacity was given.
4. People buy. **Sales the person reports outrank simulated buyers.** When people
   already pay for this, write it in `founder/numbers.json` in their own figures,
   `"sales_now": {"units": 20, "per": "week", "price": 9}`, and that is the check: it
   passes when what they sell now reaches the break-even, and its line gives both
   numbers. The panel is then a note on the pitch, never a failed check. With no
   sales yet, the check is the panel: enough simulated buyers buy
   (`founder/panel/results.json`; default bar 25%, change it with `--min-buy-rate`
   and say why). If the offer changed and was retested, check the run on the offer
   they are going with: `--panel founder/panel-2`. A panel one AI played in turn in
   a chat is a note too: it never passes or fails the check.

The verdict needs three things: the price, what one unit costs and how many sell.
When the person gave them, here or in an earlier message, write
`founder/numbers.json` from them as `/founder-cfo` Step 1 says and carry on. With
one missing, the verdict is Incomplete: ask for that one. When the one missing is
how many sell, never ask what they hope for or want the plan to count on: a wish is
not a sale. Name the smallest real sale that answers it, and ask them to bring back
its result: "Sell your first ten loaves, then tell me how many sold and at what
price. I'll finish the verdict from that." When they report it, write it as
`sales_now`, work the four checks again and give the verdict. Their own pay and their
tax are not checks: one line under the verdict says they are not counted.
List the other missing sections with the skill that fills each. Do not fill a
missing section yourself from guesses.

## If you cannot run code here

Work the same four checks by hand, from the person's own numbers, and show the sum
behind each: "Each loaf earns $9.00 - $2.55 = $6.45." Say once "checked by hand, not
by the tool". Every other figure you give (a what-if, how many customers they must
keep, a payback) shows its sum the same way, or is left out: "30 x $4.00 = $120 a
week now; $120 / $4.75 = 25.3, so keep 26 of your 30." A number they must reach is
rounded up, never down. The verdict is the one word the checks give: Profitable when
every check with data passes, Not yet when one fails, Incomplete as above.

The full plan, when they ask for it, is what `compile.py` would write: the verdict and its
checks, the key numbers, the idea, each section whose command ran, and the "Not done yet" list.

## Step 2: the summary

Write `founder/summary.md`, half a page, plain words:

- What the business is and who it is for, in two sentences.
- The verdict and the three numbers behind it (margin, break-even, year 1).
- What the buyer panel and the board agreed on, and where they disagreed.
- The biggest risk and what will be done about it.
- What the founder needs to start (cash from the CFO, the first test from launch).
- The one thing to do this week.

If the verdict is Not yet, the summary leads with what has to change and which skill
changes it. Never soften a failing check.

## Step 3: compile

```bash
python3 "<this command's folder>/compile.py" --dir founder
```

writes `founder/business-plan.md`: title, the verdict and its checks, the key numbers
table, the idea, then every section the pack produced (summary, board, competition,
panel, pricing, offer, numbers, marketing, brand, operations, launch), and what is
not done yet.

## Step 4: the one-pager

Write `founder/one-pager.md` for someone deciding in two minutes: the problem, the
customer, the offer and price, the numbers table, the evidence (panel result,
competitor gap, any real test), what the money is for, and the ask. Same numbers as
the plan, word for word.

## Rules

- One verdict, in one of three words: Profitable, Not yet or Incomplete. It comes
  from `compile.py`, or from the four checks worked by hand where code cannot run.
  Never a second verdict beside it: no "GO", no "promising", no score. What you make
  of it goes under the verdict as plain advice. Never round a failing number into a
  passing one.
- Say once, clearly: the panel is simulated buyers and the numbers are projections;
  real customers and real quotes confirm them. Not financial, legal or tax advice.
- If the user wants a PDF or a deck, offer to export the plan, but keep the
  markdown as the source of truth.

## Output

`founder/summary.md`, `founder/business-plan.md`, `founder/one-pager.md`. Then give
the user the verdict in one line and the one thing to do this week.
