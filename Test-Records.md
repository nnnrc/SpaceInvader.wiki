# Test Records

Owner: TBD. We record each test we rely on as evidence: what it checks, which technique it uses, and the result. The test stack is JUnit 5 with JaCoCo coverage; run it with `./gradlew clean build`. Reports are written to `build/reports/`.

## Summary
| Test | Jira | Technique | Expected result | Result | Run date |
| --- | --- | --- | --- | --- | --- |
| _first entry after SCRUM-37 (name input tests, PR #11) is merged_ | | | | | |

Techniques: boundary value, equivalence partitioning, basis path, regression.

## Entry template
### SCRUM-n: short test name
- **Test:** `ClassName.methodName`
- **Purpose:** what behavior this protects
- **Technique:** boundary value / equivalence partitioning / basis path / regression
- **Input → Expected result:**
- **Local result:** pass/fail, date
- **CI result:** link to the Actions run
- **Evidence:** PR link
