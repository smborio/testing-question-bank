# Metadata — Default-for-testing/create_randomised_stack_assessing_ability.xml

Running record of every agent (and user) action on this question that
isn't the XML itself: the reasoning, findings, improvement notes, and
reference lookups behind each change. Entries are appended in order,
newest at the bottom. The XML changes themselves are recorded by git —
this file holds the substance and meaning behind them, not the diffs.

## Entry 1 — planner · plan locked (2026-12-01T11:46:52)

**Reference files fetched:**
- Specialist_tools/Drag_and_drop/Proof_assessment.md

**Reference files recommended by Planner:**
- Specialist_tools/Drag_and_drop/Parsons.md
- Specialist_tools/Drag_and_drop/Proof_assessment.md
- Authoring/Feedback.md
- Authoring/Question_blocks/Static_blocks.md

```text
GOAL (non-negotiable): Assess whether a student can construct a proof that the series sum_{n=1}^{inf} 1/(a^n+b) converges, using the comparison test with a geometric series. Skill: construct and order a proof (select the correct statements, reject misconception distractors, order them logically).

STRUCTURE (non-negotiable): Single part, one Parsons (drag-and-drop ordering) input with 9 blocks shown in random order: the 6 correct statements plus 3 distractors.
Correct statements (a, b substituted):
 S1. Note that, for every n>=1, 0 < 1/(a^n+b) < 1/a^n.
 S2. The series sum 1/a^n is a geometric series,
 S3. and its common ratio is r = 1/a.
 S4. For this value of r, since 0 < 1/a < 1, we have |r| < 1.
 S5. Therefore, the geometric series sum 1/a^n converges.
 S6. It now follows from the comparison test that sum 1/(a^n+b) converges.
Distractors: 
 D1. The series sum 1/a^n is an arithmetic series (wrong type of series).
 D2. Its common ratio is r = a (wrong ratio).
 D3. For convergence we need |r| > 1 (wrong convergence condition).
Two valid arrangements: (A) S1,S2,S3,S4,S5,S6; (B) S2,S3,S4,S5,S1,S6. In both, S2-S5 are an uninterrupted sequential block and S6 is last. S1 may go either before the geometric argument or after it, directly before S6. No other placement of S1 is valid.

RANDOMIZATION (negotiable): a random integer 2..8, b random integer 1..8, chosen independently (a=b allowed). The block order shown to the student is shuffled per attempt. The valid proof structure and worked solution are the same for all variants.

ANSWER TESTS (negotiable): Native Parsons grading: decode the student's proof and compare it with the two valid arrangements (use the proof-alternatives mechanism, so either arrangement is accepted). All-or-nothing: full credit (1) for exactly arrangement A or B; zero for anything else, including any distractor used, any missing block, any extra block, or wrong order. No partial credit. Form only: allowed is not needed; full marks require the exact correct proof. An empty submission scores 0 with a note that nothing was submitted.

FEEDBACK (negotiable):
 - Correct: short confirmation that the proof is valid.
 - Wrong, with hints that do not give the answer away: 
   * D1 used (arithmetic-series block in place of S2): hint that the terms 1/a^n are formed by multiplying by a constant factor, so check the type of series. Score 0.
   * D2 used (r = a in place of S3): hint to recheck the common ratio, the ratio of consecutive terms. Score 0.
   * D3 used (|r|>1 in place of S4): hint to recheck the convergence condition for a geometric series. Score 0.
   * Any distractor included generally: say that one or more statements do not belong to a valid proof.
   * Missing block(s) or extra blocks: hint that the proof is incomplete / has wrong number of statements.
   * All right blocks but wrong order: hint that the argument order is wrong (e.g. the geometric series statements must follow one another, and the conclusion must come last).
 - General feedback / worked solution: displays a correct proof (arrangement A) with the random a and b substituted, naming the method (comparison test with a convergent geometric series).

PRT/QTEST SUGGESTIONS: Tests, all on the Parsons input, built from the teacher's answer so they survive randomisation:
 1. Arrangement A -> score 1.
 2. Arrangement B (S1 moved after S5) -> score 1.
 3. D1 replacing S2 -> 0.
 4. D2 replacing S3 -> 0.
 5. D3 replacing S4 -> 0.
 6. Each distractor added to a full correct proof (extra block) -> 0.
 7. Each of S1..S6 omitted in turn -> 0.
 8. S1 inserted in the middle of S2-S5 (e.g. between S3 and S4) -> 0.
 9. S6 not last (swapped with S5) -> 0.
 10. S2-S5 order reversed / adjacent swap of S3 and S4 -> 0.
 11. Empty answer -> 0.
```

## Entry 2 — author · build round 1 (2026-12-01T11:50:27)

**Reference files fetched:**
- (none)

```text
STACK API check: did NOT pass (stuck_error) after 2 attempt(s).
Retriever gave the Author: Specialist_tools/Drag_and_drop/Parsons.md, Specialist_tools/Drag_and_drop/Question_block.md, Authoring/Potential_response_trees.md, STACK_question_admin/Testing.md, CAS/Random.md, Authoring/Feedback.md, Specialist_tools/Drag_and_drop/Proof_assessment.md
```

## Entry 3 — planner · review (2026-12-01T11:52:10)

**Reference files fetched:**
- (none)

```text
Review decision: REJECT (keep_draft=True, plan_changed=False)
Feedback to Author: 1) Fix the build error "Leftover unevaluated CASText found in 'block 1 drawn in its own frame'". It repeated unchanged across two rounds. Check the [[parsons input="ans1"]] ... [[/parsons]] block in the question text against Parsons.md. The {# parsons_encode(proof_steps) #} inside the block is the suspect. Use exactly the block contents and syntax the Parsons page shows, and do not leave any raw {# #} or {@ @} inside it.
2) Display change requested by the teacher, in every proof-step block (s1 to s6 and d1 to d3) and in the worked solution:
- Write sums with the limits above and below: \(\displaystyle\sum_{n=1}^{\infty}\frac{1}{a^n}\), not \(\sum 1/a^n\).
- Write all fractions with \frac{}{}, not a slash. For example s1 becomes \(0<\frac{1}{a^n+b}<\frac{1}{a^n}\), r = \frac{1}{a}, and 0<\frac{1}{a}<1. Apply the same to the sums and fractions in s2, s3, s4, s5, s6, d1 and d2.
- Use the doubled backslashes that sconcat strings need in Maxima.
3) In the PRT, give the distractor-hint nodes 2, 3 and 4 an explicit score of 0 on both branches. They currently carry truescore 1. Keep the final score 0 for any non-valid proof.
```

## Entry 4 — author · build round 2 (2026-12-01T11:53:53)

**Reference files fetched:**
- (none)

```text
STACK API check: did NOT pass (stuck_error) after 2 attempt(s).
Retriever gave the Author: Specialist_tools/Drag_and_drop/Parsons.md, Specialist_tools/Drag_and_drop/Question_block.md, Authoring/Potential_response_trees.md, STACK_question_admin/Testing.md, CAS/Random.md, Authoring/Feedback.md, Specialist_tools/Drag_and_drop/Proof_assessment.md
```

## Entry 5 — planner · review (2026-12-01T11:59:10)

**Reference files fetched:**
- Specialist_tools/Drag_and_drop/Parsons.md

```text
Review decision: REJECT (keep_draft=True, plan_changed=False)
Feedback to Author: Build error, repeated in both rounds: "Leftover unevaluated CASText found in 'block 1 drawn in its own frame'". Suspected cause: a bare `<` inside the proof-step strings. Use `\\lt` instead of `<` throughout, in every block string (s1, s4, and any other with `<`) and in the worked solution, the PRT feedback and anywhere else a `<` is displayed as maths. Do not put a bare `<` inside any LaTeX in the Parsons block strings. Also change the D1 hint to use \\frac{1}{a^n} instead of 1/a^n. Keep everything else as it is: the \\frac fractions, sums with limits above and below, distractor-hint nodes scoring 0. If the same error comes back unchanged, stop and report it as an app problem.
```

## Entry 6 — author · build round 3 (2026-12-01T12:00:24)

**Reference files fetched:**
- (none)

```text
STACK API check: did NOT pass (stuck_error) after 2 attempt(s).
Retriever gave the Author: Specialist_tools/Drag_and_drop/Parsons.md, Specialist_tools/Drag_and_drop/Question_block.md, Authoring/Potential_response_trees.md, STACK_question_admin/Testing.md, CAS/Random.md, Authoring/Feedback.md, Specialist_tools/Drag_and_drop/Proof_assessment.md, Authoring/CASText.md
```

## Entry 7 — planner · review (2026-12-01T12:10:16)

**Reference files fetched:**
- (none)

```text
Review decision: REJECT (keep_draft=True, plan_changed=False)
Feedback to Author: Keep the draft as it is. Its grading was tried on three variants and works: arrangement A and B score 1, D2 and a swap of S3/S4 score 0. The error "Leftover unevaluated CASText found in 'block 1 drawn in its own frame'" repeated word for word across three rounds with different step wording, so it is probably a false alarm in the build check on the Parsons block, not a fault in the question. Do not rewrite the proof steps, the PRT or the tests. Only if there is a low-risk way to do it, try one small change to the Parsons block: compute the encoded string in the question variables (for example enc: parsons_encode(proof_steps);) and put only {# enc #} inside [[parsons input="ans1"]]...[[/parsons]]. Otherwise resubmit the same draft. Optional cosmetic fix: in the D1 hint, show the value of a in \frac{1}{a^n}, not a literal a.
```

## Entry 8 — author · build round 4 (2026-12-01T12:11:18)

**Reference files fetched:**
- (none)

```text
STACK API check: did NOT pass (stuck_error) after 2 attempt(s).
Retriever gave the Author: Specialist_tools/Drag_and_drop/Parsons.md, Specialist_tools/Drag_and_drop/Question_block.md, Authoring/Potential_response_trees.md, STACK_question_admin/Testing.md, CAS/Random.md, Authoring/Feedback.md, Specialist_tools/Drag_and_drop/Proof_assessment.md
```

## Entry 9 — planner · review (2026-12-01T12:12:53)

**Reference files fetched:**
- (none)

```text
Review decision: PAUSE (keep_draft=True, plan_changed=False)
```

## Entry 10 — planner · plan locked (2026-12-03T10:24:34)

**Reference files fetched:**
- (none)

**Reference files recommended by Planner:**
- Specialist_tools/Drag_and_drop/Parsons.md
- Specialist_tools/Drag_and_drop/Proof_assessment.md
- Authoring/Feedback.md
- Authoring/Question_blocks/Static_blocks.md

```text
GOAL (non-negotiable): Assess whether a student can construct a proof that the series sum_{n=1}^{inf} 1/(a^n+b) converges, using the comparison test with a geometric series. Skill: construct and order a proof (select the correct statements, reject misconception distractors, order them logically).

STRUCTURE (non-negotiable): Single part, one Parsons (drag-and-drop ordering) input with 9 blocks shown in random order: the 6 correct statements plus 3 distractors.
Correct statements (a, b substituted):
 S1. Note that, for every n>=1, 0 < 1/(a^n+b) < 1/a^n.
 S2. The series sum 1/a^n is a geometric series,
 S3. and its common ratio is r = 1/a.
 S4. For this value of r, since 0 < 1/a < 1, we have |r| < 1.
 S5. Therefore, the geometric series sum 1/a^n converges.
 S6. It now follows from the comparison test that sum 1/(a^n+b) converges.
Distractors: 
 D1. The series sum 1/a^n is an arithmetic series (wrong type of series).
 D2. Its common ratio is r = a (wrong ratio).
 D3. For convergence we need |r| > 1 (wrong convergence condition).
Two valid arrangements: (A) S1,S2,S3,S4,S5,S6; (B) S2,S3,S4,S5,S1,S6. In both, S2-S5 are an uninterrupted sequential block and S6 is last. S1 may go either before the geometric argument or after it, directly before S6. No other placement of S1 is valid.

RANDOMIZATION (negotiable): a random integer 2..8, b random integer 1..8, chosen independently (a=b allowed). The block order shown to the student is shuffled per attempt. The valid proof structure and worked solution are the same for all variants.

ANSWER TESTS (negotiable): Native Parsons grading: decode the student's proof and compare it with the two valid arrangements (use the proof-alternatives mechanism, so either arrangement is accepted). All-or-nothing: full credit (1) for exactly arrangement A or B; zero for anything else, including any distractor used, any missing block, any extra block, or wrong order. No partial credit. Form only: allowed is not needed; full marks require the exact correct proof. An empty submission scores 0 with a note that nothing was submitted.

FEEDBACK (negotiable):
 - Correct: short confirmation that the proof is valid.
 - Wrong, with hints that do not give the answer away: 
   * D1 used (arithmetic-series block in place of S2): hint that the terms 1/a^n are formed by multiplying by a constant factor, so check the type of series. Score 0.
   * D2 used (r = a in place of S3): hint to recheck the common ratio, the ratio of consecutive terms. Score 0.
   * D3 used (|r|>1 in place of S4): hint to recheck the convergence condition for a geometric series. Score 0.
   * Any distractor included generally: say that one or more statements do not belong to a valid proof.
   * Missing block(s) or extra blocks: hint that the proof is incomplete / has wrong number of statements.
   * All right blocks but wrong order: hint that the argument order is wrong (e.g. the geometric series statements must follow one another, and the conclusion must come last).
 - General feedback / worked solution: displays a correct proof (arrangement A) with the random a and b substituted, naming the method (comparison test with a convergent geometric series).

PRT/QTEST SUGGESTIONS: Tests, all on the Parsons input, built from the teacher's answer so they survive randomisation:
 1. Arrangement A -> score 1.
 2. Arrangement B (S1 moved after S5) -> score 1.
 3. D1 replacing S2 -> 0.
 4. D2 replacing S3 -> 0.
 5. D3 replacing S4 -> 0.
 6. Each distractor added to a full correct proof (extra block) -> 0.
 7. Each of S1..S6 omitted in turn -> 0.
 8. S1 inserted in the middle of S2-S5 (e.g. between S3 and S4) -> 0.
 9. S6 not last (swapped with S5) -> 0.
 10. S2-S5 order reversed / adjacent swap of S3 and S4 -> 0.
 11. Empty answer -> 0.
```

## Entry 11 — author · build round 1 (2026-12-03T10:29:19)

**Reference files fetched:**
- (none)

```text
STACK API check: PASSED after 2 attempt(s).
Retriever gave the Author: Specialist_tools/Drag_and_drop/Question_block.md, Authoring/Potential_response_trees.md, STACK_question_admin/Testing.md, Templates/Parsons-Proof/Parsons-proof-template, Features/Parsons/irrational-power-irrational_illustrates_re-use_of_strings, Authoring/CASText.md, Specialist_tools/Drag_and_drop/Parsons.md, Templates/Parsons-Proof/questions-ft-Parsons-proofs-1-Minimal, Features/Parsons/log-two-three-irrational, Specialist_tools/Drag_and_drop/Proof_assessment.md
Deviations reported: The build changed `stack_include_contrib("f.mac")` to `stack_include("contribl://f.mac")`: the same library, from the server's own STACK.
```

## Entry 12 — planner · review (2026-12-03T10:30:09)

**Reference files fetched:**
- (none)

```text
Review decision: REJECT (keep_draft=True, plan_changed=False)
Feedback to Author: 1) Close the Parsons block exactly as `[[/parsons]]` (the draft has `[[/parsons ]]` with a space) and check that all 9 blocks render. 2) Make the distractor wording match the style of the real steps so they aren't obvious: d2 should start "and its common ratio is \\(r=a\\)." (lowercase, same form as s3), and d1 should end the same way as s2. 3) Add a qtest with an empty answer (expected score 0, note prt_ans1-1-T). Keep everything else.
```

## Entry 13 — author · build round 2 (2026-12-03T10:32:20)

**Reference files fetched:**
- (none)

```text
STACK API check: PASSED after 1 attempt(s).
Retriever gave the Author: Specialist_tools/Drag_and_drop/Question_block.md, Authoring/Potential_response_trees.md, STACK_question_admin/Testing.md, Templates/Parsons-Proof/questions-ft-parsons-proof-2-Interchangable-order, Templates/Parsons-Proof/Parsons-proof-iff-feedback
```

## Entry 14 — planner · review (2026-12-03T10:36:34)

**Reference files fetched:**
- (none)

```text
Review decision: APPROVE (keep_draft=True, plan_changed=False)
```

## Entry 15 — planner (2026-12-03T10:36:35)

**Reference files fetched:**
- (none)

```text
Wrote the current-state plan description for the approved, merged question.
```

