# Code Watch Privacy Policy

Effective date: December 22, 2026

This policy explains what data Code Watch collects, why, where it is kept, and the choices you have.
Code Watch is provided by Fiat Pallet Inc. ("we", "us"), Austin, Texas, USA.
Contact: [parthagarwal@fiatpallet.com](mailto:parthagarwal@fiatpallet.com).

## What Code Watch is

Code Watch has three parts:

1. **The Jira app**, which runs on Atlassian's Forge platform and shows the Code Watch panel on Jira tickets.
2. **The Code Watch agent**, a container that you run on your own machine next to a code repository.
   It maps the code and tests, and connects your coding agent (for example Claude Code) to Code Watch.
3. **The Code Watch backend**, which we run on Amazon Web Services (AWS). It stores what the agent sends,
   builds each ticket's report and runs the AI review.

## Data that stays on your machine

The agent sees your repository **read-only**. The following stays on your machine and is not sent to us:

- Your repository's files. Whole files, unchanged code and git history are not sent.
- Code from files whose names look private (`.env`, `secret`, `credential`, or private-key files).
- What you type to your coding agent (your prompts) and the agent's replies.
- The agent's own map of your code and its work log, kept in a Docker volume on your machine.

## Data the agent sends to us

For each commit, the agent sends a **snapshot**:

- **Commit details**: the commit hash, the parent commit, the branch name, the time, the first line of the
  commit message, and the Jira ticket keys found in the message or the branch name. The commit author's
  name and email address are not sent.
- **The changed code**: the names and file paths of the functions that changed, and their changed lines,
  at most 80 lines per function. Values that look like secrets (for example `password=`, `api_key:` or
  `token=` followed by a value) are replaced by `***` before sending.
- **What the change reaches**: the names and file paths of the functions and modules that depend on the
  changed code, and the links between modules.
- **Tests**: the names of the tests that reach the changed code, and the results of the test runs your
  coding agent made: counts, the names of the tests that failed, and the test command, with secrets masked.
- **What your coding agent did, without the conversation**: the ticket it worked on, the files it read
  and edited, the commands it ran (with secrets masked), the tests that reach its change, and which
  coding agent it was. We do not receive your prompts or the agent's replies.
- **Identifiers**: the repository's identifier (the hash of its first commit) and a random identifier
  for the agent's data folder.

**Code on request.** While the AI review runs, it may ask the agent for the code of one function it needs
to read. The agent sends one function at a time, at most 150 lines, with secrets masked, and never from
the private files listed above. We record each request (which function, for which ticket), and a site
admin can ask us for that list. You can turn this off by
starting the agent with `CODEWATCH_SHARE_CODE=0`.

## Data the Jira app reads from Jira

When someone opens a ticket's Code Watch panel, the Jira app reads, **as that person** (so Jira's
permissions apply):

- the ticket's title and description, and
- the titles and descriptions of earlier tickets that the change may conflict with.

Before sending this text to our backend for the AI review, the Jira app replaces every @mention of a person
with "@someone", so people's names don't leave Jira. When someone ticks a suggested test, we store that the
test was chosen and when, but not who chose it. The Jira app needs only Jira's `read:jira-work` permission,
and it does not change anything in Jira.

## Personal data

Code Watch is built to work without personal data. It does not store Atlassian account IDs, names, email
addresses or avatars of Jira users, and it does not store the names or email addresses of commit authors.

Personal data can still reach us only if it appears in the content your team sends: for example a name in
a commit message, a branch name, a code change or a ticket's text. Your organization decides which
repositories and Jira sites use Code Watch, and so what content it sends. We process that content only to
provide Code Watch to your organization.

## How we use the data

We use the data only to provide Code Watch:

- to show, on each ticket, what the change reaches, which tests reach it and whether they passed;
- to run the AI review of the ticket's behaviours and missing tests;
- to warn when a change undoes or relies on earlier work;
- to give your coding agent the tests your team chose in Jira.

We do not sell the data, use it for advertising, or use it to train AI models.

## The AI review

The AI review runs on **Amazon Bedrock**, using the Qwen3 32B model that AWS hosts, called on demand in
AWS's us-east-2 (Ohio) region. It does not use cross-region inference.

- We have set Amazon Bedrock to **zero data retention** in that region, so Bedrock does not write what we
  send to the model, or what it answers, to storage
  ([Bedrock data retention](https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html)).
  AWS's service terms still allow automated checks for illegal content.
- AWS states that inputs to and outputs from Amazon Bedrock are not used to train Amazon or third-party
  models, and are not shared with model providers
  ([Amazon Bedrock FAQs](https://aws.amazon.com/bedrock/faqs/)).
- We have not turned on Bedrock's request logging, so we do not keep a separate copy of what is sent to
  the model or what it answers. What we keep is the finished report.

The AI review can be wrong. See the [Terms of Service](terms.md).

## Where the data is kept

- **Storage**: in our AWS account, in the us-east-2 (Ohio) region, in Amazon S3 (encrypted, with public
  access blocked) and Amazon DynamoDB.
- **Per site**: data is kept separately for each Jira site that installs Code Watch. The backend takes the
  site from a token that Atlassian signs on each request, so one site can't read another site's data.
- **Keys**: the keys that connect an agent to a Jira site are made by a Jira site admin, shown once, and
  stored only as a hash.
- **Logs**: the backend's logs are kept for 30 days. They may include ticket keys and short extracts of the
  AI review's progress.
- **Backups**: the DynamoDB index is backed up continuously, and backups are kept for up to 35 days.
  Backups made before December 22, 2026 may still hold commit author names and Atlassian account IDs from
  earlier versions of Code Watch; they expire by January 26, 2027.

## How long we keep data

We keep snapshots, work records and reports until you ask us to delete them. Uninstalling the Jira app
does not delete them automatically. To have them deleted, see [Your choices and rights](#your-choices-and-rights).
We also keep a count of the AI reviews each site starts each day, to apply the daily limits.

## Who else processes the data

| Provider | What for |
|---|---|
| Amazon Web Services | Hosting the backend, storage, and the AI review (Amazon Bedrock) |
| Atlassian | Running the Jira app on Forge. Atlassian's own terms and privacy policy apply to Jira |
| GitHub | Hosting the agent's container image. GitHub sees the network address that downloads it |

## Security

- All traffic to the backend uses HTTPS.
- Every request from the Jira app carries a token signed by Atlassian, and the backend checks it.
- Every request from the agent carries a key, which the backend checks against its stored hash.
- The agent sees your repository read-only and runs as a non-root user.
- Requests to the backend are rate-limited, and each Jira site has a daily limit on AI reviews.
- Masking catches common secret patterns, but not every possible secret. Don't keep secrets in code.

No system is completely secure. If we learn of a breach that affects your data, we will notify affected
organizations without undue delay, using the contact details they have given us.

## Your choices and rights

- **Stop sending**: stop or remove the agent at any time. Nothing more is sent.
- **Stop sharing code on request**: start the agent with `CODEWATCH_SHARE_CODE=0`.
- **Revoke a key**: email us and we will revoke it manually. A revoked key stops working at once.
- **Delete your site's data**: a Jira site admin can email us from their work address with the site's
  address (for example `yourcompany.atlassian.net`). Once we have verified the request, we delete that
  site's snapshots, work records, reports, chosen tests and keys within 30 days. Copies in backups and logs
  expire on their own within 35 days after that.
- **Individual requests**: depending on where you live, you may have rights to access, correct or delete
  personal data about you, or to object to how it is used. Email us. If your request concerns data your
  organization sent through Code Watch, we may refer you to your organization, and we will help it respond.

Contact for all of these: [parthagarwal@fiatpallet.com](mailto:parthagarwal@fiatpallet.com).

## Children

Code Watch is a tool for software teams. It is not meant for children under 16, and we don't knowingly
collect their data.

## Changes to this policy

We will post changes on this page and update the effective date. We will post significant changes at
least 14 days before they take effect.

## Contact

Fiat Pallet Inc., Austin, Texas, USA.
Email: [parthagarwal@fiatpallet.com](mailto:parthagarwal@fiatpallet.com).
