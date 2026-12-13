# Test Cases - Smart Academic Advisor

Run the tests in Protégé with the HermiT reasoner. Record the actual result observed during execution; do not mark a test as passed until it has been run.

| Test ID | Input / Action | Expected result | Actual result to record | Purpose |
|---|---|---|---|---|
| TC01 | Open the ontology and start HermiT. | Ontology is consistent; no inconsistency is reported. | Record the message shown by Protégé. | Consistency check. |
| TC02 | Run DL Query `EligibleForProgrammingII`. | `Student_Alice` and `Student_Sara` are returned. | Record the individuals returned. | Demonstrates programming eligibility inference. |
| TC03 | Run DL Query `EligibleForMathematicsII`. | `Student_Omar` is returned. | Record the individuals returned. | Demonstrates mathematics eligibility inference. |
| TC04 | Run DL Query `Student and (hasCompletedCourse some ProgrammingI)`. | `Student_Alice` and `Student_Sara` are returned. | Record the individuals returned. | Checks programming completion records. |
| TC05 | Run DL Query `Student and (hasCompletedCourse some MathematicsI)`. | `Student_Omar` is returned. | Record the individuals returned. | Checks Math 1 completion records. |
| TC06 | Run DL Query `Course and (hasPrerequisite some Course)`. | `Programming_II` and `Mathematics_II` are returned. | Record the individuals returned. | Checks both prerequisite relationships. |
| TC07 | Remove `Student_Sara hasCompletedCourse Programming_I`, rerun HermiT, and query `EligibleForProgrammingII`. | `Student_Alice` remains; `Student_Sara` is no longer inferred in this class. | Record the individuals returned. | Shows how changing a fact changes the programming inference. |
| TC08 | Restore Sara's Programming I completion assertion. | Alice and Sara are again inferred as eligible for Programming II. | Record the individuals returned. | Restores the programming baseline. |
| TC09 | Remove `Student_Omar hasCompletedCourse Mathematics_I`, rerun HermiT, and query `EligibleForMathematicsII`. | Omar is no longer inferred in this class. | Record the individuals returned. | Shows how changing a fact changes the mathematics inference. |
| TC10 | Restore Omar's Math 1 completion assertion. | Omar is again inferred as eligible for Math 2. | Record the individuals returned. | Restores the mathematics baseline. |

## Important interpretation note

OWL follows the open-world assumption. If a student is no longer inferred as eligible after a completion assertion is removed, this does not prove that the student failed the prerequisite. It only means the ontology no longer contains enough information to infer eligibility.
