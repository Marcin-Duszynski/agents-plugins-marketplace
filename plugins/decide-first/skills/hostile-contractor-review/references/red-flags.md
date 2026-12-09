# Common Traps in Specifications and Process Descriptions

Read this file only for longer documents or complex business processes.

## Time and deadlines

- "days" without stating business days vs. calendar days;
- "hours" without stating clock hours vs. working hours;
- words like "immediately", "quickly", "automatically", or "in real time" without a concrete time limit;
- no rule for weekends, public holidays, time zones, or missed deadlines.

## Thresholds and numbers

- amounts without net vs. gross or currency;
- boundaries without stating "inclusive" vs. "strictly below";
- limits without stating whether they apply per single event or as a total over a period (risk of splitting one request into smaller pieces).

## Roles and scope

- generic actor names without distinguishing user, client, or contract types;
- no named approver, backup during absence, or escalation path;
- no explicit "out of scope" section.

## Exceptions and tools

- no rules for duplicates, corrections, incomplete data, or rejected actions;
- no rollback rules after cancellation (for example, deleting a calendar entry or sending a correction);
- naming a tool category ("calendar", "chat", "spreadsheet", "system") without the exact place, channel, or recipient.
