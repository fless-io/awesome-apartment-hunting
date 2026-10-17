# Contributing to Awesome Apartment Hunting

Thanks for helping renters find better tools! Suggestions and corrections are
welcome.

## How to suggest a tool or resource

**Easiest:** open a [suggestion issue](https://github.com/fless-io/awesome-apartment-hunting/issues/new?template=suggest-tool.yml).
Include the name, URL, the category it fits, and a one-line description of
what it does and who it is for.

**Or:** open a pull request that edits `README.md` directly.

### Acceptance rules

- **US-relevant** and genuinely useful to apartment hunters (renters, not landlords).
- **Live link** - the URL must work and point at the product's real page
  (not an affiliate redirect or an App Store page when a web app exists).
- **One line, factual description** - state what it does and who it is for.
  No marketing superlatives, no "the best!!!".
- **Alphabetical order** within the category.
- **One entry per tool** - pick the single most fitting category unless the
  tool genuinely serves two (then link two different pages of it).
- **No pure affiliate/aggregator spam**, no link farms, no dead projects.
- **Self-promotion is allowed but must be disclosed** - say so in your PR or
  issue and keep the description neutral (this list does the same, see the
  Fless disclosure at the top of the README).

### Descriptions style

```
- [Name](https://example.com) - Does X for Y audience. Free/paid hint when known.
```

Ends with a period. Under ~120 characters when possible.

## Reporting a dead link

Open an issue with "dead link" and the entry name. Dead links are pruned on
sight after verification.

## Code of conduct

Be decent. Abuse, spam, and hostility get you blocked from the repo.

## For maintainers

`data/entries.json` is a machine-readable mirror of the README used by
maintenance tooling (link checks). After merging a content PR, regenerate it
or edit both. When re-verifying links, every entry should be confirmed live
at least quarterly.
