---
title: test it on a panel of buyers
ask: Test my idea on a panel of buyers
description: >-
  The consumer panel. Spins up a swarm of buyer sub-agents (default 100, --quick for 20) trained on the user's target
  customer, each with a different income, age, buying behaviour and objection, shows every one the same pitch, and
  runs the business through 100 buyer scenarios to see who buys, who doesn't, and why. Tallies the answers into buy
  rates by segment, the reasons people pass in their own words, what would flip a no, and price answers for
  founder-pricing. Use when the user says "would people buy this", "test it on customers", "run the consumer panel",
  "simulate buyers", "who is my customer", or "validate demand".
---

# Test it on a panel of buyers

**Needs the full install:** the scripts named here are not in this plugin. When the work needs one, tell the person it needs the full install: https://github.com/bmacbuilds/founder-skill

The craziest part of the pack. Instead of guessing whether people will buy, you
ask a hundred of them, each one a sub-agent playing a specific buyer drawn from
your target customer. You are the moderator. You never answer for a buyer.

What the user typed after `/founder-consumer`: `$ARGUMENTS`

## The tool

All bookkeeping goes through `panel.py` in this skill's folder:

```bash
python3 "<this command's folder>/panel.py" <command>
```

Below, `PANEL` means exactly that. If the path is not expanded, use the base
directory Claude Code printed for this skill. State lives in `founder/panel/`.

## Step 1: the target customer

Write `founder/customer.json` (shape: `customer.example.json` in this folder):

- `business`, and `target`: who the customer is, in one specific line.
- `segments`: 2 to 4 groups with a `share` and an `income` range [low, high].
- `behaviours`: 4 to 8 buying behaviours with a `share` and a `how` line
  (daily regular, deal hunter, reads every review, loyal to a competitor...).
- `objections`: the 4 to 8 doubts this kind of buyer really has.
- `habits` (optional): everyday context lines that make a buyer concrete.

Ground it in something real. Use what the user knows about their customers, and
if `/founder-competitors` ran, the complaints in `founder/competitors.md`. If the
user has real customer data (interviews, reviews, survey answers), prefer it to
your guesses and say which parts are guesses. Show the user the profile in a few
lines and let them correct it before you deal: a wrong customer makes the whole
panel wrong.

## Step 2: the pitch

Write `founder/pitch.md`: what a buyer would actually see. The product, the price,
where and how to get it, any opening offer. Three to six plain lines, no
superlatives, nothing the business cannot deliver. Every buyer sees exactly this.

## Step 3: deal and run

```bash
PANEL init --customer founder/customer.json --pitch founder/pitch.md --n 100
PANEL prompts
```

`init` deals the persona cards (same seed, same cards; the seed is recorded).
`prompts` writes one brief per buyer and lists them in waves of 10. For each wave,
send ONE message with one Agent tool call per buyer in that wave (the Agent tool
is called Task in older Claude Code versions):

- `subagent_type`: `general-purpose`
- `description`: `panel <id>`
- `prompt`: `Read <brief path> and follow it exactly. It is your whole brief.`

Wait for the whole wave before the next one. Claude Code runs about 10 tool calls
at once by default, so 100 buyers is 10 waves. After the last wave:

```bash
PANEL check      # lists missing or broken answers
PANEL prompts    # rewrites briefs for those only; run them once more
PANEL tally
```

If a buyer printed its JSON in its reply instead of writing the file (it happens),
file its own reply with `PANEL save <id>` and the reply on stdin; `save` refuses
anything that is not a valid answer. A buyer that fails twice is left out and
counted in the results. Never write an answer for a buyer yourself.

**Where you cannot start sub-agents** (an AI app or a chat without them), run a short panel of
12 yourself. It is the one place you answer for buyers, and you say so. A rerun costs nothing
here, so do not stop to ask first: run it, and offer to change the buyers or the pitch after.

1. Write the pitch (Step 2): only what the person said they offer, in plain lines. Add nothing
   to help it sell.
2. Deal 12 cards before any buyer answers: a name, an age, a segment, a buying behaviour and
   one doubt each. Deal by the shares (a 35% segment gets 4 of 12, and every segment and
   behaviour gets at least one) and hand out the doubts in the order listed, round and round.
   At least 4 of the 12 are hard to win: loyal to what they buy now, watching every dollar, or
   with little need for it. A panel of fans tells the founder nothing.
3. Answer for each buyer in turn, from its card and the pitch only. Most people do not buy most
   things: a buyer buys only when the pitch as written answers that card's doubt. Nothing the
   person hopes, and none of their earlier sales, goes into a buyer's answer.
4. The whole reply, in this shape:

```markdown
**The pitch:** <the lines every buyer saw>

1. <Name>, <age>, <segment>, <behaviour>. Doubt: <its doubt>. **Passes:** "<why, in their voice>"
2. <and so on to 12, a line each, **Buys** or **Passes**>

**<n> would buy, <m> would pass.**
- Why they pass: <the top reasons, with how many gave each>
- What would change the most minds: <the most repeated answer>
- One thing to change: <one sentence>

12 simulated buyers, played in turn by one AI. They are less independent than separate buyers,
so trust the reasons more than the count.

<One question: test that change on the same 12, or change the buyers or the pitch?>
```

   Nothing else in that reply: no profile, revenue table, new offer, name, board score or buy
   rate by segment.

Before a 100-buyer run, say what it costs in the person's own words and offer 20
for a first look: "All 100 buyers take about five times as long as 20, and five
times the usage." That is all you say about how it runs. Never the app's own words
in a reply: no "sub-agent", "agent call", "permission", "approval", "accept-edits",
key names such as Shift+Tab, or flags such as `--quick`. Say nothing about tools,
approvals or checks that did not run: do the check by hand and label it.

## Step 4: read it to the user

`PANEL tally` writes `founder/panel/results.md` and `results.json`. Give the user:

1. The headline: "40 buy · 60 pass" and the buy rate.
2. Who buys and who doesn't: the segment and behaviour rows that differ most.
3. Why they pass: the top three reasons with one quote each, as written.
4. What would flip a no: the most repeated answers.
5. One sentence on what to change before spending money, and which skill does it
   (pricing, offer, marketing).

If the person already sells this, say so beside the count: real sales outrank the
panel, which then only shows how the pitch reads to strangers.

## Step 5: when few buy, test the change

A panel that says no is where the offer gets better. When fewer than 1 in 4 buy, or
the person changes the offer after a run:

1. Change the pitch by what the most buyers said would change their mind, and only
   with something the person says they can offer. If you do not know, ask: one question.
2. Put the new pitch to the same buyers. Save it as `founder/pitch-2.md`, then
   `PANEL --dir founder/panel-2 init --customer founder/customer.json --pitch
   founder/pitch-2.md --n <the same n> --seed <the seed in founder/panel/panel.json>`
   and run it as in Step 3 with `--dir founder/panel-2` on every command. Same seed,
   same cards: only the pitch changed. In a chat, the same 12 cards.
3. Report before and after, side by side: "Before: 0 of 20 would buy. After, with a
   loaf to try and weeks you can skip: 6 of 20." Then who moved and why, and the
   reason that still stops the rest.

## Honest limits, say them once

These are simulated buyers. They are good at surfacing objections, segments and
wording you had not thought of, and bad at predicting real conversion: language
models lean agreeable, so treat the buy rate as an upper bound. Confirm the big
calls with real people (a waitlist, a pre-sale, a landing page with a price)
before signing anything. Do not present panel quotes as customer testimonials.

## The brief every buyer gets

`panel.py` fills the card into a fixed template (see `BRIEF` in the script): who
the buyer is (name, age, segment, income, buying behaviour, a habit, the doubt
that comes to mind), the pitch word for word, an instruction not to be agreeable
and not to invent facts, and the exact JSON to write: buys, purchases in the first
month, a reason code, the reason in their own voice, their main objection, what
would change their mind, and four price answers (too cheap, a bargain, getting
expensive, too expensive). Never edit a brief for one buyer.

## Output

`founder/customer.json`, `founder/pitch.md`, `founder/panel/` (cards, briefs,
answers, results). Next: `/founder-pricing` reads the price answers,
`/founder-offer` and `/founder-marketing` read the objections.
