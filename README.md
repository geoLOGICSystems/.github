# .github

Organisation-wide defaults for Geologic repositories on GitHub. GitHub applies these files to every
repository in the organisation that does not have its own copy.

This repository is public, as GitHub requires for these defaults to apply. It holds nothing
sensitive: templates and contribution guidance only. Rules, tools and product code live in private
repositories.

| File | What it does |
|---|---|
| `pull_request_template.md` | The pull request description every repository starts with |
| `ISSUE_TEMPLATE/config.yml` | Turns off blank issues; work is tracked in Jira |
| `CONTRIBUTING.md` | How we contribute to any Geologic repository |
| `SECURITY.md` | How to report a security problem |

A repository overrides a default by adding its own file with the same name.
