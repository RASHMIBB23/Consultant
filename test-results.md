# Test Results: Employee Onboarding Automation

Fill in **Result** (Pass / Fail) and **Notes** as you run each case. Only record what you actually ran.

| ID | Requirement | Steps | Expected | Result | Notes |
|---|---|---|---|---|---|
| TC-01 | REQ-01 | Log in as bw.hr, open portal, search the item | Item is visible and can be ordered | | |
| TC-02 | REQ-02 | Open the form | All 7 variables show; mandatory ones enforced | | |
| TC-03 | REQ-03 | Pick yesterday as start date | Field clears with error message | | |
| TC-04 | REQ-03 | Pick tomorrow | Accepted | | |
| TC-05 | REQ-04 | Tick building access | Badge notes appears | | |
| TC-06 | REQ-04 | Untick building access | Badge notes hides | | |
| TC-07 | REQ-05 | Submit request | Approval created for bw.manager, no tasks yet | | |
| TC-08 | REQ-06 | Reject the approval | No tasks; HR rejection email logged | | |
| TC-09 | REQ-07 | Approve | IT task exists, assigned to BW IT Support | | |
| TC-10 | REQ-08 | Approve with access = Yes | Facilities task exists | | |
| TC-11 | REQ-08 | Approve with access = No | No Facilities task | | |
| TC-12 | REQ-09 | Close all tasks | Request Complete; completion email logged | | |
| TC-13 | REQ-10 | Log in as bw.manager, search the item | Item not available | | |

## Defect log
| ID | Test case | Steps to reproduce | Expected | Actual | Root cause | Fix | Retest |
|---|---|---|---|---|---|---|---|
| DEF-01 | | | | | | | |

## Summary
- Test cases run: __ of 13
- Passed: __
- Failed: __
- Defects logged / fixed: __ / __
