# Contributing

- Skills live in `skills/<skill-name>/`. Keep `SKILL.md` short and put detail in `references/`.
- Use test keys (`sk_test_…`) in examples. Never commit a real key.
- Don't add scripts or other executable files. The whole repo is the plugin, and Claude's plugin directory restricts them.
- Validate before opening a pull request:

```
claude plugin validate --strict .
```
