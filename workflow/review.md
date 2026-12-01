# Review

Every stage's output is reviewed independently before a person is asked to approve it. Authors can't see their own gaps, because they know what they meant. A reviewer knows only what is written, which is also all the next stage will know.

## Who reviews

A separate agent with a fresh context, never the author continuing in the same conversation. The reviewer is given the app folder and the stage, and nothing of the author's reasoning or summary.

## What to read, in this order

1. `workflow/conventions.md`
2. The stage's playbook in `workflow/stages/`, especially its checklist
3. The app's `profile.md`
4. The approved upstream artifacts the playbook lists under *Needs*
5. The artifact under review

Read the artifact last. That way you know what it should contain before you see what it does contain.

## What to check

**Against upstream.** Is everything upstream requires carried through, and is there anything here that upstream doesn't support? Work outwards from the upstream IDs: for each one, find where this artifact deals with it. Then work backwards: for each item here, find what upstream item justifies it.

**Against the checklist.** Every item in the stage's checklist, answered yes or no with the evidence.

**Mechanically.** Some checks must be done by searching the files, not by reading and remembering: that every ID is defined once, that no reference points at an ID that doesn't exist, that coverage is complete (every scope item has a story, every criterion has a test case, and so on — the stage checklist says which). Record the search you ran and what it returned.

**As the next reader.** Finally read the artifact as the author of the next stage would. Could you do that job from this text without asking anyone? Each place where you would have to guess is a finding.

## Findings

A finding is **blocking** if, left as it is, it would make a later stage produce wrong work: something wrong, missing, contradictory, untestable, unbuildable, untraceable, or invented without a source. Everything else worth fixing is **non-blocking**. Style preferences are not findings.

Each finding says where (ID or heading), what is wrong, what it conflicts with (an upstream ID or a checklist item), and what would fix it. Report only what you verified in the files, and quote the text. If you suspect a problem but can't confirm it from the files, put it as a question, not as a finding.

## Verdict

- **pass** — no blocking findings
- **changes needed** — at least one blocking finding

Add up to five points under *What the approver should look at*: places where a human judgement is involved. A trade-off the author made, an assumption that carries a lot of weight, a spot where the artifact follows upstream correctly but upstream itself looks doubtful.

## Output

Write `reviews/<nn>-<stage>-review-<round>.md` from `workflow/templates/review.md`. Don't edit the artifact under review or any other file. Hand back the verdict, the number of blocking and non-blocking findings, and the path of the review file.

## Later rounds

In round 2 and after, check that each blocking finding from the previous round was fixed or convincingly answered in the *Author response* column, and that the changes didn't break something else. Don't reopen points that were settled. If you find a new blocking problem in a part that didn't change, report it — it is real even though it was missed earlier.

## Delta reviews

After change control you are given a `DEC` entry. Review the parts that reference the affected IDs, and confirm that nothing outside them changed.
