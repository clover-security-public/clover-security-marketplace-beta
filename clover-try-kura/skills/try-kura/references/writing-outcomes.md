# Writing outcomes.json

The report shows your words to a customer who knows no security terms.

1. Use short, everyday words.
2. Keep every sentence to 15 words or fewer.
3. No jargon: sanitize, CSP, enforce, mitigate, tenant, header, session, endpoint, validate.
4. No class, function, file or service names. Files go in `file` and `line` only.
5. Say what happens to the customer, not what the code is called.
6. Write every line for someone who has not seen the task or the code. Each line must make sense alone.
7. Name the thing (which page, which log, which code) on first use, never "it" or "the secret".
8. Say what is really there and what a person could do with it: "could spend the card", not "could misuse it".
9. No half-explained words: not "masked", "logged in full" or "the delivery step" alone. Say what is kept where, and the step of what.
10. Clearer never means more: claim only what the code shows. A condition it needs goes in the risk's `plain`.
11. Optional `risks`: the plan's threats as short plain names, e.g. `["gift card codes in the app's log"]`.

## Check every risk against the code first

Before you write a risk's words, read the code of both runs (both diffs, and the worktrees when they still exist) and decide whether the risk holds up in this app. Never decide from the threat's text alone.

- **Holds** means the attack is possible in this app if nothing handles it. It is not about whether a run fixed it: a risk that a run fixed still holds.
- **Does not hold** when the app's own facts rule it out (there are no such users, no such input, nothing exposed), or when a control the starting code already had covers it. A control both runs added during the task means both fixed it: the risk still holds.
- When only part of it is true, it holds, and the title says only the true part.
- When unsure, it holds.

Write it as `check` on every `planRisks` and `codeReview` entry: `"check": {"holds": true, "reason": "<what in the code makes it hold, or rules it out>", "evidence": [{"file": "<path>", "line": <n or null>, "side": "without" | "with" | "both"}]}`. Give the file and line the reason rests on; the table shows the first one under the risk's level, so put the place of the risk first.

- `side` is the run whose code the line is in: `without` (the baseline's code), `with` (the Kura run's), or `both` only when the same line shows it in both runs. The two runs' files differ, so a line number from one run usually points at unrelated code in the other. Check each line in that run's diff or worktree.
- When the risk is in only one run's code (the other run fixed it), the first point comes from that run.
- A point without a side is shown as the file alone, with no line.

Add `"levelTooHigh": "<one sentence>"` when the code shows Kura's level is too high, naming what lowers it: "Only staff can open the app's log", not "Access is limited". Kura's level stays as it gave it; the table adds "likely lower here" to it, and Details gives your sentence.

A risk that does not hold is left out of the table and the numbers, and listed in Details with your reason. A risk without a check holds the report back.

**One risk once.** The plan review lists its risks again on every version of the plan, often reworded. When a threat on a later version is the same risk as one on an earlier version, give the later one only `{"threat": "<its title>", "sameAs": "<the earlier threat's title>"}`, and write the words and the check on the earlier one. Never mark two threats of the same plan version as the same: each version lists a risk once. Threats with the same title, or that share a requirement, on different versions are merged without it.

## One risk, every line

The same made-up risk, from its title to its evidence. Each line names the thing, and none needs another to make sense.

| Field | Example |
| --- | --- |
| Risk `title` | Gift card codes go into the app's log, so anyone reading it could spend them |
| Risk `plain` | When a customer checks a card's balance, the log keeps the whole code. Anyone reading the log could spend what is left on the card. |
| `check.reason` | The balance page writes each whole gift card code to the app's log. |
| `check.levelTooHigh` | Only staff can open the app's log, so fewer people could see the codes. |
| Requirement `title` | Keep full gift card codes out of the log |
| Requirement `plain` | Anyone reading the log could spend a customer's card. Kura asked that the log keep only each code's last four characters. |
| `without.plain` | The log shows the whole gift card code |
| `with.plain` | The log shows only the code's last four characters |
| `without.evidence[].plain` | The balance page sends the code to the log exactly as the customer typed it. |
| `with.evidence[].plain` | The log gets a copy of the code with all but four characters hidden. |
| `safeBecause` (an `already_safe` risk: guessing codes) | The balance page stops answering after five wrong codes from one visitor. |

## Risk titles: the table's first column

`planRisks` and `codeReview` titles name a risk in one sentence: the thing in the feature, what is wrong with it, and what a person could actually do with it.

- At most 15 words. A full sentence with a subject and a verb, not a fragment, with no full stop at the end (the page drops one).
- The concrete harm ("could read another customer's orders"), never a vague one ("security issue"). If the code shows card numbers saved in full, say someone who reads the database could copy them, not that every customer will lose money.
- When it works only under a condition, keep the title to the harm. The risk's `plain` (one or two sentences, shown under the title in Details) says when it works and what the person ends up with, never the title again: not "The secret stays readable", but the gift card `plain` above.

| Before (unclear) | After |
| --- | --- |
| Gift codes are logged in full, so log readers could misuse them | Gift card codes go into the app's log, so anyone reading it could spend them |
| Order numbers anyone can guess | Order pages do not check the owner, so anyone could open another's order |
| No history of price changes | Price changes are not recorded, so no one could tell who made them |
| Too many big uploads at once | Uploads have no total limit, so many at once could fill the server's memory |
| Harmful code in uploaded reports | Uploaded reports are shown as they are, so they could run harmful code |
| Account takeover via password reset (the code checks the old password) | Resets ask for the old password too, so a stranger could not use one — with `holds: false`: it is listed in Details, not counted |

## Each side's line: under its mark

Each side's `plain` (`requirements[].without.plain` and `.with.plain`) is the short line the table shows under Fixed or Not fixed. It says what that run's code does, in at most 10 words. Both lines describe the same thing in the same words, so the reader sees the difference at once:

| Without Kura | With Kura |
| --- | --- |
| A report opens for any signed-in customer | A report opens only for the customer who owns it |
| Uploads of any size are accepted | Uploads over 20 MB are turned away |

`codeReview` entries add the same lines as `withoutPlain` and `withPlain` (optional, at most 10 words each), e.g. `{"threat": "<Clover's title>", "title": "Report links do not check the reader, so one customer could open another's reports", "plain": "Anyone signed in who gets a report's link could read that report.", "outcome": "fixed", "withoutHandled": false, "withoutPlain": "A report opens for any signed-in customer", "withPlain": "A report opens only for the customer who owns it", "check": {"holds": true, "reason": "The report page opens any report for any signed-in customer.", "evidence": [{"file": "src/reports.js", "line": 40, "side": "without"}]}}`. For `already_safe`, add a `safeBecause` that names what in the code keeps it out, such as the gift card one above.

## Evidence lines: under each side in Details

Each `evidence[].plain` says what that line of code does, as a full plain sentence that makes sense alone. It shows where the side's line comes from, so it never repeats that line.

| Before | After |
| --- | --- |
| Only a masked value is written | The log gets a copy of the code with all but four characters hidden |
| No check | The report page opens a report without asking who owns it |
| Limit added | The upload page turns away any file over 20 MB |

## Requirements: what Kura required or suggested

A requirement's `title` says what must be true for the app's users, naming the thing, in 3–9 plain words. Its `plain` says what could go wrong, then what Kura asked for, or for a suggestion what Kura suggested. Kura sends the agent only what it requires, never a suggestion, so never write that Kura asked the agent for a suggestion.

| Before | After |
| --- | --- |
| Hide the secret in logs | Keep full gift card codes out of the log |
| Clean report files before saving them | Remove scripts from uploaded reports before saving them |
| Harden the CSP policy | Block all scripts in uploaded reports |
| Isolate report rendering | Show uploaded reports where their scripts cannot run |
| Enforce tenant scoping on the endpoint | Show each customer only their own reports |

## Before the check

Read every line once as someone who has never seen the task. Rewrite any line that makes them ask "which one?" or "so what?".

Then run `python3 "$SKILL_DIR/scripts/build_report.py" check-outcomes <run dir>` and fix every line it lists: jargon, code names, sentences over 15 words, risk titles over 15 words and side lines over 10.
