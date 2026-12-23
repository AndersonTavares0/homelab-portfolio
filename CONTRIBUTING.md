# Contributing to the portfolio

This repository publishes case studies about infrastructure engineering. Use a branch and open a pull request against the default branch. Prefer a short branch name such as `docs/update-observability-case` and a commit that describes the change.

## Writing a case study

Describe the problem, the engineering decision, the evidence and its limits. State whether an example is synthetic or a result is historical. Link related cases when they explain a different decision. Include the source for third-party material and follow the [documentation license](CONTENT-LICENSE.md).

## Reviewing before a public push

- Write public material from scratch. Use abstract diagrams and synthetic examples when a case needs an illustration.
- Review the complete staged diff, commit messages, filenames, links, attachments and proposed PR text. Keep credentials, private endpoints, identifiers, exact versions, access rules, real telemetry and location or schedule details out of public material. Check assets for embedded text, layers and metadata.
- Run `git diff --check`, follow local links and verify that changed diagrams render. Record the checks and evidence limits in the pull request.
- Send reports of sensitive material privately. Keep sensitive values, screenshots and links to private material out of public issues and PRs.
