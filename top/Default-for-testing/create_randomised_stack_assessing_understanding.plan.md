GOAL: Assess understanding of set operations. Given a randomised expression in A, B, C, the student shades the matching regions of an interactive three-set Venn diagram. Question name "Set operations", default grade 1.

DESCRIPTION: The student sees one set expression, such as (A^C ∪ B) ∩ C, and an interactive JSXGraph Venn diagram. The diagram has three circles A, B, C inside a universal rectangle U. Clicking a region shades it, and clicking again unshades it. Nothing is shaded at the start. There is one part. Its input is a hidden algebraic input holding an 8-element 0/1 list, written by the diagram's script. The student never types anything. Validation is not shown.

STRUCTURE: Single part. The diagram has eight independently clickable regions, in this order: A only, B only, C only, A∩B only, A∩C only, B∩C only, A∩B∩C, and outside all circles within U. The state is stored as an 8-element 0/1 list in the hidden input (must-verify off, validation display off). Grading happens only in Maxima. The General Feedback is a graphical worked solution of three static inline SVG Venn diagrams: (1) the bracket, (2) the remaining set, (3) the final result. Blue marks shaded regions, and each diagram has a short text step.

RANDOMIZATION: The expression uses A, B and C once each, with two binary operations (union or intersection). It has either the form (X op1 Y) op2 Z or the form X op2 (Y op1 Z). The letters are permuted (6 permutations). A complement pattern is drawn from 10 options. The complement can sit on the bracket as a whole, on Z (the set outside the bracket), on one or both of the single sets inside the bracket, or on a combination of these. The whole expression is never complemented. Variants whose answer is empty or all of U are excluded. The variant is drawn with rand() from the list of valid configurations `cfg`. The correct 8-element pattern `ta1` is computed by evaluating the expression on the membership vector of each region. It is never typed by hand. The question note records the expression and the pattern.

ANSWER TESTS: All-or-nothing. Score 1 only if the shaded set equals the correct set exactly, otherwise 0. The answer is the list `ta1`. The PRT computes `miss` (correct but unshaded regions) and `extra` (shaded but incorrect regions). A malformed or non-list input counts as all missing. An empty submission is wrong, with all regions missing. Form only: not applicable.

FEEDBACK:
- Correct: "Correct: the shaded regions are exactly the set."
- Wrong, with three branches that all score 0 and never name regions:
  - Only missing regions: "Some regions that belong to the set are not shaded yet."
  - Only extra regions: "Some shaded regions do not belong to the set."
  - Both: "Some regions are missing and some shaded regions should not be." This one also hints at checking whether each complement applies to a single set or to the whole bracket.
- The common mistake of putting a complement on a single set instead of the bracket is covered by these generic branches.
- Worked solution: the three SVG steps described above.

IMPLEMENTATION NOTES:
- The input's teacher answer is `ta1`, and the input is hidden with `display:none`. The JSXGraph script reads and writes the input value as JSON and dispatches a `change` event. It saves once at load so that an untouched diagram submits as a valid all-zero list.
- Clicks are mapped to regions by testing the click point against the three circles, so the regions themselves are only for display. Their fill opacity is toggled.
- The SVG clip-path ids use `[[quid]]` so that they are unique per question.
- The test-case variables `tz`, `tadd`, `tdel` and `tboth` exist for the planned qtests (empty, one region added, one removed, one removed and one added). The build did not run them, and PRT routes 0→1 false and 0→2 false were never exercised. Node 0's true branch also carries score 1, but node 1 decides the final score.
- Three students reported that no diagram appeared and only a plain algebraic text box showed. Their guesses (letters, lists, sets, expressions) were marked wrong. These findings come from the testing environment not rendering the JSXGraph block or the hidden input, so the question was judged not defective. Their report that the SVG steps showed only "ABC" has the same cause. The SVGs depend on the browser rendering inline SVG. Check that the JSXGraph block and the SVGs display in the target Moodle before use.
- The draft's XML name was the placeholder "Create randomised stack assessing understanding". Rename it to "Set operations".