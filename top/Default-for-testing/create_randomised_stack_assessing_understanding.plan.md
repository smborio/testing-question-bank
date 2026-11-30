GOAL (non-negotiable): Student reads a randomised set expression in A, B, C (e.g. (A' ∪ B) ∩ C') and shows understanding by shading the matching regions on an interactive three-set Venn diagram. Calculate/construct task.

STRUCTURE (non-negotiable): Single part. One interactive JSXGraph Venn diagram (universal rectangle U, three overlapping circles) with eight independently clickable regions (A only, B only, C only, A∩B only, A∩C only, B∩C only, A∩B∩C, outside all three). Click toggles shading; initially unshaded. Hidden input holds the 8-entry 0/1 list, restored on reload. Question name "Set operations"; default grade 1.

RANDOMIZATION (negotiable): Expression shape (X op1 Y) op2 Z; X,Y,Z a random permutation of A,B,C (each once); op1, op2 each union or intersection. Four complement slots: on X, on Y, on Z, on the bracket (X op1 Y); choose 1 or 2 of the four at random; never a complement on the whole expression. Reject expressions whose result is empty or all of U. Region pattern computed in variables by testing each of the 8 regions against the expression. Question note records the expression.

ANSWER TESTS (negotiable): One check: the hidden 8-entry list equals the correct pattern. All-or-nothing (1 or 0). Branches distinguish: missing regions only, extra shaded regions only, both, empty answer.

FEEDBACK (negotiable): Correct: short confirmation. Missing only: "Some regions that belong to the set are not yet shaded." Extra only: "You have shaded regions that are not in the set." Both: "Some required regions are missing and some shaded regions do not belong." Feedback gives kind of error, not which regions. Empty: told to shade regions. General Feedback worked solution: row of static JSXGraph Venn diagrams from the same variables showing each step (complemented sets, bracket, outer operation, final shaded region with expression). Silent marks: not needed. Likely mistake (complement on whole expression) is covered by the both-types message.

PRT/QTEST SUGGESTIONS: correct pattern -> 1; empty -> 0 missing message; correct plus one extra region -> 0 extra message; correct minus one region -> 0 missing message; one added and one removed -> 0 both message; complement of correct pattern -> 0 both message.

REFERENCE POINTERS:
Specialist_tools/Venn_diagrams.md
Specialist_tools/JSXGraph/Binding.md
Authoring/Inputs/Text_input.md
Authoring/Potential_response_trees.md
Authoring/Question_blocks/Static_blocks.md

ADDITIONAL LANGUAGES: (none)
