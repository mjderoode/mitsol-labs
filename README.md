# mitsol-labs

A plugin marketplace for [Claude Code](https://code.claude.com): practical
tooling for web development.

## Plugins

| Plugin | What it does |
|---|---|
| [statamic-kit](https://github.com/mjderoode/statamic-kit) | Build and maintain Statamic sites: blueprints, forms, page templates, caching and PHP extensions that follow your site's conventions, with a template reviewer and automatic checks. |

## Install

Add the marketplace once, then install any plugin from it by name:

```text
/plugin marketplace add mjderoode/mitsol-labs
/plugin install <plugin>@mitsol-labs
```

Or from your terminal:

```bash
claude plugin marketplace add mjderoode/mitsol-labs
claude plugin install <plugin>@mitsol-labs
```

## Updates

Claude Code doesn't auto-update third-party marketplaces by default. Turn it
on in `/plugin` → **Marketplaces** → `mitsol-labs`, or update by hand:

```text
/plugin marketplace update mitsol-labs
```

Each plugin lives in its own repository; see its README and changelog for
details.

## License

MIT
