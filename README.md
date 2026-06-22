# Microsoft 365 — Exchange Online Administration Lab

A hands-on lab demonstrating core **Exchange Online** administration tasks in the **Microsoft Exchange Admin Center (EAC)**: shared mailboxes, delegated mailbox permissions, distribution groups, compliance holds, mail flow (transport) rules, and a real-world **RBAC troubleshooting** scenario.

> **Lab disclaimer:** This was built in a personal Microsoft 365 Business Premium test tenant under the fictional company name *"Great River Financial Services Inc."* All users (John Doe, Sally Moe, Manvir Singh, Aman Singh) are test accounts. This is a self-built lab for skills development — not production work for a real employer.

---

## Overview

This project covers the day-to-day Exchange Online tasks a Help Desk / Service Desk / MSP technician is expected to handle, plus a genuine troubleshooting chain that surfaced while configuring admin-side mailbox recovery. Each step was performed in the modern Exchange Admin Center and documented with screenshots.

A "financial services" theme was chosen deliberately, because regulated industries drive many real Exchange requirements — long mailbox retention, confidentiality disclaimers on outbound mail, and tightly controlled administrative permissions.

---

## Technologies Used

- **Microsoft 365 Business Premium** (test tenant)
- **Exchange Online**
- **Exchange Admin Center (EAC)** — `admin.exchange.microsoft.com`
- **Exchange Online RBAC** (management roles & role groups)
- **Transport rules** (mail flow rules)
- **Litigation Hold** (compliance / eDiscovery preservation)

---

## Lab Environment

| Item | Detail |
|------|--------|
| Tenant domain | `GreatRiverFinancialServices.onmicrosoft.com` (no custom domain) |
| Test users | Aman Singh (admin), John Doe, Sally Moe, Manvir Singh |
| Admin role | Global Administrator |
| Console | Modern Exchange Admin Center |

---

## Objectives

1. Create and configure a **shared mailbox** for a Help Desk function.
2. Delegate **Full Access** and **Send As** permissions to support staff.
3. Build a **distribution group** for company-wide email.
4. Enable **Litigation Hold** for long-term mailbox retention.
5. Investigate and document an **Exchange RBAC permission gap** for admin-side deleted-item recovery.
6. Create an outbound **mail flow rule** that appends a confidentiality disclaimer.

---

## Implementation Steps

### Phase 0 — Access the Exchange Admin Center

Signed in to the Exchange Admin Center and reviewed the navigation (Recipients, Mail flow, Roles, Organization, etc.).

![EAC dashboard](./Screenshots/01-eac-dashboard.png)

---

### Phase 1 — Create a Shared Mailbox

Created a shared mailbox to act as a central Help Desk inbox. The preferred alias `helpdesk` was already in use, so the alias was set to `ithelpdesk` — a good reminder that an **alias must be unique** within the tenant.

- **Display name:** IT Help Desk
- **Alias / address:** `ithelpdesk@GreatRiverFinancialServices.onmicrosoft.com`

![Create shared mailbox](./Screenshots/02-shared-mailbox-create.png)

![Shared mailbox created](./Screenshots/03-shared-mailbox-created.png)

---

### Phase 2 — Delegate Mailbox Access (Full Access + Send As)

Granted two support users (John Doe and Sally Moe) delegated access to the shared mailbox.

- **Read and manage (Full Access)** — lets a delegate *open* the mailbox and act as its owner.
- **Send As** — lets a delegate *send* mail so it appears to come **from the shared mailbox** rather than from their own name.

**Why both matter:** Full Access alone lets a user open the mailbox, but their replies still show *their own* name. Adding **Send As** is what makes replies appear to come from "IT Help Desk." This is a classic Help Desk troubleshooting point.

![Delegation tab — before](./Screenshots/04-delegation-before.png)

![Add Full Access](./Screenshots/05-fullaccess-add.png)

![Add Send As](./Screenshots/06-sendas-add.png)

Result — **Send as (2)** and **Read and manage (Full Access) (2)**:

![Delegation tab — after](./Screenshots/07-delegation-after.png)

---

### Phase 3 — Create a Distribution Group

Built an **All Staff** distribution group for company-wide announcements.

- **Type:** Distribution
- **Owner:** Aman Singh
- **Members:** John Doe, Manvir Singh, Sally Moe
- **Alias:** `allstaff`
- **Communication:** External senders **disabled** (internal-only)
- **Joining:** Closed (owners add members) · **Leaving:** Open

**Distribution group vs. shared mailbox:** a distribution group *forwards* a copy of each message to every member's own inbox; a shared mailbox is a *single* mailbox multiple people open and manage. Different tools for different jobs.

![Groups — add a group](./Screenshots/08-groups-add.png)

![Assign owner](./Screenshots/09-dist-group-owners.png)

![Group settings](./Screenshots/10-dist-group-settings.png)

![All Staff created](./Screenshots/11-dist-group-created.png)

---

### Phase 4 — Litigation Hold + RBAC Troubleshooting

#### 4a. Enable Litigation Hold

Enabled **Litigation Hold** on John Doe's mailbox to preserve all content — including items the user deletes or edits — which is exactly the kind of retention a financial firm needs.

- **Duration:** 2555 days (≈ 7 years, a common financial-sector retention period)

![Litigation hold — Others tab](./Screenshots/12-litigation-hold-others-tab.png)

![Litigation hold enabled](./Screenshots/13-litigation-hold-enabled.png)

![Litigation hold confirmation](./Screenshots/14-litigation-hold-confirmation.png)

> **Litigation Hold vs. retention policy:** Litigation Hold preserves *everything* in a **specific mailbox** (indefinitely or for a set duration) for legal/compliance reasons. A retention policy applies broadly across the org with rules about what to keep or delete and when.

#### 4b. Recover Deleted Items — an RBAC permission gap

Attempting to open **Recover deleted items** for John Doe returned:

> *"You do not have permission to edit this information."*

This is **not** a "nothing to recover" message — it's **Exchange RBAC** in action.

![Recover deleted items — permission denied](./Screenshots/15-recover-deleted-permission-denied.png)

**Diagnosis:** Being a **Global Administrator does not grant every Exchange permission.** Exchange Online has its **own management-role layer** on top of Entra roles. Admin-side recovery of another user's deleted items is governed by the **`Mailbox Import Export`** management role, which is **not assigned to anyone by default** — not even Global Admins — because reaching into a user's deleted mail (and exporting it) is sensitive.

**Attempted fix:** Built a dedicated, least-privilege **role group** containing only the `Mailbox Import Export` management role, with the admin account as the sole member.

> A key gotcha caught here: the role picker also contains **`Application MailboxItem.ImportExport`**, which is an **app-only** permission ("without a signed-in user") and is the *wrong* role for an interactive admin. The correct choice is the management role named simply **`Mailbox Import Export`**.

![Correct management role selected](./Screenshots/16-rbac-role-correct.png)

![Admin assigned as member](./Screenshots/17-rbac-admin-assigned.png)

![Role group review](./Screenshots/18-rbac-role-group-review.png)

**Final blocker:** Saving the role group failed with:

> *"The command you tried to run isn't currently allowed in your organization. To run this command, you first need to run the command: `Enable-OrganizationCustomization`."*

![Enable-OrganizationCustomization error](./Screenshots/19-enable-org-customization-error.png)

**Root cause:** New Microsoft 365 tenants initially **share a configuration template** with other tenants in the datacenter. Until `Enable-OrganizationCustomization` is run (a **one-time, PowerShell-only** command), you cannot create custom org-level objects such as custom RBAC role groups.

**Resolution / next step:** Remediation requires Exchange Online PowerShell (`Connect-ExchangeOnline` → `Enable-OrganizationCustomization`), which is tracked as a follow-up PowerShell project. Documented here as a complete troubleshooting chain.

> **The takeaway:** one greyed-out button → a full RBAC investigation: *Global Admin ≠ all Exchange permissions → identified the correct management role → distinguished it from the app-only role → hit (and explained) the tenant-customization prerequisite.*

---

### Phase 5 — Mail Flow Rule (Outbound Disclaimer)

Created a **transport rule** that appends a confidentiality disclaimer to outbound email.

- **Condition:** The recipient **is external/internal → Outside the organization** (only stamps mail leaving the company, not internal staff-to-staff mail).
- **Action:** Apply a disclaimer → **Append** the disclaimer text.
- **Fallback:** **Wrap** (if the disclaimer can't be inserted — e.g. encrypted mail — wrap the original in a new message so it still goes through).
- **Mode:** Enforce.

![Mail flow rule — conditions](./Screenshots/20-mailflow-rule-conditions.png)

![Fallback action — Wrap](./Screenshots/21-mailflow-fallback-wrap.png)

![Rule settings — Enforce](./Screenshots/22-mailflow-rule-settings.png)

![Transport rule created](./Screenshots/23-mailflow-rule-created.png)

> **Interview note — fallback actions:** **Wrap** (envelope the original), **Ignore** (send without the disclaimer), **Reject** (bounce the message). Wrap is the standard safe default.
>
> **Note:** Newly created transport rules can land in a **Disabled** state — confirm the rule shows **Enabled** in the Rules list (toggle it on if needed).

---

## Skills Demonstrated

- Shared mailbox creation and lifecycle (alias uniqueness, address management)
- Mailbox delegation: **Full Access** vs **Send As** (and why both are needed)
- Distribution group creation and membership/join settings
- **Litigation Hold** configuration and retention concepts
- **Exchange Online RBAC**: management roles, role groups, least-privilege design
- Distinguishing **management roles** from **application (app-only) roles**
- Diagnosing the **`Enable-OrganizationCustomization`** tenant prerequisite
- **Transport rules**: conditions, actions, fallback behavior, rule modes
- Structured troubleshooting and clear technical documentation

---

## Resume Summary

> Built a Microsoft 365 / Exchange Online lab covering shared mailboxes, delegated permissions (Full Access & Send As), distribution groups, Litigation Hold, and outbound mail flow disclaimer rules. Diagnosed an Exchange RBAC permission gap for admin-side deleted-item recovery — identified the correct `Mailbox Import Export` management role, distinguished it from the app-only equivalent, and traced the blocker to the `Enable-OrganizationCustomization` tenant prerequisite.

---

## Notes

- All work performed in the modern Exchange Admin Center.
- The Recover Deleted Items RBAC fix is intentionally left documented-but-unapplied, pending an Exchange Online PowerShell follow-up to run `Enable-OrganizationCustomization`.
- Tenant, company name, and all users are fictional and exist solely for skills demonstration.
