---
name: synventis-gh-pr-review
description: Review open GitHub pull requests for Synventis, Celements, and ProgOnline against live GitHub and Jira evidence. Use for initial or follow-up PR reviews, connected PRs, PR review-thread reassessment after author feedback, and authorized PR review, thread, reviewer, or assignee actions. Use for pull requests in other repositories only when explicitly invoked.
---

# Synventis GitHub PR Review

Read [review policy](references/review-policy.md) and [GitHub workflow](references/github-workflow.md).
This workflow starts with a GitHub PR. Use a separate local code review for pre-PR work.
Use prior reports and handoffs as pointers and verify material claims live.

## 1. Identify the PR

Resolve the exact PR URL or `owner/repository#number`. Accept a bare number only when the current
repository identifies the remote unambiguously. Ask if the target is ambiguous. Apply the
[lifecycle and authorization gates](references/github-workflow.md#check-lifecycle-and-authorization).

## 2. Collect evidence

Run the [authenticated collector](references/github-workflow.md#retrieve-complete-context).
Read repo instructions, the PR and thread bodies, relevant documentation, code, tests, and established
local patterns. Use the [pinned local diff](references/github-workflow.md#inspect-the-pinned-change-locally)
and, for follow-ups, the [review baseline](references/github-workflow.md#select-a-follow-up-baseline).

Fetch [linked Jira contracts](references/review-policy.md#contract-authority) live. If required
GitHub or Jira evidence is incomplete, report provisional observations and withhold the verdict
and mutations. For connected PRs, apply the [cross-repo checks](references/review-policy.md#connected-changes).

## 3. Review against the contract

State the requirements, conflicts, maturity, and operating assumptions. Apply the
[finding criteria](references/review-policy.md#finding-evidence-and-classification) and run the
smallest safe checks that verify the changed behavior. Independently validate candidates from
humans, bots, scanners, and any authorized subagents. Put unverified concerns under Questions or
Validation limitations.

Classify established and new behavior under [Tests and CI](references/review-policy.md#tests-and-ci).
Apply the [reassessment procedure](references/review-policy.md#reassessment-output) after material
pushback or new context.

## 4. Decide and report

Refresh GitHub and Jira before reporting. Reassess a changed effective diff or material context.
If either keeps changing or completeness cannot be restored, report the last pinned snapshot as
provisional and withhold the verdict.

Lead with the PR, base and head SHAs, Jira contract or `none`, maturity, baseline or delta, and verdict.
Then report applicable Contract blockers, verified Findings, material Questions, and validation
performed or blocked. For connected changes include per-PR and overall completeness verdicts.
Say explicitly when no findings survive.

- `REQUEST_CHANGES` requires a verified current-PR blocker.
- `APPROVE` requires a satisfied contract with no blocker or material uncertainty.
- `COMMENT` covers provisional evidence, blocked contract verification, or material questions without a verified blocker.

Submit only the matching event when authorized. The
[human test-gap override](references/review-policy.md#human-test-gap-override) is the sole exception.
An approval may include non-blocking suggestions. Required pre-merge work precludes approval.

## 5. Apply authorized GitHub actions

Follow [mutation preparation](references/github-workflow.md#prepare-mutations) and
[execution and readback](references/github-workflow.md#apply-authorized-mutations).
