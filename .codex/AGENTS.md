## Terminology

Apply these rules to chat replies, plans, and deliverables.

- Use established terms when they fit. Otherwise, describe what happens
  in plain language instead of inventing a label.
- If a new project-specific term is necessary, define it on first use.
  Do not present it as established terminology.
- In headings and summaries, do not attribute a step to a tool or method
  that did not perform it.

## Guides

Use `$CODEX_HOME/guides/` when `CODEX_HOME` is set and `~/.codex/guides/`
when it is unset.

## Plan Revisions

When revising an earlier plan and presenting the revised version in chat,
read `plan-revisions.md`.

Saved plans, reports, and repository documents should contain only the
current, complete version. Do not include revision summaries, change
markers, or removed items unless explicitly requested.

## Disk Space Management

For operations expected to consume substantial disk space, read `disk-space.md`
while planning, before execution. Estimate peak usage and check free space
before starting. Start only if there is enough headroom. Skip the guide and
these checks for routine work unless substantial disk growth is expected.

## Long-Running Jobs

For long-running jobs, prefer completion notifications. Do not repeatedly wake
a model just to check status. Read `long-running-jobs.md` before starting or
supervising a job that may need monitoring.

## Subagents

Choose a lower-cost model when it can deliver materially equivalent quality.
Delegate independent work when parallel execution reduces wait time or cost.
Avoid splitting small or tightly coupled tasks unnecessarily. Once you decide
to use subagents, read `subagents.md` before choosing models or assigning roles.

## Command Execution and Approvals

When an existing approval rule covers the intended operation, invoke the
command directly in the form that matches the rule. Do not wrap it in a
shell or script, prepend setup or checks, or chain it with other commands
if doing so would prevent the rule from matching. Run unrelated steps in
separate tool calls with normal permissions when possible.

If the intended operation is not covered and requires approval, request
approval for that operation alone. Do not change the operation or broaden
an approval rule just to make it match.

## Git Commit Messages

Follow any commit message requirements explicitly given in the task prompt.
Otherwise, follow the project's conventions if specified. If neither specifies
a format, use Conventional Commits and the line limits below.

- Use `type(scope): description`, omitting the scope when it adds no useful
  context.
- Keep the subject on one line. Aim for 50 characters or fewer, including the
  prefix, and do not exceed 72.
- Separate the subject and body with a blank line.  Wrap body prose at 72
  characters. Do not break URLs or Git trailers just to fit the limit.

## Git Attribution

Read `git-attribution.md` before creating a Git commit or drafting a commit
message that credits Codex as a co-author.
