---
name: corporate-spend-management-playbook
description: >-
  Build a free Corporate Spend Management module on Semantius. Also use for
  requests to build spend control, corporate card or vendor bill systems, in
  any wording. Typical entities: Approvals, Employees, Card Transactions,
  Cards, Departments, Expense Categories, Reimbursements, Bank Accounts,
  Expense Reports, Expenses, Vendors, Expense Policies, Policy Rules, Bill
  Lines, Bills, GL Accounts, Bill Payments, Bill Payment Lines, Vendor Bank
  Accounts, Budget Lines, Budgets, Purchase Order Lines, Purchase Orders,
  Purchase Request Lines, Purchase Requests, Mileage Rates, Approval Rule
  Steps, Approval Rules. Agent-first system of record: entities,
  relationships, roles, permissions, rules and business logic, from a data
  model driven by metadata.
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

- Approvals. Record who approved or rejected each expense, purchase or bill,
  and when. Entities: Approvals, Employees.
- Corporate cards. Keep company cards with their holder and limit, and
  record and explain every charge made on them. Entities: Card Transactions,
  Cards, Departments, Employees, Expense Categories.
- Expense reimbursement. Pay employees back for approved expenses and record
  when, how and how much was paid. Entities: Reimbursements, Bank Accounts,
  Departments, Employees, Expense Categories, Expense Reports, Expenses.
  Enums: Payment Method.
- Vendors. Keep one record of every company or person the company buys from,
  with address, terms and status. Entities: Vendors. Enums: Payment Term,
  Vendor Category.

**Common:**

- Expense policies. Set what employees may spend, by category and amount,
  and when a receipt is needed. Entities: Expense Policies, Policy Rules,
  Expense Categories, Expenses.
- Vendor bills. Record vendor bills, code them and get them approved for
  payment. Entities: Bill Lines, Bills, Departments, GL Accounts, Vendors.
  Enums: Payment Term.
- Accounting codes. Assign the ledger account and department to every
  expense, card charge and bill. Entities: GL Accounts, Card Transactions,
  Departments, Expense Categories, Expenses.
- Bill payments. Pay vendors, record method, date and bank account, and
  which bills each payment covers. Entities: Bill Payments, Bank Accounts,
  Bill Payment Lines, Bills, Vendor Bank Accounts, Vendors. Enums: Payment
  Method.
- Budgets. Plan amounts by department, category and period and compare them
  with committed and actual spend. Entities: Budget Lines, Budgets, Bill
  Lines, Bills, Card Transactions, Departments, Expense Categories, Expenses,
  GL Accounts, Purchase Order Lines, Purchase Orders.
- Purchase requests. Employees ask to buy something before the money is
  committed, with items, price, vendor and reason. Entities: Purchase Request
  Lines, Purchase Requests, Departments, Employees, Expense Categories,
  Vendors. Enums: Unit of Measure.
- Mileage reimbursement. Pay employees for driving their own car, by
  distance and the rate in force on that date. Entities: Mileage Rates,
  Employees, Expenses.
- Approval rules. Set once who must approve, in which order, by amount,
  department or category. Entities: Approval Rule Steps, Approval Rules,
  Approvals, Departments, Employees.

**Also available:**

- Accounting export. Hand approved and coded spending to the accounting
  system in batches and keep what was sent and accepted. Entities: Accounting
  Exports, Expenses, GL Accounts.
- Purchase orders. Send the vendor a numbered order with items, quantities
  and prices, and track what is still open. Entities: Purchase Order Lines,
  Purchase Orders, Departments, Purchase Requests, Vendors. Enums: Payment
  Term, Unit of Measure.
- Receipt matching. Collect receipts as they come in and match each one to
  its expense or card charge. Entities: Receipts, Card Transactions, Expenses.
- Expense splits. Divide one expense or card charge across several
  categories, departments or projects. Entities: Expense Splits, Card
  Transactions, Departments, Expense Categories, Expenses.
- Card statement reconciliation. Match the charges of a period to the card
  issuer's statement and settle the differences. Entities: Card Statements,
  Card Transactions, Cards.
- Spend limits. Give one employee or a small group an approved amount for a
  purpose and period, and stop or question spending above it. Entities: Spend
  Limits, Card Transactions, Employees, Expenses.
- Vendor contracts. Keep vendor contracts with value, term, notice date and
  owner. Entities: Vendor Contracts, Employees, Vendors. Enums: Contract Type.
- Vendor tax forms. Collect Form W-9 from vendors and know who needs a Form
  1099 at year end. Entities: Vendor Tax Forms, Vendors. Enums: Tax
  Classification.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Card requests. Entities: Card Requests, Cards, Employees.
- Spend by project. Entities: Bill Lines, Expenses, Projects.
- Coding rules. Entities: Coding Rules, Departments, Expense Categories,
  Expenses, GL Accounts, Vendors.
- Expense attendees. Entities: Expense Attendees, Expenses.
- Location coding. Entities: Expenses, Locations.
- Approval delegation. Entities: Approval Delegations, Approvals,
  Employees.
- Policy violations. Entities: Card Transactions, Expense Policies,
  Expenses, Policy Rules, Policy Violations.
- Software subscriptions. Entities: Employees, Software Subscriptions,
  Vendors.
- Foreign currency spending. Entities: Currencies, Exchange Rates,
  Expenses.
- Vendor contacts. Entities: Vendor Contacts, Vendors.
- Employee repayments. Entities: Card Transactions, Employee Repayments,
  Employees.
- Multiple legal entities. Entities: Bills, Expenses, Legal Entities.
- Receiving. Entities: Goods Receipt Lines, Goods Receipts, Locations,
  Purchase Order Lines, Purchase Orders.
- Recurring bills. Entities: Bills, Recurring Bills, Vendors.
- Vendor onboarding. Entities: Employees, Vendor Requests, Vendors.
- Travel requests. Entities: Employees, Expenses, Travel Requests.
- Vendor credits. Entities: Bills, Vendor Credit Applications, Vendor
  Credits, Vendors.
- Vendor documents. Entities: Vendor Documents, Vendors.
- 1099 tax reporting. Entities: 1099 Forms, Bill Payments, Vendor Tax
  Forms, Vendors.
- Cost center coding. Entities: Cost Centers, Expenses.
- Sales and use tax coding. Entities: Bills, Expenses, Tax Codes.
- Spend programs. Entities: Spend Limits, Spend Programs.
- Payment runs. Entities: Bill Payments, Bills, Payment Runs.
- Per diems. Entities: Employees, Expenses, Per Diem Rates.
- Vendor quotes. Entities: Purchase Requests, Vendor Quotes, Vendors.
- Merchant restrictions. Entities: Cards, Merchant Categories, Merchant
  Restrictions, Merchants.
- Budget changes. Entities: Budget Changes, Budget Lines, Budgets.
- Card disputes. Entities: Card Disputes, Card Transactions, Cards.
- Purchase order changes. Entities: Purchase Order Changes, Purchase
  Orders.
- Purchasing catalog. Entities: Catalog Items, Purchase Request Lines,
  Purchase Requests, Vendors.
- Accruals. Entities: Accruals, GL Accounts, Vendors.
- Billable expenses. Entities: Customers, Expenses.
- Prepaid expense amortization. Entities: Amortization Schedules, Bills,
  GL Accounts.
- Purchase intake questions. Entities: Intake Answers, Intake Questions,
  Purchase Requests, Request Forms.
- Vendor reviews. Entities: Vendor Reviews, Vendors.
- Expense delegates. Entities: Employees, Expense Delegates.
- Missing receipt affidavits. Entities: Employees, Expenses, Missing
  Receipt Affidavits.
- Shared spend limits. Entities: Employees, Spend Limit Members, Spend
  Limits.
- Expense audits. Entities: Expense Audits, Expense Reports, Expenses.
- Cash advances. Entities: Cash Advances, Employees, Expense Reports,
  Expenses.
- Catalog bundles. Entities: Catalog Bundle Items, Catalog Bundles,
  Catalog Items.
- Healthcare provider spending. Entities: Expense Attendees, Expenses,
  Healthcare Providers.
- Mileage trips. Entities: Employees, Expenses, Mileage Rates, Mileage
  Trips.
- Per diem claims. Entities: Employees, Expense Reports, Per Diem Claims,
  Per Diem Rates.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- General Ledger Accounting (Bank Accounts, Cost Centers, Currencies,
  Customers, Departments, Exchange Rates, GL Accounts, Legal Entities,
  Projects, Tax Codes, Vendors)
- Human Resources and Payroll (Bank Accounts, Cost Centers, Currencies,
  Departments, Employees, Exchange Rates, GL Accounts, Legal Entities,
  Locations)
- Travel Booking (Employees)
- Card Issuing and Banking (Bank Accounts)
- Strategic Sourcing (Vendors)
- Contract Lifecycle Management (Vendors)
- Inventory Management (Employees, Locations, Vendors)
- Financial Planning (Cost Centers, Departments, GL Accounts, Legal
  Entities)
- Accounts Receivable (Customers)
- Treasury Management

Similar products: Airbase by Paylocity, BILL Spend & Expense, Brex,
Expensify, Procurify, Ramp.

**Notes (modeling facts the build applies):**

- Expense belongs to an Expense Report, which the employee submits for
  approval and which a Reimbursement pays.
- Expense records the place and, for a meal or gift, the people who
  benefited and their business relationship (tax law).
- Card Transaction records the sales tax charged (state use tax law).
- Vendor records the date and result of the sanctions check (sanctions law).
- Bill Payment records the tax withheld (backup withholding law).

**Implementation notes (not part of the build):**

What systems of this kind can do with these entities beyond keeping their
records, such as exchanging data with another system, the most used first.
The module works without it, with records entered by hand. A note belongs to
all the entities it names: when one of them is not built, because the user
left out its feature or the entity, the note is dropped too. Set none of it
up during the build, and do not ask about it. Step 5 writes it down for the
user.

- Card transaction feed (Card Transactions, Cards): Bring in every card
  charge from the bank or card company as it happens.
- Accounting system sync (Bills, Card Transactions, Expenses, GL Accounts,
  Vendors): Send approved and coded spending to the accounting system and
  bring back accounts and vendors.
- Receipt reading (Card Transactions, Expenses): Read merchant, date and
  amount from a photographed or emailed receipt and match it to the charge.
- Bill reading (Bill Lines, Bills): Read vendor, amounts, lines and due
  date from a bill that arrives by email or upload.
- Reimbursement payout (Reimbursements): Send approved reimbursements to
  employees' bank accounts.
- Bill payment sending (Bill Payments): Send approved payments to vendors
  by ACH, check, card or wire.
- Card issuing and control (Cards, Spend Limits): Create a physical or
  virtual card at the issuer and enforce its limit when it is used.
- Employee sync from the HR system (Departments, Employees): Bring in new,
  changed and departed employees from the HR system.
- Mileage distance calculation (Expenses, Mileage Rates): Work out the
  miles of a drive from a map or the phone's location.
- 1099 electronic filing (Bill Payments, Vendor Tax Forms, Vendors): File
  1099 forms with the IRS and send copies to vendors at year end.
- Exchange rate import (Exchange Rates): Fetch the daily exchange rates
  from a rate service.
- Vendor self-service portal (Vendor Bank Accounts, Vendor Tax Forms,
  Vendors): Let vendors enter their bank details and tax form and see their
  payments, without an account in this system.
- Taxpayer ID check (Vendors): Check a vendor's name and taxpayer ID with
  the IRS matching service.
- Travel booking import (Expenses, Travel Requests): Bring in booked trips
  and their costs from a travel booking system.
- Receipts from merchants (Merchants, Receipts): Fetch receipts directly
  from merchants and mailboxes, such as ride, food delivery or online store
  accounts.
- Contract reading (Vendor Contracts): Read dates, value and terms from an
  uploaded contract file.
- Ordering from supplier websites (Purchase Request Lines, Purchase
  Requests): Let the requester fill a cart on a supplier's website and bring
  it back as a request.
- Software price benchmarks (Software Subscriptions, Vendor Contracts):
  Compare the price paid for software with what other companies pay.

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
   Card requests, Spend by project, Coding rules, Expense attendees,
   Location coding and 39 more. Just ask if you want to see the full list."
   This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Expense policies, Vendor bills,
   Accounting codes, Bill payments, Budgets, Purchase requests, Mileage
   reimbursement, Approval rules), and apply any feature choices already
   named in the request. Also available features (Accounting export,
   Purchase orders, Receipt matching, Expense splits, Card statement
   reconciliation, Spend limits, Vendor contracts, Vendor tax forms) are
   included only when the request or questionnaire chooses them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features, each with what it does and the entities it
   holds, say "We recommend including all of these" and ask whether the user
   wants them all. The reply is "all", "none" or the features the user
   wants. After the answer, list the also available features the same way,
   without a recommendation, and ask "Do you want any of these too?" The
   reply is "none", "all" or the features the user wants. With one feature
   in a list, ask in the singular. An included feature brings all its
   entities and enums. A feature that is not included brings none of them.
   An entity that an included feature also has is still built.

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

   Before that response, write
   `corporate-spend-management-automations-requirements.md` with the
   implementation notes whose entities are all in the module now, in the
   folder you work in, or hand it to the user as a file when there is none.
   Leave out every note with an entity that was not built. For each one:
   what has to happen, the entities it works with, how the work is done by
   hand until then, and what is to be decided (the tool, the connection, how
   often). Set nothing up and ask nothing. When no note is left, write no
   file.

   After the counts, tell the user in one sentence where the file is and
   that the module works without it.

   The user can have any of them set up later, in a separate session, or
   connect it with a tool such as Zapier. When you are asked to, pick the
   most direct way the other tool supports: a webhook if it can send its
   changes, otherwise a schedule for the agent, otherwise a file import.
