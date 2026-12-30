# Time off carryover request

A Workday Extend app. The source validates in Workday's App Builder with no issues and passes Workday's static audit tooling. It has not been deployed or run yet. The section "What is not verified" says exactly where that leaves it.

## What it is

A Workday Extend app in which an employee asks to carry unused time off into the next plan year. The employee picks one of their time off plans, sees its current balance read from Workday's Absence Management REST API, enters the amount to carry over and a reason, and submits. The request is saved to a custom business object and sent into a business process, where an approver approves or denies it. A second page shows the request as read-only details when someone opens the business process event, and a report lists every request.

It follows the pattern of Workday's `promotion-nomination` community example (save an object, start a business process on it, show it again from the event) and applies it to absence.

## What's inside

- `appManifest.json`: the app's name and reference id.
- `model/CarryoverRequest.businessobject`: the request. Worker, plan name and ID, the balance, unit and as-of date at the moment of the request, the amount asked for, the plan year end and the reason.
- `model/CarryoverRequestApproval.businessprocess`: one approval step with Approve and Deny, targeting the business object.
- `model/TimeOffCarryover.securitydomain`: the security domain both pages, the task, the report and the business object use.
- `model/RequestTimeOffCarryover.task`: the task that opens the request page.
- `model/CarryoverRequests.report`: one row per request, for whoever administers time off.
- `presentation/requestCarryover.pmd`: the request page (route `/`). Reads the signed-in worker and their balances, fills the read-only balance fields when a plan is picked, and on submit saves the request and starts the business process.
- `presentation/requestDetails.pmd`: the read-only page (route `/requestDetails/{eventId}`). Loads the business process event, follows it to the saved request and displays it.
- `presentation/timeoffcarryoverrequest_thdstl.amd`: the app definition. Two routes and four data providers (`workday-common`, `workday-absence`, `workday-bp`, `app`), all built on `apiGatewayEndpoint`.
- `presentation/timeoffcarryoverrequest_thdstl.smd`: the site definition, with the SSO authentication scheme.

## How to use it

1. **Open the task** Request Time Off Carryover.
2. **Pick a plan.** The list comes from `GET absenceManagement/v5/balances?worker={id}` for the signed-in worker. Picking a plan fills in its current balance, unit and as-of date. These fields are read-only.
3. **Complete the request.** Enter the amount to carry over, the date the plan year ends and the reason.
4. **Submit.** The page posts the request to the `carryoverRequests` collection, then posts to `carryoverRequestApprovalEvents` with that request as the business process target. The balance saved with the request is taken from the API response, not from the fields on the page.
5. **Approve or deny.** The approver opens the business process event and lands on `requestDetails`, which shows the worker, plan, balance, amount, plan year end and reason.

To test once deployed: sign in as a worker with at least one time off plan and run through the steps, then sign in as the approver and open the event. Also try a worker with no balances, who should see an empty plan list and be unable to submit.

## Before you deploy

- **App reference id.** `timeoffcarryoverrequest_thdstl` is the id from my personal developer account: the app name, an underscore and the suffix of my organization (`thdstl`). It appears in `appManifest.json`, in the names of the `.amd` and `.smd` files and inside both. Replace it everywhere with the app name plus your own organization's suffix, which App Builder shows when you create an app. The pages themselves use `site.applicationId`.
- **Security.** Map the `TimeOffCarryover` domain to the security groups for the employees who may submit and the approvers who decide. The signed-in worker also needs one of the domains that secure the balances endpoint, for example Self-Service: Time Off Balances.
- **API version.** The `workday-absence` data provider in the `.amd` file points at `absenceManagement/v5`. Change it there if your tenant uses another version.
- **Plan list.** The balances call is not filtered by category, so leave of absence types and absence tables the worker has balances for appear in the list as well. To show time off plans only, add the `category` query parameter with your tenant's Time Off category ID.
- **Business process events collection.** `carryoverRequestApprovalEvents` follows the naming of the business process file. Confirm the collection name App Builder shows for your business process.
- **Workers with more than one position.** The balances response carries a `position` on each row, so a worker with several positions may get one row per position for the same plan. The page matches on the plan ID and takes the first row. Check this against a multi-position worker before relying on it.
- **Carryover limit.** The Absence Management REST API returns balances, not a plan's carryover limit, so the app does not check the request against one. The approver makes that judgement.

## How it was checked

Run on 30 December 2026, with no tenant involved.

| Check | What it covers | Result |
|---|---|---|
| App Builder's Validate, after uploading this source as a zip to my personal developer account | Every component: app and site metadata, both pages, the task, the security domain, the business object, the business process and the report | No validation issues |
| Arcane Auditor v2.0.0, with the rule configuration Workday's examples repository uses on pull requests | 48 rules over the `.pmd`, `.amd` and `.smd` files | No findings |
| The examples repository's own packaging rules and metadata validator | Folder name, `example.json`, README sections, app reference ids | No findings |
| `pmd_lint.py` from Workday's `extend-page-lint` example | 27 rules, each from a failure reproduced on a development tenant | 2 pages, no findings |

A check that passes proves little unless it has been shown to fail, so each one was also run on something that should fail:

- The same audit reports 5 advisory findings on Workday's own `promotion-nomination` example.
- On a copy of this app with four mistakes planted (a hardcoded API host, a missing `failOnStatusCodes`, a `console` call and a widget without an `id`), it reports 4 blocking findings and 1 advisory finding.
- The page lint reports 28 findings on its own failing sample.

To repeat the audit, copy this folder into `examples/` in a clone of https://github.com/Workday/WorkdayDeveloperProgram and run:

```
./scripts/install-arcane.sh
node scripts/audit-examples.mjs --dirs examples/time-off-carryover-request
python examples/extend-page-lint/pmd_lint.py examples/time-off-carryover-request/presentation/*.pmd --amd examples/time-off-carryover-request/presentation/timeoffcarryoverrequest_thdstl.amd
```

## What is not verified

Nothing here has run. A static audit reads the files; it cannot tell whether the tenant accepts them or whether the page behaves as intended. Still to be confirmed on a development tenant:

- that the balances call returns what the specification says for a real worker. The fields the page reads (`absencePlan.id`, `absencePlan.descriptor`, `quantity`, `unit.descriptor`, `effectiveDate`) were confirmed on 30 December 2026 against the response schema that Workday's Developer Agent shows for `GET absenceManagement/v5/balances`, but no call has been made
- the events collection name, and that the approval step opens the details page
- the security configuration

I have requested a personal development tenant through Workday's Open Access Beta. This section is updated when the app has been deployed and tested.

## How it was built

I planned this app with an AI coding assistant (Claude) and approved the design. The assistant wrote the source, modelled file for file on Workday's `promotion-nomination` example, and ran the audit. I looked up the Absence Management endpoints, their query parameters, their security domains and the balances response schema with Workday's Developer Agent, created the app in App Builder from this source and ran its validator.

Still mine to do: deploy it to a development tenant, test it and fix what the tenant rejects.

## Sources

- Workday Developer Program examples: https://github.com/Workday/WorkdayDeveloperProgram (Apache-2.0). The file shapes follow `examples/promotion-nomination`.
- Arcane Auditor: https://github.com/Developers-and-Dragons/ArcaneAuditor (MIT).
