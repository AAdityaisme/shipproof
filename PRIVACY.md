# Privacy Policy — ShipProof for Jira

**Effective Date:** December 17, 2026  
**Provider:** Aaditya Sharma ("we" / "us")  
**App:** ShipProof for Jira (Atlassian Forge App ID: `ari:cloud:ecosystem::app/9da8c73a-609e-423c-89a7-dc18c4dbb047`)  
**Contact:** GitHub Issues (https://github.com/AAdityaisme/shipproof/issues); security reports privately via GitHub Security Advisories (https://github.com/AAdityaisme/shipproof/security/advisories/new)

This Privacy Policy explains how ShipProof for Jira ("the App") accesses, processes, and handles data when installed on your Atlassian Cloud site.

## 1. Architecture and Data Storage
ShipProof for Jira runs entirely on Atlassian's Forge serverless platform.
- **No external database or server:** We do not operate external servers or databases to store your data.
- **No Forge persistent storage:** The App does not request `storage:app` permissions and does not persist customer Jira or Bitbucket data in Forge storage.
- **Stateless processing:** Data is read in memory during an active request (when a user opens the Jira project page, invokes the Rovo agent, or calls the Rovo MCP tool) to compute the release readiness report and is discarded when the Forge function invocation finishes.
- **No application-level PII logging:** The App's source code does not log Jira issue content, comments, user names, or credentials to application logs.

## 2. Data Accessed by the App
### A. Jira Cloud Data (Caller's Context)
All Jira Cloud API calls run using Forge's `asUser()` mechanism, meaning the App only accesses Jira data that the invoking user is authorized to view or modify:
- **Read (`read:jira-work`):** Project release versions, issues assigned to the selected `fixVersion` (issue key, summary, issue type, status, assignee Atlassian account ID and display name, labels), issue comments (author Atlassian account ID, display name, creation/update timestamps, and comment body parsed for `approve:` and `evidence:` lines), and issue remote web links.
- **Write (`write:jira-work`):** Only when a user explicitly triggers the "Publish" action (from the Jira project page or by instructing the Rovo agent), the App posts a formatted Atlassian Document Format (ADF) evidence summary comment onto the specific Jira issue key named by that user. That comment is stored solely within your Jira Cloud instance under your Atlassian terms.

### B. Bitbucket Cloud Data (External Egress to `api.bitbucket.org`)
The App's manifest declares backend egress solely to `api.bitbucket.org` over HTTPS (TLS):
- When a Jira issue contains an explicit web link to a Bitbucket Cloud pull request (`https://bitbucket.org/<workspace>/<repo>/pull-requests/<id>`), and Bitbucket Cloud credentials (`BITBUCKET_EMAIL` and encrypted `BITBUCKET_API_TOKEN` with `read:pullrequest:bitbucket`) are configured for the deployment, the App requests pull request metadata (`state`, `title`, HTML URL, author and participant Atlassian account IDs and display names, review states and timestamps) and pull request activity timestamps (merge dates) from `api.bitbucket.org`.
- **No Jira content is transmitted to Bitbucket.** Only the Bitbucket workspace, repository, and pull request number parsed from the issue's Bitbucket web link (along with the configured authorization header) are sent to `api.bitbucket.org`.

## 3. How We Use Data
Data is processed solely to evaluate release readiness against the selected deterministic policy preset, display the verdict and gaps to the requesting user, and—only on explicit user request—post the resulting report as a comment on a named Jira issue.

## 4. Data Sharing and Sale
- **We do not sell, rent, or trade End-User Data.**
- We do not share End-User Data with advertisers, analytics providers, or third-party sub-processors.
- The App runs on Atlassian Forge infrastructure; all data remains within Atlassian's Forge runtime, your Jira Cloud instance, and (for pull request lookups) Atlassian's Bitbucket Cloud API (`api.bitbucket.org`).

## 5. Data Retention and Deletion
Because the App does not store End-User Data outside Jira:
- No customer data is retained by the App after a function invocation completes or after you uninstall the App.
- Any evidence record comments you chose to publish reside in your Jira Cloud instance and can be edited or deleted at any time using standard Jira controls.

## 6. Your Privacy Rights (GDPR / CCPA)
Depending on your jurisdiction, you may have rights to access, correct, delete, or restrict processing of personal data. Because the App stores no End-User Data outside your Atlassian Cloud instance, deletion or modification of Jira issues, comments, or Atlassian accounts within Jira Cloud immediately governs what the App can read. For any privacy inquiries or requests, contact us at GitHub Issues (https://github.com/AAdityaisme/shipproof/issues); security reports privately via GitHub Security Advisories (https://github.com/AAdityaisme/shipproof/security/advisories/new).

## 7. Security
The App relies on Atlassian Forge's managed serverless execution environment, enforces least-privilege Jira scopes (`read:jira-work`, `write:jira-work`), executes all Jira operations in the caller's user context (`asUser()`), and restricts outbound network access in `manifest.yml` exclusively to `api.bitbucket.org` over HTTPS.

## 8. Changes to This Policy
We may update this Privacy Policy to reflect changes in the App or legal requirements. Updates will be posted at this URL with a revised Effective Date.
