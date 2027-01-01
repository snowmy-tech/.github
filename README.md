# 🧰 snowmy-tech organization-wide configuration

This is the special `.github` repository for the **snowmy-tech** organization.

GitHub uses it to provide organization-wide defaults to every repository
in the org that does not define its own copies:

| Path | Purpose |
|---|---|
| `ISSUE_TEMPLATE/` | Issue Forms: Bug Report / Feature Request (official GitHub docs templates), Intake |
| `dispatch/` | Agent dispatch config: `roster.yml`, compare template |
| `docs/agent-dispatch.md` | Agent dispatch pipeline spec |
| `pull_request_template.md` | Default pull request description template |
| `profile/README.md` | Organization public profile |
| `workflow-templates/` | Official Actions offered when creating a new repo in this org |

## Rules

- Only **official templates** are used here — nothing custom beyond configuration.
- To override a template in a specific repository, create your own copy
  under that repository's `.github/` directory (repository-level files
  always take precedence over this one).
