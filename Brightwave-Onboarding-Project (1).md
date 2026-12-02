# Employee Onboarding Automation (ServiceNow)
**Simulated client:** Brightwave Technologies (400 employees, Bengaluru)
**Role targeted:** Advanced Services Engineer, IC1 (consulting, testing, troubleshooting)
**Platform:** ServiceNow Personal Developer Instance (free)

---

## 1. Project summary (paste into README)
Brightwave's HR team onboards new hires through emails and spreadsheets. Laptops arrive late, badges are forgotten and nobody can see request status. I built a ServiceNow catalog item with manager approval, automatic task creation for IT and Facilities, and email notifications, replacing the manual process with one tracked request.

---

## 2. Discovery

### 2.1 Interview notes (simulated)
**Interviewee:** Priya Nair, HR Manager. **Interviewer:** me. **Duration:** 30 min.

- HR emails the hiring manager, who emails IT, who emails Facilities. Nothing is tracked in one place.
- About 1 in 4 new hires has no laptop on day one because IT hears late.
- Badge requests are forgotten when the new hire does not need office access (remote staff), and sometimes requested when they do not.
- HR cannot see request status without chasing people by email.
- Managers approve by replying "OK", which leaves no audit trail.
- Wants: one form, one approval, automatic tasks, and an email when everything is done.
- Out of scope for now: payroll, benefits enrolment, and training assignment.

### 2.2 Current-state process
1. HR gets the signed offer and emails the hiring manager.
2. Manager replies "OK" by email.
3. HR emails IT for a laptop and accounts.
4. HR emails Facilities for a badge and desk.
5. HR checks with each team by email until done.

Pain points: no tracking, no audit trail, late laptops, duplicate or missed badge requests.

### 2.3 Future-state process
```
HR submits "New Hire Onboarding" request
        |
Manager approval
   |            \
Approved        Rejected -> email HR, request closed
   |
IT task (laptop, email, software)  [always]
Facilities task (badge, desk)      [only if building access = Yes]
   |
All tasks closed -> request complete -> email HR
```

### 2.4 Gap analysis
| Area | Current | Desired | Gap | Solution |
|---|---|---|---|---|
| Intake | Email and spreadsheet | One standard form | No standard input | Catalog item with variables |
| Approval | Email "OK" | Recorded approval | No audit trail | Flow approval action |
| IT fulfilment | Manual email | Auto task to IT | Late or missed | Catalog task for IT Support group |
| Facilities | Manual email, sometimes wrong | Task only when needed | Over- or under-requesting | Conditional task on building access |
| Visibility | Chasing by email | Status in one place | No tracking | Request and task records |
| Closure | Nobody confirms | HR notified | No confirmation | Completion email |

### 2.5 Requirements
| ID | Requirement |
|---|---|
| REQ-01 | HR can submit a new hire onboarding request from the service catalog. |
| REQ-02 | The form captures employee name, department, start date, manager, laptop type and building access. |
| REQ-03 | The start date cannot be in the past. |
| REQ-04 | Badge notes are shown only when building access is Yes. |
| REQ-05 | The hiring manager must approve before any work begins. |
| REQ-06 | On rejection, HR is notified and no tasks are created. |
| REQ-07 | On approval, a task is assigned to the IT Support group. |
| REQ-08 | A Facilities task is created only when building access is Yes. |
| REQ-09 | HR is emailed when the request is completed. |
| REQ-10 | Only HR users can order the item. |

---

## 3. Build guide (exact steps)

### Step A: Setup (10 min)
1. Sign up at developer.servicenow.com and request a Personal Developer Instance. Wait for the email.
2. Log in as admin.
3. Go to **User Administration > Groups > New**. Create **BW IT Support** and **BW Facilities**.
4. Go to **User Administration > Users > New**. Create:
   - `bw.hr` (HR Manager), `bw.manager` (Hiring Manager), `bw.it` (IT Fulfiller), `bw.fac` (Facilities Fulfiller). Set passwords.
5. Add `bw.it` to BW IT Support and `bw.fac` to BW Facilities.
6. Create a role `bw_hr` (User Administration > Roles) and give it to `bw.hr`. Give `itil` to `bw.it` and `bw.fac` so they can work tasks.

### Step B: Catalog item (30 min)
1. Open **Maintain Items** (type "Maintain Items" in the navigator) and click **New**.
2. Name: `BW New Hire Onboarding`. Catalog: Service Catalog. Category: choose any (for example, Services). Short description: "Request onboarding for a new employee." Check **Active**.
3. Under **Variables**, add these (Order, Type, Question):
   | Order | Type | Name | Question |
   |---|---|---|---|
   | 100 | Single Line Text | bw_employee_name | Employee name (mandatory) |
   | 200 | Single Line Text | bw_department | Department (mandatory) |
   | 300 | Date | bw_start_date | Start date (mandatory) |
   | 400 | Reference (table: User) | bw_manager | Hiring manager (mandatory) |
   | 500 | Select Box | bw_laptop | Laptop type (choices: Windows, Mac) |
   | 600 | Checkbox | bw_building_access | Needs building access |
   | 700 | Multi Line Text | bw_badge_notes | Badge notes |
4. **UI Policy** (in the catalog item's UI Policies tab):
   - Short description: `BW show badge notes if access needed`.
   - Catalog conditions: `Needs building access` is `true`.
   - UI Policy Actions: `bw_badge_notes` Visible = true. Reverse if false = checked.
5. **Catalog Client Script** (type: onChange, variable: `bw_start_date`):
```javascript
// Blocks start dates in the past (REQ-03)
function onChange(control, oldValue, newValue, isLoading) {
    if (isLoading || newValue === '') { return; }
    var today = new Date();
    today.setHours(0, 0, 0, 0);
    var chosen = new Date(newValue);
    if (chosen < today) {
        g_form.clearValue('bw_start_date');
        g_form.showFieldMsg('bw_start_date', 'Start date cannot be in the past.', 'error');
    }
}
```
6. **User Criteria** (REQ-10): create a user criteria record with Roles = `bw_hr`, then in the catalog item's **Available for** tab add it. Clear any "Not available for" overlap.

### Step C: Flow (35 min)
1. Go to **Flow Designer > New > Flow**. Name: `BW Onboarding Flow`. Description: "Handles approval and task creation for new hire onboarding."
2. **Trigger:** Service Catalog. Choose the catalog item `BW New Hire Onboarding`.
3. **Action 1:** Ask For Approval. Record = Requested Item. Table = Requested Item. Approver = Trigger > Requested Item > Variables > bw_manager. Rule: Approves.
4. **If** approval state is Approved:
   - **Create Catalog Task:** Requested item = trigger item; Short description = `Provision laptop, email and software for [employee name]`; Assignment group = BW IT Support.
   - **If** `bw_building_access` is true: **Create Catalog Task**; Short description = `Badge and desk for [employee name]`; Assignment group = BW Facilities.
   - **Wait for Condition:** all catalog tasks for the item are closed.
   - **Send Email** to HR: "Onboarding complete for [employee name]".
   - **Update Record:** Requested Item stage = Complete.
5. **Else (Rejected):** Send Email to HR: "Onboarding request for [employee name] was rejected by the manager." Update Record to Closed Incomplete.
6. Click **Save**, then **Activate**.

### Step D: Notifications (10 min)
In **System Notification > Email > Notifications**, create three:
1. `BW Approval requested` (on Approval insert), to the approver.
2. `BW Task assigned` (on Catalog Task insert), to the assignment group.
3. `BW Onboarding complete` (event or flow email), to HR.

Note: PDI instances do not send real email, so check **System Logs > Emails** to prove the email was generated. Screenshot it.

### Step E: Run it (15 min)
1. Impersonate `bw.hr` and order the item from the Service Portal (`/sp`), with building access = Yes.
2. Impersonate `bw.manager`, open **My Approvals**, and approve.
3. Impersonate `bw.it` and close the IT task, then `bw.fac` and close the Facilities task.
4. Check **System Logs > Emails** for the completion email.
5. Repeat with building access = No (no Facilities task should appear), and once more rejecting the request.

---

## 4. Test cases (execute and mark Pass or Fail)
| ID | Requirement | Steps | Expected | Result |
|---|---|---|---|---|
| TC-01 | REQ-01 | Log in as bw.hr, open portal, search the item | Item is visible and can be ordered | |
| TC-02 | REQ-02 | Open the form | All 7 variables show; mandatory ones enforced | |
| TC-03 | REQ-03 | Pick yesterday as start date | Field clears with error message | |
| TC-04 | REQ-03 | Pick tomorrow | Accepted | |
| TC-05 | REQ-04 | Tick building access | Badge notes appears | |
| TC-06 | REQ-04 | Untick building access | Badge notes hides | |
| TC-07 | REQ-05 | Submit request | Approval created for bw.manager, no tasks yet | |
| TC-08 | REQ-06 | Reject the approval | No tasks; HR rejection email logged | |
| TC-09 | REQ-07 | Approve | IT task exists, assigned to BW IT Support | |
| TC-10 | REQ-08 | Approve with access = Yes | Facilities task exists | |
| TC-11 | REQ-08 | Approve with access = No | No Facilities task | |
| TC-12 | REQ-09 | Close all tasks | Request Complete; completion email logged | |
| TC-13 | REQ-10 | Log in as bw.manager, search the item | Item not available | |

Record real results only. If something fails, log it as a defect: ID, steps to reproduce, expected vs actual, root cause, fix, retest result.

---

## 5. Build quality scorecard
Score each 0 to 10 **honestly after you build**. Write a follow-up action for anything below 10 and fix it.

| # | Criterion | Score | Follow-up action |
|---|---|---|---|
| 1 | Naming standard (all items prefixed BW) | | |
| 2 | No hard-coded values (groups and references only) | | |
| 3 | Role-based access applied (User Criteria) | | |
| 4 | Flow and scripts documented | | |
| 5 | Rejection path handled | | |
| 6 | Notifications tested | | |
| 7 | Variables validated (mandatory, date check) | | |
| 8 | Customisations captured in one update set | | |
| 9 | No unnecessary queries or duplicate logic | | |
| 10 | Every requirement traced to a test case | | |
| | **Total (out of 100)** | | |

Suggested update set: create **BW Onboarding** under **System Update Sets > Local Update Sets** and make it current before Step B so all changes are captured.

---

## 6. Escalation notes

### Escalation 1: Scope creep
**To:** Engagement Lead
**Issue:** The client asked to push new hire data to their payroll system in real time. This is not in the agreed scope.
**Impact:** Needs a custom integration (about 2 to 3 weeks), payroll system access, and security review. It would delay go-live.
**Options:** (a) Raise a change request and quote it separately. (b) Deliver a weekly CSV export as a stopgap. (c) Decline for this phase.
**Recommendation:** Option (b) now, with (a) planned for phase 2. Please confirm before I reply to the client.

### Escalation 2: Data privacy risk
**To:** Engagement Lead
**Issue:** The form could collect personal email and national ID numbers, and all fulfillers can read the request variables.
**Impact:** Unnecessary exposure of personal data to IT and Facilities staff, a compliance risk.
**Options:** (a) Remove the fields. (b) Keep them but restrict visibility with variable-level read roles. (c) Store them in a separate HR-only table.
**Recommendation:** Option (a) for this release, since fulfillers do not need them. If HR needs them later, use (c). Need your decision before go-live.

---

## 7. README template
```
# Employee Onboarding Automation (ServiceNow)
Problem: manual, untracked onboarding by email.
Solution: catalog item + approval + conditional tasks + notifications.
Built with: Catalog Builder, UI Policy, Client Script, Flow Designer, Notifications, User Criteria.
Tested: [X] test cases, [X] passed, [X] defects found and fixed.
Quality score: [X]/100.
Screenshots: /screenshots
What I'd add next: dashboard, payroll integration (change request), more regression tests.
```

---

## 8. Interview prep (know these)
1. **What problem did you solve?** Replaced email-based onboarding with one tracked request, with approval and automatic tasks.
2. **Request vs requested item vs catalog task?** The request is the order (REQ). The requested item (RITM) is the specific thing ordered. Catalog tasks (SCTASK) are the work items fulfillers complete.
3. **Why groups instead of users?** People change roles and leave; group assignment avoids hard-coding and keeps the flow reusable.
4. **What does a UI Policy do vs a client script?** A UI Policy shows, hides or makes fields mandatory without code. A client script runs JavaScript in the browser for logic like date validation.
5. **How did you handle rejection?** The flow's else branch emails HR and closes the request without creating tasks.
6. **How did you restrict access?** User Criteria on the catalog item so only the `bw_hr` role can order.
7. **What did you escalate and why?** Payroll integration scope creep and a data privacy risk. Both needed the lead's decision.
8. **Something that went wrong?** (Use a real example from your build, such as a flow not triggering because the catalog item was not selected, and how you found it in Flow Execution details.)
9. **What would you improve?** Dashboard, SLA on IT tasks, regression test suite for upgrades.
