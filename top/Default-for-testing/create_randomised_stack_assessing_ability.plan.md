GOAL: Assess whether a student can construct a proof that the series sum_{n>=1} 1/(a^n+b) converges, using the comparison test with a geometric series (construct and order a proof, rejecting misconception distractors).

DESCRIPTION: One part. The student drags statements from 9 shuffled blocks (6 correct, 3 distractors) into a Parsons proof box.

STRUCTURE: Single Parsons input with 9 blocks. Correct statements: S1 0<1/(a^n+b)<1/a^n; S2 the series sum 1/a^n is geometric; S3 its ratio is r=1/a; S4 since 0<1/a<1, |r|<1; S5 so the geometric series converges; S6 by comparison the original series converges. Distractors: D1 arithmetic series; D2 ratio r=a; D3 need |r|>1. Two valid orders: S1,S2,S3,S4,S5,S6 and S2,S3,S4,S5,S1,S6.

RANDOMIZATION: a random integer 2..8, b random integer 1..8, independent. Block display order shuffled per attempt. The worked solution is the same in every variant.

ANSWER TESTS: Parsons input decoded and compared with both valid arrangements. All-or-nothing: 1 for a valid arrangement, 0 otherwise (distractor used, missing or extra block, wrong order). An empty submission scores 0 with a "nothing submitted" note.

FEEDBACK: Correct: short confirmation. Hints for D1 (check the type of series), D2 (recheck the common ratio) and D3 (recheck the convergence condition), each scoring 0. General message when a distractor is used or the block count is wrong. Order message when the right blocks are in the wrong order. The worked solution shows arrangement A with a and b substituted and names the comparison test.

IMPLEMENTATION NOTES: The encoded block string is computed in the question variables (enc) and only {# enc #} sits inside the parsons block. The distractor hints are shown only when the answer has the wrong block set, not for ordering errors.

KEYWORDS: comparison test, geometric series, series convergence, Parsons problem, proof ordering, first-year calculus analysis

QUALITY: 4. It works and tests the point. The distractor hints are not combined with the order message when both errors occur.