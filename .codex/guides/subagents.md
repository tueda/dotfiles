# Subagents

## Model Selection

Choose models based on the difficulty of the judgment and how readily the
result can be verified. Use a lower-cost model, such as Sol, when the procedure,
inputs, and acceptance criteria are clear. Use a stronger model, such as Astra,
for the parts that require difficult judgment about the problem formulation, a
theorem statement, a proof strategy, or why results disagree. These model names
are examples. Honor any model or reasoning level the user specifies.

- **Writing** — Use a lower-cost model to draft a section with an agreed
  outline. Use a stronger model to decide what the central claim should be.
- **Code** — Use a lower-cost model to implement a defined specification. Use
  a stronger model to make difficult design decisions.
- **Lean** — Use a stronger model to assess whether a theorem statement
  expresses the intended claim. Use a lower-cost model to implement the proof
  once the strategy and acceptance criteria are clear.
- **Mathematics** — Use a lower-cost model to check an individual calculation.
  Use a stronger model to judge whether an assumption is justified or a result
  is novel.

## Parallel Work

Specify the scope, inputs, and completion criteria for each assignment. Give
agents non-overlapping editing scopes. Assign the same work to multiple agents
only for independent verification. The parent checks the conclusions and
supporting evidence, limiting repeated work to what is needed for that check.

## Independent Review

Review important deliverables independently. Review each deliverable as a
whole, including when it spans multiple commits. In mathematics and Lean,
check that the claims, assumptions, and normalizations match the intended
result, and check that any code passes its checks. Escalate only unresolved
questions to a stronger model.
