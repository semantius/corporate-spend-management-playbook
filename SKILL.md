---
name: corporate-spend-management-playbook
description: >-
  Build a free Corporate Spend Management module on Semantius. Use for
  requests to build a Corporate Spend Management, spend control, corporate
  card or vendor bill system, in any wording. Typical entities: GL Account,
  Expense, Department, Employee, Expense Category, Approval, Card Transaction,
  Company Card, Accounting Export, Reimbursement, Receipt, Approval Rule,
  Policy Rule, Spend Policy, Vendor, Expense Report, Approval Rule Step, Bill,
  Bill Line, Mileage Claim, Mileage Rate, Coding Rule, Cost Split. Agent-first
  system of record: entities, relationships, roles, permissions, rules and
  business logic, from a data model driven by metadata.
---

# Corporate Spend Management Playbook

Build a Corporate Spend Management module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on the user's instance is unknown until the
module-exists check below. If it exists, extend it. If it does not
exist, build it new.

Features. The core features are always included. Common features are
included in the common setup. Also available features are included only when
the user chooses them in the questionnaire. Every entity and enum belongs to
every feature that needs it and is built once, when at least one of its
features is included, adjusted only by naming rules and by deduplication
against the user's instance.

**Core:**

- Accounting codes. Entities: GL Account.
- Expense claims. Entities: Expense, Department, Employee, Expense Category.
- Spend approvals. Entities: Approval.
- Company cards. Entities: Card Transaction, Company Card.
- Accounting export. Entities: Accounting Export, GL Account.
- Employee reimbursements. Entities: Reimbursement.
- Receipt collection and matching. Entities: Receipt.
- Approval rules. Entities: Approval Rule, Approval.

**Common:**

- Spending policies. Entities: Policy Rule, Spend Policy.
- Vendor directory. Entities: Vendor. Enums: Payment Term, Vendor Category.
- Expense reports. Entities: Expense Report.
- Multi-step approvals. Entities: Approval, Approval Rule, Approval Rule
  Step.
- Vendor bills. Entities: Bill, Bill Line, Vendor. Enums: Payment Term.
- Mileage claims. Entities: Mileage Claim, Mileage Rate.
- Automatic coding rules. Entities: Coding Rule, GL Account, Vendor.
- Cost splitting. Entities: Cost Split.

**Also available:**

- Card statement reconciliation. Entities: Card Statement, Card Transaction,
  Company Card.
- Vendor payments. Entities: Vendor Payment, Bill, Vendor. Enums: Payment
  Method.
- Card requests. Entities: Card Request, Company Card.
- Spend by location. Entities: Location.
- Payment runs. Entities: Payment Run, Bill, Vendor, Vendor Bank Account,
  Vendor Payment. Enums: Payment Method.
- Purchase requests. Entities: Purchase Request, Purchase Request Line,
  Vendor. Enums: Unit of Measure.
- Vendor tax forms. Entities: Vendor Tax Form, Vendor.
- Foreign currency spend. Entities: Currency, Exchange Rate.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Shared spending limits. Entities: Card Transaction, Company Card, Spend
  Limit.
- Budgets. Entities: Budget.
- Spend by project. Entities: Project.
- Expense attendees. Entities: Expense Attendee.
- Policy violations. Entities: Policy Rule, Policy Violation, Spend
  Policy.
- Several legal entities. Entities: Legal Entity.
- Purchase orders. Entities: Purchase Order, Purchase Order Line, Vendor.
- Recurring bills. Entities: Bill, Recurring Bill, Vendor.
- Spend by cost center. Entities: Cost Center.
- Vendor credits. Entities: Bill, Vendor, Vendor Credit.
- Approval stand-ins. Entities: Approval, Approval Delegation.
- Employee repayments. Entities: Card Transaction, Company Card, Employee
  Repayment.
- Vendor onboarding. Entities: Vendor, Vendor Request.
- Software subscriptions. Entities: Software Subscription, Vendor.
- Card disputes. Entities: Card Dispute, Card Transaction, Company Card.
- Detailed budgets. Entities: Budget, Budget Line.
- Goods receipts. Entities: Goods Receipt, Goods Receipt Line, Purchase
  Order, Purchase Order Line, Vendor.
- Per diem allowances. Entities: Per Diem Claim, Per Diem Rate.
- Sales and use tax. Entities: Tax Code.
- Spend programs. Entities: Company Card, Spend Limit, Spend Program.
- Travel requests. Entities: Travel Request.
- Trip costs. Entities: Trip.
- Vendor contacts. Entities: Vendor, Vendor Contact.
- Vendor contracts. Entities: Vendor, Vendor Contract.
- Budget changes. Entities: Budget, Budget Change.
- Cash advances. Entities: Cash Advance.
- Expense audits. Entities: Expense Audit.
- Prepaid cost spreading. Entities: Amortization Schedule.
- Purchase catalog. Entities: Catalog Item, Purchase Request, Purchase
  Request Line, Vendor.
- Purchase order changes. Entities: Purchase Order, Purchase Order Change,
  Purchase Order Line, Vendor.
- Vendor quotes. Entities: Purchase Request, Vendor, Vendor Quote.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- General ledger accounting (Cost Center, Currency, Department, Exchange
  Rate, GL Account, Legal Entity, Location, Project, Tax Code, Vendor)
- Payroll (Cost Center, Currency, Department, Employee, Exchange Rate, GL
  Account, Legal Entity, Location)
- Travel booking (Currency, Employee)
- Strategic sourcing (Vendor)
- Card issuing and payment processing
- Human resources (Cost Center, Department, Employee, GL Account, Legal
  Entity, Location)
- Software asset management (Employee, Vendor)
- Financial planning (Cost Center, Currency, Department, Exchange Rate, GL
  Account)
- Contract management (Vendor)
- Tax filing (Tax Code)
- Inventory management (GL Account, Location, Vendor)
- Customer invoicing

Similar products: BILL Spend & Expense, Brex, Expensify, Paylocity for
Finance, Ramp, Procurify, Navan.

**Notes (modeling facts the build applies):**

- Expense records the date it was submitted (tax rules for untaxed
  reimbursement, state reimbursement laws).
- Expense records the people at a meal or the receiver of a gift, with their
  business relationship (tax rules for proving expenses).
- Vendor Payment records the tax withheld when the vendor's taxpayer number
  is missing or wrong (backup withholding).
- Vendor records the result of its last sanctions check (US sanctions
  rules).
- Bill, Expense and Card Transaction record the sales tax charged and the
  state where the purchase is used (state use tax laws).

Requirements, checked first in step 1. Nothing is built before
they are met. Anything missing is offered together, not one
surprise at a time. The requirements are a Semantius instance,
the companion skill (named use-semantius, or semantius-cli in
environments where skills are uploaded), the Semantius CLI, and
Bun. npx skills is optional. In environments that support it,
npx skills can install a missing skill. Tell the user this list
up front.

## Procedure

1. **Install check.** Tell the user the requirements above, then
   "Checking requirements...". Bun runs the check script. If Bun
   itself is missing, offer to install it first (https://bun.sh).
   The script cannot report its own missing runtime. Then, from
   this skill's directory, run `bun scripts/check-install.ts`.
   The script checks install provenance, the Semantius CLI and
   Bun. It does not update skills. Follow its verdicts together,
   not one at a time. A "stop" verdict means a required piece is
   missing. Offer to install it. Install it if the user says
   yes, then rerun the check. Stop only if the user declines. A
   "warn" verdict means proceed, but tell the user what the
   warning says. One warning needs a separate check first: the
   script cannot see uploaded skills, so missing npx provenance
   does not prove the companion skill is missing. Check the
   available skills for use-semantius and for semantius-cli.
   Either name counts as present, including an uploaded skill.
   Treat the companion skill as missing only if neither name is
   available. If it is missing and this environment supports
   npx skills, offer to install it with
   `npx skills add semantius/semantius-cli`, then rerun the
   check. If skills are uploaded or managed by this environment
   and npx cannot install into it, npx will not fix this. Tell
   the user to add or upload the companion skill from
   https://github.com/semantius/semantius-cli through this
   environment's skill settings or upload. The skill name is
   use-semantius. It may appear as semantius-cli after upload.
   Then rerun this step. Stop only if neither companion skill
   is available and the user declines or cannot add it. Read
   the companion skill instructions before building. Check the
   Semantius CLI version against the companion skill docs. If
   the CLI is outdated, warn the user and continue. Do not stop
   for an outdated CLI. If there is no network, skip the
   version check.

2. **Module-exists check.** Tell the user "Checking the instance
   for an existing module…". Then, from this skill's directory, run
   `bun scripts/check-module.ts`. It reports whether module
   `corporate-spend-management` ("Corporate Spend Management") already exists. It
   also lists other modules holding these entities as overlap
   evidence. An exact hit means extend that module and never
   rebuild it. For overlap, judge it yourself. Generic entities
   prove nothing. Domain entities suggest this domain under
   another name, so extend that module instead of building a
   twin. Inspect existing entities (users, departments, people)
   and reuse them through the companion skill's deduplication.

3. **Questionnaire or common setup.** The features above decide the
   scope: every entity is in at least one of them. Fields, lifecycle
   states, who takes each step and the instance comparison are
   left to the companion skill. Start with the features. The
   companion skill shows the full entity list after this step,
   before anything is created. If the user asks for details
   earlier, show them.

   First read the initial request against the features above. A feature the
   request already asks for or rules out is taken as answered and is not
   asked again.

   Then ask upfront: "We recommend a short questionnaire first, so the setup
   fits your company. Or we can implement the common setup now." In the same
   message, tell the user what else is possible: "On request we can also add
   Shared spending limits, Budgets, Spend by project, Expense attendees,
   Policy violations and 26 more. Just ask if you want to see the full
   list." This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Spending policies, Vendor
   directory, Expense reports, Multi-step approvals, Vendor bills, Mileage
   claims, Automatic coding rules, Cost splitting), and apply any feature
   choices already named in the request. Also available features (Card
   statement reconciliation, Vendor payments, Card requests, Spend by
   location, Payment runs, Purchase requests, Vendor tax forms, Foreign
   currency spend) are included only when the request or questionnaire
   chooses them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features with the entities each holds, say "We recommend
   including all of these" and ask whether the user wants them all. The
   reply is "all", "none" or the features the user wants. After the answer,
   list the also available features the same way, without a recommendation,
   and ask "Do you want any of these too?" The reply is "none", "all" or the
   features the user wants. With one feature in a list, ask in the singular.
   An included feature brings all its entities and enums. A feature that is
   not included brings none of them. An entity that an included feature also
   has is still built.

   After the questionnaire or the common setup, do not ask a second scope
   question.

4. **Build** per the companion skill, as module
   "Corporate Spend Management" with slug `corporate-spend-management`, exactly
   that name and slug, so the next run's check finds it. The
   entity list of the included features is the
   decided scope. Hand it over as decided. Confirm it with the
   user as yes, or add, drop or rename. Never ask all-entities
   versus core-entities. That re-decides scope the user already
   settled. Verify that module verification ends with
   "Nothing created or changed".

5. **Report the counts first.** Start the final response with the
   counts from verification: how many entities, fields, rules and
   relationships were created. If the verification output starts
   with a line containing those counts, copy that counts line
   exactly as the first line of the final response. These numbers
   are the headline result and must always be shown. Never omit
   them, paraphrase them, or partially restate them. Never skip
   the verification run that produces them.
