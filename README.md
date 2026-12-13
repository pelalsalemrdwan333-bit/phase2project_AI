# Smart Academic Advisor

## 1. Project overview

Smart Academic Advisor is a knowledge-based academic advising demonstration built as an OWL ontology in Protégé. It infers student eligibility for two follow-on courses from prerequisite completion:

- Programming II requires Programming I.
- Math 2 requires Math 1.

The project uses fictional students and course records for demonstration.

## 2. Problem definition

- **Intended users:** students and academic advisors.
- **Problem:** checking course prerequisites manually can be repetitive and error-prone.
- **Knowledge needed:** students, courses, course types, completed courses, and prerequisite relationships.
- **Questions answered:** which students can be inferred as eligible for Programming II and Math 2 based on their completed courses?

## 3. Scope and assumptions

For this demonstration, each follow-on course has one modeled prerequisite:

| Course | Required prerequisite |
|---|---|
| Programming II | Programming I |
| Math 2 | Math 1 |

A student is inferred as eligible for a follow-on course when the ontology contains a `hasCompletedCourse` relationship to an individual belonging to the prerequisite course class. The project demonstrates these two modeled cases; it is not a general registration engine that dynamically evaluates any arbitrary prerequisite structure.

The ontology does not model GPA, seat availability, registration dates, fees, academic warnings, or university-specific exceptions.

## 4. Ontology structure

### Main classes

| Class | Meaning |
|---|---|
| `Person` | General person class |
| `Student` | A person who studies at the university |
| `Course` | A university course |
| `ComputingCourse` | A computing course; subclass of Course |
| `ProgrammingCourse` | A programming course; subclass of ComputingCourse |
| `IntroductoryProgrammingCourse` | An introductory programming course |
| `ProgrammingI` | The first programming course |
| `ProgrammingII` | The second programming course |
| `MathematicsCourse` | A mathematics course; subclass of Course |
| `MathematicsI` | Math 1; subclass of MathematicsCourse |
| `MathematicsII` | Math 2; subclass of MathematicsCourse |
| `EligibleForProgrammingII` | Defined class for students inferred eligible for Programming II |
| `EligibleForMathematicsII` | Defined class for students inferred eligible for Math 2 |

### Object properties

| Property | Domain | Range | Meaning |
|---|---|---|---|
| `hasCompletedCourse` | Student | Course | Connects a student to a course they have completed |
| `hasPrerequisite` | Course | Course | Connects a course to one of its prerequisite courses |

### Data properties

| Property | Domain | Range | Meaning |
|---|---|---|---|
| `studentID` | Student | xsd:string | Student identifier; functional |
| `fullName` | Student | xsd:string | Student's name |
| `courseCode` | Course | xsd:string | Course code; functional |
| `courseTitle` | Course | xsd:string | Course title |

## 5. Sample individuals and relationships

### Courses

| Individual | Class | Code | Prerequisite relationship |
|---|---|---|---|
| `Programming_I` | ProgrammingI | CS101 | None |
| `Programming_II` | ProgrammingII | CS102 | `hasPrerequisite` -> `Programming_I` |
| `Mathematics_I` | MathematicsI | MATH101 | None |
| `Mathematics_II` | MathematicsII | MATH102 | `hasPrerequisite` -> `Mathematics_I` |

### Students

| Student | Completed course(s) | Expected inferred eligibility |
|---|---|---|
| `Student_Alice` | Programming I | Programming II |
| `Student_Sara` | Programming I | Programming II |
| `Student_Omar` | Math 1 | Math 2 |

The sample data is summarized in `Sample_Data.csv` and is also asserted directly in the OWL ontology.

## 6. Logical definitions and expected inferences

### Programming II eligibility

`EligibleForProgrammingII ≡ Student AND (hasCompletedCourse SOME ProgrammingI)`

A student who has completed a course classified as `ProgrammingI` is inferred to belong to `EligibleForProgrammingII`.

Expected inferred members: `Student_Alice`, `Student_Sara`.

### Math 2 eligibility

`EligibleForMathematicsII ≡ Student AND (hasCompletedCourse SOME MathematicsI)`

A student who has completed a course classified as `MathematicsI` is inferred to belong to `EligibleForMathematicsII`.

Expected inferred member: `Student_Omar`.

No SWRL rules are used. These inferences are represented using OWL equivalent-class axioms and existential restrictions.

## 7. How to open and run the project in Protégé

1. Install and open Protégé Desktop.
2. Select **File > Open** and open `Smart_Academic_Advisor.owl`.
3. Confirm that the ontology loads without parsing errors.
4. Open the **Reasoner** menu and select **HermiT** (or another compatible OWL 2 DL reasoner).
5. Select **Reasoner > Start reasoner**.
6. In the Classes tab, inspect `EligibleForProgrammingII` and `EligibleForMathematicsII` and their inferred instances.
7. Open **Window > Tabs > DL Query** if the DL Query tab is not visible.
8. Run the expressions listed in `Queries.dlq`. Ensure the reasoner is running and inferred results are enabled where that option is available.

Menu names can vary slightly between Protégé versions.

## 8. Queries

The project uses Protégé's DL Query tab with Manchester-style class expressions. The query expressions, purposes, and expected results are documented in `Queries.dlq`.

## 9. Testing

Use `Test_Cases.md` to test consistency, both eligibility inferences, prerequisite relationships, and the effect of changing a student's completed-course assertion.

- Baseline: Alice and Sara should be inferred eligible for Programming II; Omar should be inferred eligible for Math 2.
- Change-input tests: remove Sara's Programming I completion assertion, then remove Omar's Math 1 completion assertion, running HermiT after each change.
- Restore the assertions to return to the original baseline.

**Open-world note:** if a student is no longer inferred as eligible after an assertion is removed, that does not prove the student failed the prerequisite. It means the ontology no longer has sufficient asserted information to infer eligibility.

Record the actual results observed in Protégé. Do not claim a test passed until it has been executed.

## 10. Files in this package

- `Smart_Academic_Advisor.owl` — ontology classes, properties, logical definitions, course individuals, and student records.
- `Sample_Data.csv` — readable summary of the sample data and relationships.
- `Queries.dlq` — DL Query expressions and expected results.
- `Test_Cases.md` — test actions, expected results, and actual-result recording guidance.
- `Discussion_Guide_Arabic.md` — Arabic explanation and suggested live-demo sequence.
