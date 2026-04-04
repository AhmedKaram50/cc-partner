# Project Configuration

**Do NOT commit CONFIG.md** — it may contain sensitive information.

---

## Jira

| Setting | Value | Notes |
|---------|-------|-------|
| Project key | `RSS` | Rastova SMS Shopify |
| Cloud ID | `rastova.atlassian.net` | Used for all Atlassian MCP calls |
| Acceptance criteria field | `customfield_10014` | Custom field ID for acceptance criteria (check your Jira admin) |

## Team

### QA Assignees

| Name | Account ID | Alias |
|------|-----------|-------|
| Ahmed | `712020:b25e8576-dd4f-4e0b-ac1b-fbe905859b46` | `ahmed` |

> No dedicated QA team — Ahmed is the sole assignee.

### Jira Transitions

| Column | Transition ID | Used When |
|--------|--------------|-----------|
| In Progress | `31` | When work begins |
| In Review | `51` | When fix needs code review |
| Done | `41` | Default: fix complete and verified |

> Note: This project has no QA column. Use `Done` (41) as the default post-fix transition, or `In Review` (51) if review findings are unresolved.

## Deployment

| Setting | Value | Notes |
|---------|-------|-------|
| Platform | `none` | Shopify app — no Vercel deploy monitoring |
| Production URL | `https://admin.shopify.com/store/rasti-sms/apps/rastova-sms/app` | Shopify admin app URL |

## QA Testing

| Setting | Value | Notes |
|---------|-------|-------|
| QA tool | `none` | QA headless browser testing not available — always use `skip-verify=true` and `skip-qa-check=true` |

## Complex Fix Delegation (Optional)

| Setting | Value | Notes |
|---------|-------|-------|
| Delegation skill | `none` | Handle all fixes inline |
