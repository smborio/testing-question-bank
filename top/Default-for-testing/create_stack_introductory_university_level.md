# Metadata — Default-for-testing/create_stack_introductory_university_level.xml

Running record of every agent (and user) action on this question that
isn't the XML itself: the reasoning, findings, improvement notes, and
reference lookups behind each change. Entries are appended in order,
newest at the bottom. The XML changes themselves are recorded by git —
this file holds the substance and meaning behind them, not the diffs.

## Entry 1 — planner · plan locked (2026-12-02T18:07:40)

**Reference files fetched:**
- (none)

**Reference files recommended by Planner:**
- Authoring/Inputs/Matrix_input.md
- Authoring/Answer_Tests/Grading_recipes.md
- Authoring/Inputs/Input_options.md
- CAS/Matrix.md

```text
GOAL (non-negotiable): Construction task, introductory university linear algebra. The student constructs two 2x2 real matrices A and B with no zero entries, det A = p, det B = q, and A+B singular. It tests that the determinant is not additive and that a matrix can be built to meet several conditions at once. Any valid construction is accepted.

STRUCTURE (non-negotiable): Two matrix inputs, A then B, stacked vertically with clear labels, round parentheses, compact validation feedback, usable on desktop and mobile. Both are graded together on five independent criteria: A has no zero entries 10%; det A = p 20%; B has no zero entries 10%; det B = q 20%; A+B singular 40%. Each criterion is scored independently of the others, so A+B singular is graded even if A or B has a zero entry or a wrong determinant.

RANDOMIZATION (negotiable): p and q are distinct non-zero integers drawn from -5..5 (p is not equal to q).

ANSWER TESTS (negotiable): Entries may be integers, fractions or exact irrational expressions (surds) and anything that simplifies to an exact real number. Reject as invalid input: decimals, free symbols, complex entries. Zero-entry check: every entry of the matrix is non-zero after simplification. Determinants are compared exactly with p and q. Singularity: det(A+B) = 0 exactly. Full marks need the properties to hold, not a particular matrix.

FEEDBACK (negotiable): No feedback at all for a criterion that is met. Only an unmet criterion produces a message.
- A has a zero entry / B has a zero entry: a message saying that matrix has a zero entry.
- det A is not p / det B is not q: a message stating the determinant the student actually obtained and the required value.
- A+B not singular: a message stating that det(A+B) is not 0, with the value obtained.
Silent marks: not allowed (each lost mark has a message).
Worked solution (general feedback): one systematic construction, adapted to p and q. A = (1, 6; 1, 6+p) and B = (-1, 6; -1, 6-q). Then det A = (6+p) - 6 = p and det B = -(6-q) + 6 = q. A+B = (0, 12; 0, 12+p-q) has a zero first column, so it is singular. No entry is zero because |p| and |q| are at most 5. It states that other constructions and methods are equally valid.

PRT/QTEST SUGGESTIONS: Correct pair as in the worked solution. A correct pair with a fractional entry. A correct pair with a surd entry, for example A = (sqrt(2), sqrt(2); 1, 1+p/sqrt(2)), which has det p. A different valid construction. Each single failed criterion. Combinations of failures. Rejected inputs: a decimal, a symbolic entry, a complex entry. Tests must be written in terms of p and q so they stay valid for every allowed draw.
```

## Entry 2 — author · build round 1 (2026-12-02T18:10:13)

**Reference files fetched:**
- (none)

```text
STACK API check: did NOT pass (author_failed) after 3 attempt(s).
Retriever gave the Author: Authoring/Potential_response_trees.md, Authoring/Answer_Tests/Numerical.md, CAS/Genuine_numbers_and_zero.md, Templates/Parsons-Proof/Parsons-proof-iff-feedback, open:linear-algebra/STACK-for-Linear-Algebra/Finding-the-determinant-of-a-matrix, Authoring/Inputs/Matrix_input.md, Authoring/Inputs/Input_options.md, Authoring/Answer_Tests/Grading_recipes.md, Features/input-type-sample-questions/Matrix, CAS/Matrix.md
```

## Entry 3 — planner · review (2026-12-02T18:11:40)

**Reference files fetched:**
- (none)

```text
Review decision: REJECT (keep_draft=True, plan_changed=False)
Feedback to Author: prt_ansA did not run on any variant, even for the model answer. Suspect the home-made helper functions (nc_check, real_number_p, exactly_zero_p, nc_cells, all_real_p) in the question variables; they are long and the whole tree depends on them. Remove them. Check "exact real number" with simple built-in tests: no free variables (listofvars of each entry is []) and no %i. Check "zero" by simplifying with radcan (or ratsimp) and comparing to 0. Compute the five checks directly in the feedback variables, e.g. entries via flatten(args(ansA)). Keep the five independent criteria with scores 0.1, 0.2, 0.1, 0.2, 0.4, and the messages as they are. Make sure the model answer gets full marks on every variant.
```

## Entry 4 — author · build round 2 (2026-12-02T18:13:38)

**Reference files fetched:**
- (none)

```text
STACK API check: PASSED after 1 attempt(s).
Retriever gave the Author: Authoring/Inputs/Matrix_input.md, Authoring/Answer_Tests/Grading_recipes.md, CAS/Genuine_numbers_and_zero.md, Authoring/Potential_response_trees.md, Authoring/Inputs/Input_options.md
Deviations reported: ANSWER TESTS (negotiable): removed the home-made nc_* helper functions as the Planner asked. Exactness is checked by the input validator and by listofvars in the PRT. Zero and determinant checks use radcan. I also dropped the empty and default input options.
```

## Entry 5 — planner · review (2026-12-02T18:14:29)

**Reference files fetched:**
- (none)

```text
Review decision: REJECT (keep_draft=True, plan_changed=False)
Feedback to Author: Fix the worked solution only. (1) The last line renders "\ne {3}=" with stray braces: write the sum as plain LaTeX, e.g. \(\det A+\det B = {@p+q@}\), so no literal braces are left. Check it with show_question. (2) Replace "because |p|\le 5 and |q|\le 5" with the actual values, e.g. "because the entries 1, 6, {@6+p@}, -1 and {@6-q@} are all non-zero, since |p|, |q| ≤ 5 and so 6+p and 6-q are never 0". Keep the grading unchanged.
```

## Entry 6 — students · confirmed findings (2026-12-02T18:14:34)

**Reference files fetched:**
- (none)

```text
{"student": "breaker", "variant": 1, "answers": {"ansA": "matrix([2,1],[1,1])", "ansB": "matrix([-1,-1],[1,-1])"}, "what_happened": "The worked solution says no entry is zero \"because |p|≤5 and |q|≤5\". It also writes \"≠ {3}\" with stray braces.", "why_wrong": "p and q are never defined, so the explanation is confusing. The braces look like a template leftover. This is minor."}
{"student": "student", "variant": 1, "answers": {"ansA": "matrix([2,1],[1,1])", "ansB": "matrix([-1,-1],[1,-1])"}, "what_happened": "Marked correct, but the feedback includes a worked solution. It says 'No entry of A or B is zero because |p|≤5 and |q|≤5', and p and q are never defined. It also writes '{3}' for det A + det B.", "why_wrong": "The worked solution refers to undefined parameters p and q. This looks like leftover template text, and it is confusing. It also gives away a full answer, shown even to students who already got it right."}
```

## Entry 7 — author · build round 3 (2026-12-02T18:15:42)

**Reference files fetched:**
- (none)

```text
STACK API check: PASSED after 1 attempt(s).
Retriever gave the Author: Authoring/Inputs/Matrix_input.md, Authoring/Answer_Tests/Grading_recipes.md, CAS/Genuine_numbers_and_zero.md, Authoring/Potential_response_trees.md, Authoring/Inputs/Input_options.md
```

## Entry 8 — planner · review (2026-12-02T18:17:41)

**Reference files fetched:**
- (none)

```text
Review decision: REJECT (keep_draft=True, plan_changed=False)
Feedback to Author: Three presentation changes only; keep the grading unchanged. (1) Delete the whole sentence "Entries may be integers, fractions or exact expressions such as \(\sqrt{2}\), but not decimals. Any valid construction is accepted." from the question text. (2) Put the label and its matrix input on the same line, with no line break: wrap each in a flex container, e.g. <div style="display:flex; align-items:center; gap:0.5em;"><div>\(A=\)</div><div>[[input:ansA]]</div></div>, and the same for B. Keep each [[validation:...]] directly below its matrix (inside or right after the row), compact. It must also work on mobile. (3) Matrices must display with round brackets: set the matrix input option for round parentheses on both inputs (the matrixparens input option with value "(" ), since the lmxchar variable only changes Maxima display, not the input box. Check with show_question that the brackets are round and that "A=" and the matrix are on one line.
```

## Entry 9 — author · build round 4 (2026-12-02T18:19:29)

**Reference files fetched:**
- (none)

```text
STACK API check: PASSED after 2 attempt(s).
Retriever gave the Author: Authoring/Inputs/Matrix_input.md, Authoring/Answer_Tests/Grading_recipes.md, CAS/Matrix.md, Authoring/Potential_response_trees.md, CAS/Genuine_numbers_and_zero.md, Authoring/Inputs/Input_options.md, Topics/LinearAlgebra/Matrix-Calculations/Matrices_find-det-2-2, open:linear-algebra/STACK-for-Linear-Algebra/Finding-the-determinant-adjoint-and-inverse-of-a-matrix
Deviations reported: Task item (3), negotiable: I removed `matrixparens:(` from both inputs. This build rejects it ("This input does not support the option 'matrixparens'"). Round brackets rely on the question-level `lmxchar:"("`, which is already set. The sentence about entries that the task asked me to delete is already absent from the question text.
```

## Entry 10 — planner · review (2026-12-02T18:24:50)

**Reference files fetched:**
- Authoring/Inputs/Matrix_input.md

```text
Review decision: REJECT (keep_draft=True, plan_changed=False)
Feedback to Author: Two changes; keep the grading unchanged. (1) Round brackets: the matrix inputs show no brackets at all. Set the question-level matrix parentheses option (the question's "Matrix parentheses" option, value round brackets, not an input option) and delete the `lmxchar:"("` line from the question variables. Check with show_question that both matrices display with round brackets and that "A=" and the matrix stay on one line. (2) Worked solution: add the reasoning behind the construction, before the explicit A and B. Explain the idea: choose A and B with the same first column (c) and B's column negated, so that A+B has a zero first column and is therefore singular. Then explain how the second columns are chosen: A = (1, 6; 1, 6+p) has det (6+p)-6 = p, because the second column is the same 6 in the top row and the bottom entry is shifted by p. B = (-1, 6; -1, 6-q) has det -(6-q)+6 = q. Explain why 6 is used: it keeps every entry non-zero, since |p|,|q| ≤ 5 means 6+p and 6-q are never 0. Then show the check of det A, det B and A+B as now, and keep the note that other constructions are equally valid and that det is not additive. Use plain LaTeX with the values via {@...@}; verify with show_question.
```

## Entry 11 — author · build round 5 (2026-12-02T18:26:57)

**Reference files fetched:**
- (none)

```text
STACK API check: PASSED after 2 attempt(s).
Retriever gave the Author: Authoring/Inputs/Matrix_input.md, Authoring/Answer_Tests/Grading_recipes.md, CAS/Genuine_numbers_and_zero.md, Authoring/Potential_response_trees.md, Authoring/Inputs/Input_options.md, Authoring/CASText.md
Deviations reported: Task item (1), question-level matrix parentheses: I could not do this. My output has no field for question-level options, and the question variables have no `lmxchar` line to delete. Round brackets need to be set in the question's "Matrix parentheses" option, outside these fields. I did not check how the matrices display, because I have no show_question tool. The only change is the worked-solution fix. A stray `\|q|\le 5\)` was leaving a maths delimiter open. It now reads `\(|q|\le 5\)`. The reasoning about the construction was already in the worked solution, so I left it as it was.
```

## Entry 12 — planner · review (2026-12-02T18:32:25)

**Reference files fetched:**
- (none)

```text
Review decision: REJECT (keep_draft=True, plan_changed=False)
Feedback to Author: Rewrite the worked solution only; keep the grading, inputs and question text unchanged. (1) Everywhere the solution shows the letters p or q, show the drawn values with {@p@} and {@q@}, and use {@6+p@} and {@6-q@} for those sums. Write every determinant calculation with numbers, e.g. \((@6+p@)-6={@p@}\) in plain LaTeX with {@...@}. (2) Do not reveal how the question is randomised. Remove all mention of the range of p and q, of |p|<=5 or |q|<=5, and of p and q being distinct or non-zero. Do not describe p and q as parameters or general symbols. (3) Justify the choice of 6 with the actual values only: "the entries 1, 6, {@6+p@}, -1 and {@6-q@} are all non-zero, so neither matrix has a zero entry". Do not say why 6 was picked in terms of a range. (4) Keep the idea: A and B have opposite first columns c and -c, so A+B has a zero first column and is singular. Then give the second columns, the explicit A and B, the checks of det A, det B and A+B, and the note that other constructions are equally valid and that det is not additive (det(A+B)=0 while det A + det B = {@p+q@}). Use only the values for this variant. Check with show_question on two variants that no literal p or q and no range appears.
```

## Entry 13 — author · build round 6 (2026-12-02T18:33:27)

**Reference files fetched:**
- (none)

```text
STACK API check: PASSED after 1 attempt(s).
Retriever gave the Author: Authoring/Inputs/Matrix_input.md, Authoring/Answer_Tests/Grading_recipes.md, CAS/Matrix.md, Authoring/Potential_response_trees.md, CAS/Genuine_numbers_and_zero.md
```

## Entry 14 — planner · review (2026-12-02T18:39:07)

**Reference files fetched:**
- (none)

```text
Review decision: APPROVE (keep_draft=True, plan_changed=False)
```

## Entry 15 — planner (2026-12-02T18:39:09)

**Reference files fetched:**
- (none)

```text
Wrote the current-state plan description for the approved, merged question.
```

