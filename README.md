# PTO Request Automation (Microsoft 365)

A low-code, low-cost paid-time-off workflow built to replace a manual PTO process: employees request time off in **Microsoft Forms**, **Power Automate** routes the request to their manager for approval, and approved requests become all-day events on a shared **Outlook** calendar.

> **Template notice:** This is a sanitized template of a workflow running in production. Organization names, domains, mailboxes and accounts have been replaced with placeholders (`example.com`). See [Adapting this template](#adapting-this-template).

# How it works

```mermaid
flowchart TD
    A[Employee submits<br/>Request For Time Off Form] --> B[Flow reads response,<br/>looks up profile and manager]
    B --> C[Confirmation email<br/>to employee]
    C --> D{Manager<br/>approval}
    D -- Approve --> E[Approval email to employee]
    E --> F[All-day event created on<br/>shared PTO calendar]
    D -- Reject --> G[Rejection email to employee<br/>Flow ends]
    D -- No response --> H[Approval times out<br/>Employee resubmits]
```

# Requirements

- A Microsoft 365 tenant with **Exchange Online** (the Outlook connector doesn't support on-premises-only Exchange).
- **Power Automate** with standard connectors only (Forms, Office 365 Users, Approvals, Office 365 Outlook). No premium license is needed.
- A **shared mailbox** for the PTO calendar and a licensed **service account** to own the form and flow.
- **Managers assigned** in Microsoft 365 / Entra ID for every employee who submits requests. The flow uses this to find the approver.

# Stack

| Component | Role |
|---|---|
| Microsoft Forms | The request form employees fill in |
| Power Automate (cloud, Modern Designer) | Workflow and approval logic |
| Outlook / Microsoft Graph | Creates the calendar event |
| Shared mailbox + service account | Sends notifications and holds calendar access |

# Design decisions

**Exclusive end date (+1 day).** Outlook all-day events treat the end date as exclusive: it marks where the event stops and isn't shown. The flow adds one day to the requested End Date so the event covers exactly the requested range without adding a visible extra day.

**Empty End Date fallback.** For single-day requests, Forms may return no End Date. The flow uses `coalesce()` to fall back to the Start Date rather than failing.

```
addDays(
  coalesce(
    triggerOutputs()?['body/EndDate'],
    triggerOutputs()?['body/StartDate']
  ),
  1
)
```

**Identity from the signed-in account.** Employee name and email come from the work account used to submit the form, so they can't be mistyped or spoofed.

**No automatic retry.** Failed runs are never retried. Every known failure ends with the employee resubmitting, which avoids duplicate calendar events from blind re-runs.

**Dedicated service account.** Notifications and calendar writes run under a dedicated automation account with delegated mailbox access and Editor rights on the shared calendar, not under an individual's account.

# Limits by design

These are intentional scope decisions, not defects:

- Full-day PTO only (half-day and hourly are edited/handled manually by HR)
- No PTO balance checks
- No overlap detection between employees
- No past-dated PTO

# Repository structure

```
.
├── README.md
├── CHANGELOG.md
├── LICENSE.md
├── docs/
│   ├── runbook.md            # How it works, failures, safe changes
│   └── manager-guide.md      # End-user guide for approvers
├── forms/
│   └── form-spec.md          # Form questions and settings
├── outlook/
│   └── calendar-setup.md     # Shared mailbox, permissions, event format
└── power-automate/
    └── flow-steps.md         # Flow build, step by step
```

# Setting it up

Build the pieces in this order, since each one depends on the one before it:

1. **Shared mailbox and service account access.** See [outlook/calendar-setup.md](outlook/calendar-setup.md).
2. **The form**, created as the service account. See [forms/form-spec.md](forms/form-spec.md).
3. **The flow**, created as the service account. See [power-automate/flow-steps.md](power-automate/flow-steps.md).
4. **Test** with a test user account using the [required tests](docs/runbook.md#required-tests-after-any-change), then turn the flow on.
5. **Share the [manager guide](docs/manager-guide.md)** with approvers.

# Documentation

- [Runbook](docs/runbook.md) covers how the flow works, failure handling and safe changes.
- [Manager guide](docs/manager-guide.md) covers how managers approve, reject and review requests.
- [Form spec](forms/form-spec.md), [calendar setup](outlook/calendar-setup.md) and [flow steps](power-automate/flow-steps.md) cover building each component.
- [Changelog](CHANGELOG.md)

# Adapting this template

Replace these placeholders with your own values:

| Example | Meaning |
|---|---|
| `example.com` | Your organization's email domain |
| `pto-calendar@example.com` | Shared mailbox that owns the PTO calendar |
| `svc-automation@example.com` | Dedicated service account that runs notifications and calendar writes |
| Local Time Zone | Time zone set in **Create event (V4)** |

Before going live, run the required tests in the [runbook](docs/runbook.md#required-tests-after-any-change).

# License

[MIT](LICENSE.md)
