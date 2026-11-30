# Metadata — Default-for-testing/create_randomised_stack_assessing_understanding.xml

Running record of every agent (and user) action on this question that
isn't the XML itself: the reasoning, findings, improvement notes, and
reference lookups behind each change. Entries are appended in order,
newest at the bottom. The XML changes themselves are recorded by git —
this file holds the substance and meaning behind them, not the diffs.

## Entry 1 — planner · plan locked (2026-11-30T11:21:44)

**Reference files fetched:**
- Specialist_tools/Venn_diagrams.md
- Specialist_tools/JSXGraph/Binding.md

**Reference files recommended by Planner:**
- Specialist_tools/Venn_diagrams.md
- Specialist_tools/JSXGraph/Binding.md
- Authoring/Potential_response_trees.md
- Authoring/Feedback.md
- CAS/Random.md

```text
GOAL (non-negotiable): Assess understanding of set operations: given a randomised expression in A, B, C, the student shades the matching regions of an interactive three-set Venn diagram. Question name "Set operations", default grade 1.

STRUCTURE (non-negotiable): Single part. One JSXGraph Venn diagram of three sets A, B, C inside a universal set U, with eight independently clickable regions (A only, B only, C only, A∩B only, A∩C only, B∩C only, A∩B∩C, and the outside region within U). Clicking toggles shade/unshade. Initially nothing is shaded. The state is stored as an 8-element 0/1 list in a hidden input (must-verify and validation display off); the grading is done only in Maxima. General Feedback is a graphical worked solution: static inline SVG Venn diagrams showing the intermediate sub-expressions and the final shaded region.

RANDOMIZATION (negotiable): Expression uses each of A, B, C exactly once, with two binary operations (each union or intersection) and one or two complements. Complements are written ^C (e.g. A^C ∪ (B ∩ C)^C is not allowed to be wholly complemented). Complements may apply to a single set or to the inner bracketed compound (two sets joined by one operation), never to the whole expression. Templates are of the form (X op1 Y) op2 Z or X op2 (Y op1 Z), with the letters permuted randomly, op1/op2 drawn from union/intersection, and then one or two complement placements chosen from: on a single set, or on the bracketed pair. Exclude any variant whose answer is empty or the whole of U, and avoid duplicates of the same shading pattern when drawing. The correct shading is computed from the expression by evaluating each of the 8 regions as a membership pattern (0/1 for each of A, B, C), so it is never typed by hand. The question note records the expression and the region pattern.

ANSWER TESTS (negotiable): All-or-nothing: score 1 only if the set of shaded regions equals the correct set exactly, else 0. Compute the missing regions (correct but not shaded) and the extra regions (shaded but not correct) to choose the feedback branch. Form only: not applicable; full marks need the exact set of regions. An empty submission counts as wrong (all regions missing).

FEEDBACK (negotiable): Correct: brief confirmation. Three distinct wrong-answer branches, all scoring 0: (1) only missing regions: "Some regions that belong to the set are not shaded yet"; (2) only incorrectly shaded regions: "Some shaded regions do not belong to the set"; (3) both: "Some regions are missing and some shaded regions should not be". Hints do not name the specific regions. Likely mistake worth noting: a complement applied to a single set instead of the whole bracket, which yields the wrong pattern; covered by the generic branches. Worked solution: step-by-step diagrams (inner bracket, its complement or union/intersection, the other terms, then the final result) with a short text naming each step.

PRT/QTEST SUGGESTIONS: (1) the correct pattern: full marks, "correct" feedback. (2) empty pattern [0,0,0,0,0,0,0,0]: 0 with the missing-only feedback. (3) the correct pattern with one region added: 0 with the extra-only feedback. (4) the correct pattern with one region removed: 0 with the missing-only feedback. (5) one region removed and a different one added: 0 with the both feedback. Run these on at least two seeds.
```

## Entry 2 — author · build round 1 (2026-11-30T11:25:55)

**Reference files fetched:**
- (none)

```text
STACK API check: PASSED after 1 attempt(s).
Retriever gave the Author: Specialist_tools/Venn_diagrams.md, Specialist_tools/JSXGraph/Binding.md, Authoring/Answer_Tests/Grading_recipes.md, Authoring/Potential_response_trees.md, CAS/Random.md, STACK_question_admin/Testing.md, Authoring/Inputs/Input_options.md
```

## Entry 3 — planner · review (2026-11-30T11:29:50)

**Reference files fetched:**
- (none)

```text
Review decision: APPROVE (keep_draft=True, plan_changed=False)
```

## Entry 4 — planner (2026-11-30T11:30:06)

**Reference files fetched:**
- (none)

```text
Wrote the current-state plan description for the approved, merged question.
```

