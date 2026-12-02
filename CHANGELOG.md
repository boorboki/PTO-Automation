# Changelog

All notable changes to this workflow are recorded here. Make one change at a time and re-run the required tests after each one (see the [runbook](docs/runbook.md#5-making-changes)).

# [1.1]

# Added

- Confirmation email to the employee on submission, including request details and their manager.
- Automatic failure notices to IT, HR, the employee and their manager.

# Changed

- Calendar event titles now include the PTO reason.
- Approval and rejection emails now include request and manager details.
- Improved error logging and the IT/HR error email.

# [1.0]

# Added

- Request For Time Off Form in Microsoft Forms.
- Manager approval through Power Automate Approvals, using the manager assigned in Microsoft 365.
- Approval and rejection emails to the employee from the shared mailbox.
- All-day events on the shared PTO calendar for approved requests, with the +1 day exclusive end date.
