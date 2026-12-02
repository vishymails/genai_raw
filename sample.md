# Acme Robotics — Engineering Handbook (Excerpt)

## Code Review Standards

All pull requests must be reviewed by at least one senior engineer before merging. Reviews
should focus on correctness, security, and maintainability.

### Checklist

- [ ] Unit tests added or updated
- [ ] No hardcoded secrets or credentials
- [ ] Follows the team's naming conventions

## Deployment Process

Deployments happen automatically via CI/CD when a pull request is merged to `main`. A rollback
can be triggered manually from the deployment dashboard within 5 minutes of any release.

> Note: Production deployments outside business hours require sign-off from the on-call lead.
