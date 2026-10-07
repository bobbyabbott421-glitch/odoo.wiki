# Reference

## Purpose

This directory is the lookup shelf of the wiki. The pages here answer
"which knob do I turn", "where does this model live", and "what does the
codebase depend on" — without retelling how a subsystem works (that lives
in [systems](systems) and [features](features)).
Who maintains what lives in a separate root page, [Maintainers](maintainers).

## What is here

| Page | One-liner |
| --- | --- |
| [Configuration](reference--configuration) | Every knob: `odoo-bin` flags, the `odoo.conf` file, environment variables, the `scripts/dev/` overrides and `--https` mode, Odoo system parameters, and the browser-side session config. |
| [Data models](reference--data-models) | The data layer as a map: model definition attributes, field types, constraints, the core `ir.*` / `res.*` / `crm.*` / `mail.*` / `account.*` models, inheritance patterns, and where schema changes happen. |
| [Dependencies](reference--dependencies) | What the codebase needs to run: `requirements.txt` pins per Ubuntu/Debian release, vendored JS libraries, PostgreSQL minimum, PDF engines, asset compilation, and the external services CRM can call. |

## Where to look first

| Task | Go to |
| --- | --- |
| Add or change a server option | [Configuration](reference--configuration), then `odoo/tools/config.py` |
| Point the server at another database or port | [Configuration](reference--configuration) (process options), or `scripts/dev/_common.sh` for the dev environment |
| Find the model behind a table, field, or constraint | [Data models](reference--data-models) |
| Extend a model owned by another addon | [Data models](reference--data-models), and the conventions in `AGENTS.md` |
| Check whether a Python package or JS library is already available | [Dependencies](reference--dependencies) |
| Find who last touched a subsystem | [Maintainers](maintainers) |

## Neighboring reference material

The wiki keeps other lookup-style material outside this directory:

- [Glossary](overview--glossary) — short definitions of the terms used everywhere.
- [Primitives](primitives) — cross-cutting mechanisms (actions/views/menus, users/groups, companies, cron, translations).
- [Systems](systems) — how the server actually works: [ORM](systems--orm), [module system](systems--module-system), [HTTP server](systems--http-server), [assets](systems--assets), [test framework](systems--test-framework), [CLI and maintenance](systems--cli-and-maintenance).
- [Security](security) — how secrets and access control are handled; the configuration page defers to it for secret handling.
- [Deployment](deployment) and [By the numbers](by-the-numbers) — running the server elsewhere and repository-wide counts (including dependency counts).

## Key source files

| File | Purpose |
| --- | --- |
| `odoo/tools/config.py` | All process options: CLI flags, config file, environment mapping, defaults, precedence. |
| `odoo/addons/base/models/ir_config_parameter.py` | Per-database system parameters (`ir.config_parameter`). |
| `odoo/release.py` | Version constants: `MIN_PY_VERSION`, `MAX_PY_VERSION`, `MIN_PG_VERSION`. |
| `requirements.txt` | The pinned Python dependencies, per Ubuntu/Debian release. |
| `addons/web/__manifest__.py` | Web asset bundles and where vendored JS libraries ship. |
| `addons/crm/models/res_config_settings.py` | The CRM settings and the `crm.*` system parameters they write. |
| `scripts/dev/_common.sh` | The dev-environment variable defaults (`ODOO_DB`, ports, credentials). |

## Related pages

- [Configuration](reference--configuration)
- [Data models](reference--data-models)
- [Dependencies](reference--dependencies)
- [Maintainers](maintainers)
- [Getting started](overview--getting-started)
