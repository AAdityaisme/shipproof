# ShipProof for Jira

ShipProof checks a Jira release for the evidence a change needs before it ships: linked pull requests, reviews, approvals by role, and evidence links. It runs fixed policy rules, not a language model, and returns a verdict (ready, not ready, or no verdict) with every gap listed.

Free Atlassian Forge app. Docs, support and policies for the Marketplace listing live in this repository.

## What you get

- **Project page:** in a Jira project, open **ShipProof**, pick a release and a policy, then press **Assess release**. You get the verdict, a gap table by severity, and the evidence for each change. You can publish the result as a comment on an issue you name.
- **Rovo agent:** ask the ShipProof agent to assess a release (read-only) or publish its record.
- **Rovo MCP tool (Preview):** the read-only assessment, for MCP clients a site admin connects.

## Policies

| Policy | Checks |
| --- | --- |
| AI model governance | test, validation and bias evidence, plus model-risk and compliance approvals at medium or high risk |
| IT change management | a test run, plus QA and change-owner approvals at every classified risk level |
| Baseline | code review, merged code, and no open work |

These are prototype presets. ShipProof does not certify compliance with any law or framework.

## How to record a change

| To record | Do this on the Jira issue |
| --- | --- |
| Risk | add the label `risk-low`, `risk-medium` or `risk-high` |
| A pull request | add a web link to its Bitbucket Cloud address, `https://bitbucket.org/<workspace>/<repo>/pull-requests/<id>` |
| An approval | comment `approve: model-risk` (or `compliance`, `qa`, `change-owner`) on its own line |
| Evidence | comment `evidence: validation-report https://... Optional title` (or `test-run`, `bias-test`, `impact-assessment`, `other`) |

## What counts and what doesn't

- An approval counts from when it was posted. Edited comments and quoted text don't count.
- Approvals from the issue's assignee or the pull request's author are excluded, and an author can't review their own pull request.
- A merge after the latest approval is flagged.
- If anything that could hide a gap can't be read (a pull request, a page of comments, a malformed record), ShipProof gives no verdict and lists what failed.
- Jira calls run as the person asking, so a verdict covers only the issues that person can see.
- ShipProof checks that an evidence link is present, not what the linked document says, and it doesn't verify role membership in your organization.

## Data

ShipProof reads Jira releases, issues, labels, links and comments in the caller's context, and Bitbucket Cloud pull request data from `api.bitbucket.org`. It sends data nowhere else and sells nothing. See [PRIVACY.md](PRIVACY.md).

## Support

[SUPPORT.md](SUPPORT.md) · [Issues](../../issues) · [Terms](TERMS.md)
