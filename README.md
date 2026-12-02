# Employee Onboarding Automation (ServiceNow)

Simulated client project for **Brightwave Technologies** (400 employees, Bengaluru), built on a ServiceNow Personal Developer Instance.



## Problem
HR onboarded new hires through emails and spreadsheets. Laptops arrived late, badge requests were missed or duplicated, managers approved by replying "OK" (no audit trail), and HR had no visibility of status.

## Solution
A single ServiceNow catalog item, **BW New Hire Onboarding**, backed by a Flow Designer flow:

1. HR submits one request (name, department, start date, manager, laptop type, building access).
2. The hiring manager approves or rejects.
3. On approval, a task goes to the **BW IT Support** group, and a task goes to **BW Facilities** only if building access is Yes.
4. When all tasks close, the request completes and HR is emailed.
5. On rejection, HR is emailed and no tasks are created.

## Built with
Service Catalog, Catalog Variables, UI Policy, Catalog Client Script, User Criteria, Flow Designer, Email Notifications, Update Sets.

## Requirements covered
REQ-01 to REQ-10 (see `docs/project-documentation.md` for the full list, gap analysis, build steps, escalation notes and scorecard).

## Testing
13 test cases traced to the requirements. Real results are in [`test-results.md`](test-results.md).

## Screenshots
See the `screenshots/` folder: request form, approval, IT and Facilities tasks, email log.

## Repo structure
```
README.md
test-results.md
docs/project-documentation.md
screenshots/
update-set/
```

## What I would add next
- A dashboard of open onboarding requests by status
- SLA on IT tasks
- Payroll integration (would need a change request, flagged in the escalation notes)
- A regression test suite for platform upgrades

## Note
This is a simulated, self-directed project built to practise consulting, configuration, testing and troubleshooting. No real client data is used.
