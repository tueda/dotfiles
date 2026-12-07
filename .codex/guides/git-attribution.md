# Git Attribution

Use `Codex (<model> <reasoning level>) <noreply@openai.com>` as the Codex
identity. Both values are required. Verify the model name and reasoning level
used for the work being credited. Check the session record when available.
For example, `Codex (GPT-5.6-Sol xhigh) <noreply@openai.com>` illustrates the
format.

If either value is still unknown, tell the user which value is missing and
ask them to confirm it. Wait for that confirmation before creating the commit
or presenting a ready-to-use commit message with Codex attribution.

## Author and Committer

When Codex creates a new commit, use the Codex identity for both the author
and the committer. Honor any identity the user specifies. If the user asks
to credit Codex as a co-author, use the specified or configured identities
for the author and committer.

Set the author and committer for the individual commit. Keep persistent Git
configuration intact. If an already approved command form supports the required
identities, use it.

## Co-authorship

When the user asks to credit Codex as a co-author, put its identity in a
`Co-authored-by` trailer in the commit message. Separate the trailer block
from the preceding message text with a blank line.

```text
Co-authored-by: Codex (GPT-5.6-Sol xhigh) <noreply@openai.com>
```
