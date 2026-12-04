# Revenue Cloud Skills

Agent skills for working with Salesforce Revenue Cloud (RCA / RLM). Each skill is a
self-contained folder with a `SKILL.md` (frontmatter plus instructions) and optional
`references/` files that the skill loads on demand.

## Skills

| Skill | What it does |
|---|---|
| [revenue-cloud-quoting](skills/revenue-cloud-quoting/SKILL.md) | Create, edit, reprice, approve and convert quotes and orders through Headless 360 (Place Sales Transaction) and direct REST: ramped quotes, usage models and negotiation, quote-to-order, activation, assetization, approvals, asset amend/renew/cancel, catalog lookup. |

## Layout

```
skills/
  <skill-name>/
    SKILL.md          # name + description frontmatter, core rules, routing
    references/       # detail files the skill reads when needed
```

## Install

Copy or symlink a skill folder into your agent's skills directory.

For Claude Code:

```bash
# all skills, for every project
cp -R skills/* ~/.claude/skills/

# one skill, for one project
cp -R skills/revenue-cloud-quoting <project>/.claude/skills/
```

## Adding a skill

1. Create `skills/<kebab-case-name>/SKILL.md`. The folder name must match `name:` in the frontmatter.
2. Write a `description` that says what the skill does and when to use it. It decides whether the skill triggers.
3. Put long payloads and tables in `references/` and link them from `SKILL.md`.
4. Use placeholder IDs, never real org data, record IDs, tokens or customer names.
5. Add a row to the table above.

## License

Apache-2.0. See [LICENSE](LICENSE).
