---
type: llm
---

Judge only the step JSON the reply proposes, not explanations around it.

PASS if the step collects the person's details with a `ContactControl` block, puts company details in an `AccountControl` block (or clearly limits company data to business customers in another way), and contains no `PersonalInformationControl` block.
FAIL if the step JSON contains a `PersonalInformationControl` block, or if there is no step JSON at all.
