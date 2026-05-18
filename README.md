# amlmarketplaces/replicate

Claude Code marketplace federating all `@amlplugins/replicate-*` plugins.

## Install

Add to your project's `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "aml-replicate": {
      "source": { "source": "github", "repo": "amlmarketplaces/replicate" }
    }
  },
  "enabledPlugins": {
      "replicate-collections@aml-replicate": true,
      "replicate-deployments@aml-replicate": true,
      "replicate-files@aml-replicate": true,
      "replicate-hardware@aml-replicate": true,
      "replicate-models@aml-replicate": true
    }
}
```

Then launch Claude Code in the project. The marketplace is fetched from `amlmarketplaces/replicate`, cached under `~/.claude/plugins/cache/aml-replicate/`, and each enabled plugin is loaded from its `amlplugins` source repo.

## Plugins (7 total)

- `replicate-collections` — [@amlplugins/replicate-collections](https://github.com/amlplugins/replicate-collections)
- `replicate-deployments` — [@amlplugins/replicate-deployments](https://github.com/amlplugins/replicate-deployments)
- `replicate-files` — [@amlplugins/replicate-files](https://github.com/amlplugins/replicate-files)
- `replicate-hardware` — [@amlplugins/replicate-hardware](https://github.com/amlplugins/replicate-hardware)
- `replicate-models` — [@amlplugins/replicate-models](https://github.com/amlplugins/replicate-models)
- `replicate-predictions` — [@amlplugins/replicate-predictions](https://github.com/amlplugins/replicate-predictions)
- `replicate-trainings` — [@amlplugins/replicate-trainings](https://github.com/amlplugins/replicate-trainings)

## Related

- npm packages: `@amlplugins/replicate-*` published to GitHub Packages (`https://npm.pkg.github.com`).
- Aggregating parent: [`amlmarketplaces/aml`](https://github.com/amlmarketplaces/aml) — federates every `@amlplugins/*` plugin under a single marketplace.
- AML topology: see `.claude/rules/definitions/ageni.md` § "GitHub Topology" — this repository is a Tier-4 HUB-INSTANCE under the `amlmarketplaces/` Tier-3 HUB-ORGANIZATION.

> Built by `.claude/skills/aml/metateam/marketplace/test/cross-org-amlmarketplaces-batch.mjs`.
