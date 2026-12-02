GOAL: Construction task, introductory university linear algebra. The student constructs two 2x2 real matrices A and B with no zero entries, det A = p, det B = q, and A+B singular. It tests that the determinant is not additive and that a matrix can be built to meet several conditions at once. Any valid construction is accepted.

DESCRIPTION: One part with two matrix inputs (A then B), each a 2x2 grid with its label on the same line. Entries must be exact real numbers (integers, fractions, surds); a validator rejects letters and i.

STRUCTURE: Two matrix inputs, A then B, graded together by one response tree on five independent criteria: A has no zero entries 10%; det A = p 20%; B has no zero entries 10%; det B = q 20%; A+B singular 40%. Each criterion is scored independently of the others. If any entry is not an exact real number, nothing is marked.

RANDOMIZATION: p and q are distinct non-zero integers drawn from -5..5.

ANSWER TESTS: Entries are exact real numbers, checked by absence of free variables. Zero entries, determinants and det(A+B)=0 are checked exactly after radcan simplification. Full marks need the properties, not a particular matrix.

FEEDBACK: Only an unmet criterion produces a message: a zero entry in A or B; the determinant obtained versus the required one; det(A+B) obtained, which is not 0. Worked solution: opposite first columns c and -c make A+B have a zero first column; second columns are chosen to give the determinants; explicit A = (1,6;1,6+p), B = (-1,6;-1,6-q), the checks, and a note that other constructions are valid and det is not additive. It shows only the drawn values.

IMPLEMENTATION NOTES: Round brackets need the question-level Matrix parentheses option, which the Author could not set; it is not confirmed how the matrices display. The route where entries are not exact real numbers has no test case, because the input validator blocks such entries first.

KEYWORDS: determinant, singular matrix, 2x2 matrices, construction, non-additivity of determinant, linear algebra, first-year university

QUALITY: 4. It works and teaches its point; round brackets are unconfirmed.