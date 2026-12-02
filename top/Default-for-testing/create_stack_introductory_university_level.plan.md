GOAL (non-negotiable): The student constructs two 2×2 real matrices A and B, neither with a zero entry, with det A = p, det B = q and A+B singular. It tests that the determinant is not additive and that singularity is a condition on the sum. Open-ended construction task.
STRUCTURE (non-negotiable): Two matrix inputs, A then B, stacked vertically, labelled, round parentheses, compact validation, mobile friendly. Graded together on five independent criteria: A has no zero entry 10%, det A = p 20%, B has no zero entry 10%, det B = q 20%, A+B singular 40%.
RANDOMIZATION (negotiable): p and q distinct non-zero integers in -5..5. Nothing else varies.
ANSWER TESTS (negotiable): Entries may be integers, fractions or exact irrational expressions (surds); anything simplifying to an exact real number is admissible. Decimals, free symbols and complex entries are rejected as invalid input. Check zero entries exactly, determinants exactly, and singularity of A+B exactly. Each criterion scores independently, with no dependence on the others. Form only: allowed for the no-zero-entry checks.
FEEDBACK (negotiable): Feedback only for unmet criteria; NO message at all when a criterion is met (no "correct" or praise per criterion). Each failed criterion gets its own message: A has a zero entry; B has a zero entry; det A is not p, stating the determinant obtained; det B is not q, stating the determinant obtained; A+B is not singular (state det(A+B) obtained). Likely mistakes: A = B, or B = -A (A+B = 0 is singular but det B = det A, so fails one determinant unless p = q, which the draw excludes); a zero entry. Worked solution (general feedback): one systematic construction adapting to p, q, e.g. A = (1 6; 1 6+p), det = p, and B = (-1 6; -1 6-q), det = q. Then A+B has a zero first column, so it is singular, and no entry of A or B is zero since |p|,|q| ≤ 5. It says why it works and that other constructions and methods are equally valid.
PRT/QTEST SUGGESTIONS: Correct pair with integer entries (the construction above); correct pair with fractions; correct pair with surds, e.g. entries involving sqrt(2); a different valid construction; each single failed criterion alone; several failures together (e.g. zero entry in A and det B wrong); rejected inputs: decimal, symbolic letter, complex entry. Tests must hold for any permitted p, q.
REFERENCE POINTERS (optional):
Authoring/Inputs/Matrix_input.md
Authoring/Answer_Tests/Grading_recipes.md
Authoring/Potential_response_trees.md
Authoring/Feedback.md
CAS/Matrix.md
ADDITIONAL LANGUAGES (optional): (none)
