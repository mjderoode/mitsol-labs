# mitsol-labs

Mitsol's plugin marketplace for [Claude Code](https://code.claude.com).

## Plugins

| Plugin | What it does |
|---|---|
| [statamic-kit](https://github.com/mjderoode/statamic-kit) | All-in-one Statamic toolkit: blueprints, fieldsets, collections, page-builder blocks, forms and user roles that follow your project's own patterns, plus a review of Antlers and Blade templates. |

## Install

In a Claude Code session, add the marketplace and install a plugin:

```
/plugin marketplace add mjderoode/mitsol-labs
/plugin install statamic-kit@mitsol-labs
```

Or from your shell:

```sh
claude plugin marketplace add mjderoode/mitsol-labs
claude plugin install statamic-kit@mitsol-labs
```

The marketplace and its plugins are public, so no GitHub account or SSH key is
needed.

## Updates

Auto-update is off by default for third-party marketplaces. Turn it on under
**Marketplaces** in `/plugin`, or update by hand:

```
/plugin marketplace update mitsol-labs
```

## Layout

Each plugin lives in its own repository; this repo only holds the catalog in
`.claude-plugin/marketplace.json`. Plugin versions are set in each plugin's own
`plugin.json`, not in the catalog.

## Development

```sh
claude plugin validate .
claude plugin marketplace add ./      # try it locally before pushing
```

## License

MIT
