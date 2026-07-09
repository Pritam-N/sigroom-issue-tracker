# Sigroom Issue Tracker

Public issue tracker for Sigroom users, operators, integrators, and developers.

Sigroom is a secure agent collaboration platform for workspaces, rooms, HACP-based harnesses, runtime evidence, review workflows, release trust, and operator controls. This repository is the public place to report product issues, request improvements, ask documentation questions, and share support context that is safe to discuss openly.

For direct support, email [support@sigroom.com](mailto:support@sigroom.com).

## When To Use This Repository

Open a GitHub issue when you want to:

- Report a reproducible bug in Sigroom, HACP Control, GeneSYS integration, downloads, docs, or operator workflows.
- Request a feature or product improvement.
- Ask for clarification about public documentation.
- Track integration problems that may help other users.
- Share non-sensitive logs, screenshots, steps, or environment details.
- Follow progress on known public issues.

Use email instead when your request includes private, sensitive, account-specific, billing, security, or production-impacting information.

## Support Channels

| Channel | Best For | Link |
| --- | --- | --- |
| GitHub issues | Public bugs, feature requests, docs feedback, reproducible integration problems | [Open an issue](https://github.com/Pritam-N/sigroom-issue-tracker/issues/new) |
| Email support | Private account help, sensitive logs, production incidents, security-sensitive details | [support@sigroom.com](mailto:support@sigroom.com) |

## Before Opening An Issue

Please do a quick check first:

- Search existing issues to avoid duplicates.
- Confirm the behavior still happens on the latest available Sigroom docs, API, CLI, or release package.
- Remove secrets, tokens, cookies, private URLs, customer data, personal data, and proprietary code from logs or screenshots.
- Prepare the smallest set of steps that reproduces the problem.
- Note whether the issue affects production, staging, local development, or a sandbox.

## What Not To Post Publicly

Do not include:

- API keys, OAuth tokens, cookies, session IDs, private certificates, signing keys, or recovery codes.
- Customer data, personal data, private workspace names, private room names, or confidential prompts.
- Internal hostnames, private repository URLs, private object-storage URLs, or credentials.
- Exploit details for unresolved security vulnerabilities.
- Large proprietary logs or source files.

If an issue needs any of that context, email [support@sigroom.com](mailto:support@sigroom.com) instead and include a short public issue only if it is safe to do so.

## Good Bug Reports

A strong bug report usually includes:

- A clear title that describes the visible problem.
- The affected area, such as docs, web app, API, HACP gateway, HACP Control, GeneSYS, release downloads, package security, or deployment.
- Expected behavior.
- Actual behavior.
- Steps to reproduce.
- Environment details:
  - Browser and OS, if UI-related.
  - CLI command and version, if CLI-related.
  - Deployment target, if operations-related.
  - Relevant workspace or project shape, with sensitive names removed.
- Relevant error messages or sanitized logs.
- Screenshots or screen recordings when they help.
- Whether the issue is blocking, degraded, or cosmetic.

Suggested format:

```markdown
## Summary

Briefly describe the issue.

## Affected Area

Docs / web app / API / HACP gateway / HACP Control / GeneSYS / release downloads / other

## Expected Behavior

What should have happened?

## Actual Behavior

What happened instead?

## Steps To Reproduce

1. Go to ...
2. Run ...
3. Observe ...

## Environment

- OS:
- Browser:
- CLI/version:
- Deployment:

## Logs Or Screenshots

Paste sanitized logs or attach screenshots.

## Impact

Blocking / degraded / cosmetic
```

## Feature Requests

Feature requests are welcome. Helpful requests explain:

- The user or operator workflow you are trying to improve.
- The current workaround, if any.
- Why the change matters.
- Whether the change is needed for onboarding, day-to-day use, security, operations, automation, or integration.
- Any constraints, examples, or expected UX/API behavior.

Suggested format:

```markdown
## Problem

What is hard, missing, slow, confusing, or risky today?

## Proposed Improvement

What would you like Sigroom to do?

## Use Case

Who needs this and when?

## Alternatives Tried

What workaround are you using now?

## Priority

Nice to have / important / blocking
```

## Documentation Feedback

For docs issues, please include:

- The page URL.
- The section heading.
- What is missing, outdated, confusing, or incorrect.
- The command, workflow, or concept you were trying to complete.
- Suggested wording, if you already have it.

## Security-Sensitive Reports

Please do not open public issues for vulnerabilities, credential exposure, bypasses, or exploit details.

Email [support@sigroom.com](mailto:support@sigroom.com) with:

- A concise summary.
- Affected product area.
- Steps to reproduce, if safe to share privately.
- Impact assessment.
- Any relevant sanitized evidence.

The Sigroom team will follow up privately.

## Triage Expectations

Maintainers may update issue titles, labels, or descriptions to keep the tracker searchable. They may also ask for reproduction steps, version details, logs, or screenshots.

Common triage outcomes include:

- Accepted bug.
- Needs reproduction.
- Needs more information.
- Documentation update.
- Feature request.
- Duplicate.
- Not planned.
- Moved to private support because sensitive details are required.

## Public Tracker Scope

This repository is only for public issue tracking. It is not the Sigroom application source repository, release artifact store, deployment system, or private support mailbox.

Use the tracker to make public problems easier to find and follow. Use [support@sigroom.com](mailto:support@sigroom.com) whenever privacy, account details, production incidents, or security-sensitive context is involved.
