# Guidance for AI assistants working on FQS

FQS is a uniform search server over corpus engines (pando, CWB, and Manatee through KonText): one HTTP API, a
corpus catalogue, roles and limits with a query queue, access by group, a CLARIN-FCS 2.0 endpoint and an admin
UI. This file is for changes made in a copy, a fork or an installation of FQS for local needs. The maintainers'
own development follows the project's conventions instead.

## The one rule

Do not change FQS's own files for a local need. They are replaced on every update, and your change is lost or
conflicts. Almost everything a site needs is configuration or catalogue data (below); it keeps working across
updates.

## Where your change goes

| You want to… | Do this | Lives in | Start from |
|---|---|---|---|
| Add, change or retire corpora | Catalogue entries: `fqs corpora add`, `fqs corpora upsert-json --json-file FILE`, `fqs corpora supersede` | The catalogue (SQLite, `db_path`) | `fqs corpora --help`; README "Database" |
| Settings of one corpus (index folder, engine, engine options) | The entry's `settings` JSON (`settings.index_dir`, `settings.query_backend`, `settings.limits`, …) | The catalogue | README "Database" |
| Publish a corpus over CLARIN-FCS | `settings.fcs` in the corpus's entry (`enabled`, `pid`, `title`, `layers`, `dataviews`, …); `fqs serve --fcs-base-url URL` | The catalogue, your service unit | README "FCS endpoint", "FCS metadata (`settings.fcs`)" |
| Limit what visitors, users and admins may run (slots, queue, timeouts, hit caps, denied features) | A limits file: `--limits FILE` / `FQS_LIMITS`; per corpus `settings.limits` | Your limits JSON | README "Roles, tiers and limits" |
| Restrict a corpus to groups | `settings.access` (`["authenticated"]`, named groups); the front-end signs `groups` in its token | The catalogue | README "Access by group" |
| Trust roles from your front-end | A shared secret: `--jwt-secret` / `FQS_SECRET`, tokens with `role`, `user`, `groups` claims | `/etc/fqs/fqs.env` | README "Roles, tiers and limits" |
| Paths, scan roots, front-ends (KonText) of this server | The system config file | `/etc/fqs/fqs.json` (or `FQS_CONFIG`) | `deploy/fqs.example.json`; README "Installation" |
| Use FQS from your own interface or script | The HTTP API (`/corpora`, `/query`, `/run`, `/info`, `/context`, `/session`, …) | Your own client | README; pando's wiki *Result-Format* for the answers |
| Bring a Manatee corpus to pando | `fqs manatee-export`, then `pando-index --format jsonl` | Your build commands | README "Manatee corpus → pando corpus" |

## Belongs in another repository

| You want to… | Repository |
|---|---|
| A new query operator, other counts or matching | pando (FQS passes queries to the engine unchanged) |
| Indexing TEITOK XML | flexencoder |
| The search page in TEITOK and its result views | flexicorp |
| KonText's own pages | KonText |

## Use these, do not re-implement them

- `fqs corpora upsert-json` / `export-json`: catalogue rows in and out; do not write to the SQLite file
  yourself.
- `fqs corpora validate`, `fqs corpora enrich`: checks and detected features of a corpus.
- `fqs status`: which catalogue and config are in use, and whether the server answers.
- `fqs admin-token`: a short-lived admin token for `/admin/api/*`.
- `fqs report`: the usage report from the activity log.

## Do not edit

- `src/main.rs`, `src/services.rs`, `src/limits.rs`, `src/access.rs`: the server, its routes, admission and
  access rules. A local change here silently changes who may run what.
- `src/fcs/`: the FCS endpoint, which the CLARIN aggregators depend on.
- `src/frontends/`: the front-end modules. A module for another front-end (Korp, CQPweb, …) implements the
  `FrontendModule` trait in `src/frontends/mod.rs` next to `kontext.rs`; offer it back as a pull request rather
  than keeping it in a fork.
- `admin/`: the admin UI, replaced on every install.

## House rules

- **Queries go to the engine as the user typed them.** FQS only adds the tier and limits; never rewrite,
  expand or "fix" a query.
- **An engine's error keeps its status and body.** Do not turn an error into an empty result.
- **Secrets stay in `fqs.env`**, never in the catalogue, in `fqs.json` or in a repository.
- **One catalogue per server**: the service, an admin shell and TEITOK's PHP must use the same `db_path`.

## Checking your change

- `fqs status`: the catalogue in use and why (`db_source`), and the server's health.
- `fqs corpora show --id ID`, `fqs corpora validate`: the entry is what you meant and answers probes.
- `fqs query --corpus ID --q '[word="the"]'`: the corpus answers through FQS.
- `GET /health` on the running server: limits, role trust mode, engines.

## If nothing fits

Keep your change outside FQS anyway (a client, a proxy, a separate service), as small as possible, and do not
patch FQS's files to make it fit. Then open an issue at https://github.com/ufal/fqs/issues that names the hook
you were missing ("I needed X to be able to Y"). We add hooks for what people actually need.
