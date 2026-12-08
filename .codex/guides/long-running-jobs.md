# Long-Running Jobs

## Completion Notifications

Have the runner record the job's status and write detailed logs.
If the agent supervising the job can reliably receive a notification on
both success and failure, wait for it without polling. Give interim
updates only when a failure or stall requires action, a decision is pending, a
result lets other work proceed, or the user asks for an update.

## Status Checks

If completion notifications are unavailable, check only the job's status around
its expected finish time.
For jobs left running unattended with no reliable finish estimate, check
status at most once an hour by default. If the job is proceeding normally, skip
rereading detailed logs and asking for progress again. Let the job continue
when only the wait for a status update times out. Treat the job's own execution
time limit separately.

## Handoff

Distinguish execution results from verification results. Briefly report where
to find the evidence files, the commands to reproduce the results, and any
discrepancies. Include counts or hashes when useful. Preserve the full scope of
verification and give independent reviewers access to the original evidence.
