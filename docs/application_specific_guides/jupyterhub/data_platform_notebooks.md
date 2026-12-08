# Data Platform Notebooks

Browser-based Python notebooks with authenticated access to the OL data
warehouse. Users sign in with MIT OL SSO, get a private environment, and query
the warehouse as themselves.

- **Production** — <https://nb.data.ol.mit.edu>
- **QA** — <https://nb-qa.data.ol.mit.edu>

/// admonition | Not the course-notebook JupyterHub
    type: warning

There are two unrelated JupyterHub deployments. This page covers the **data
platform** one: `nb.data.ol.mit.edu`, the `ol-data-platform` Keycloak realm,
`GenericOAuthenticator`, and marimo notebooks against the warehouse.

The [JupyterHub Admin Guide](jupyterhub_admin_guide.md) covers the **course**
notebooks: `nb.learn.mit.edu`, the `olapps` realm, `TmpAuthenticator`, and
per-course images built from the `ol-notebooks` GitHub Enterprise org. Different
Pulumi stack, different image, different audience.
///

/// admonition | Moving from Starburst Galaxy to StarRocks
    type: warning

The warehouse behind these notebooks is moving from Starburst Galaxy (Trino) to
StarRocks, and this page describes StarRocks. The change is
[ol-data-platform#3542](https://github.com/mitodl/ol-data-platform/pull/3542)
(the `ol-notebook` login and the StarRocks templates) and
[ol-infrastructure#7268](https://github.com/mitodl/ol-infrastructure/pull/7268)
(hub token access, the StarRocks endpoint per environment, and the new image).

Production keeps the old `TRINO_*` variables until Galaxy is shut down (the
Starburst contract ends 2027-01-30), so a notebook written against Galaxy keeps
working there until then. QA and CI no longer set them. A user who already has
the seeded files keeps their Galaxy copies, because the seeding hook uses
`cp -n`; see Troubleshooting for the reseed.
///

## Audience

Anyone who needs to answer a question from warehouse data that a dashboard
cannot express: analysts, researchers, graduate students, and engineers
prototyping against the dimensional model. No local Python setup, no credential
request, no VPN.

## Getting started

1. Open the environment and sign in through MIT OL SSO.
2. Choose a resource profile. **Standard** (2 CPU / 8 GB) suits almost
   everything; **Large** (4 CPU / 32 GB) is for genuinely heavy local
   computation, not for making queries faster — query work happens on the
   warehouse cluster, not in the pod.
3. Open `getting_started.py` from `~/notebooks/` and run the cells top to
   bottom. There is no second login: the notebook queries the warehouse with
   the token from the SSO sign-in in step 1.

Three files are seeded into every user's `~/notebooks/`:

| File | Purpose |
|---|---|
| `getting_started.py` | Minimal template. Connects to the warehouse as you, registers the `engine`, loads the usual libraries. Copy it to start something new. |
| `demo.py` | Full tour — finding tables, both query styles, star-schema joins, reactive inputs, charts, and the traps. |
| `README.md` | In-notebook quick reference; this page is the fuller version. |

## marimo, not classic Jupyter

The environment runs JupyterLab, so `.ipynb` notebooks still work, but the
templates are [marimo](https://docs.marimo.io) notebooks.

A marimo notebook is a **Python file**, not JSON. It diffs and code-reviews like
source, and `marimo edit --sandbox demo.py` runs it outside JupyterLab. (Plain
`python demo.py` does not: it ignores the PEP 723 header described below, and
the image carries none of the notebook packages, so the connection cell fails on
import. Sandbox mode builds the environment from that header and adds marimo
itself.) It also has no hidden
state: marimo tracks which cells read which variables and re-runs the affected
cells when a value changes, so out-of-order execution — the most common source
of results that cannot be reproduced — is not possible. In exchange, two cells
cannot both define the same name.

The practical upside is `mo.ui`: a dropdown or slider is a value other cells
read, so a parameterised analysis needs no re-run button and no callback
plumbing.

## Sandbox mode: one environment per notebook

Each notebook gets its own isolated Python environment, built from a
[PEP 723](https://peps.python.org/pep-0723/) header at the top of the file:

```python
# /// script
# requires-python = ">=3.12"
# dependencies = [
#   "ol-notebook",
#   "polars>=1.0",
# ]
# ///
```

**`pip install` does not persist.** Packages go in that list, then restart the
kernel. This is deliberate: the header is a complete, versioned record of what
the notebook needs, so it runs the same way for the next person.

`ol-notebook` is the platform's own package, built into the image; uv finds it
there rather than on PyPI. The templates also ship with polars, pandas, numpy,
pyarrow, and altair. Heavier libraries (scikit-learn, statsmodels, scipy) are
intentionally not pre-declared — adding them per notebook keeps notebooks that
do not need them starting quickly.

## How warehouse authentication works

There is one sign-in. JupyterHub authenticates the user against the
`ol-data-platform` Keycloak realm via `GenericOAuthenticator` and keeps the
tokens Keycloak issues for that login. The warehouse is StarRocks, whose
`keycloak_jwt` security integration accepts those same Keycloak tokens and logs
the user in as the name in the token's `starrocks_username` claim.

The `ol-notebook` package in the image does the warehouse side:

```python
import os

from ol_notebook import warehouse

engine = warehouse.engine()  # for SQL cells; fills the data sources panel
catalog = os.environ["STARROCKS_CATALOG"]
```

On every new connection, `ol-notebook` asks the hub API for the user's current
ID token and logs in to StarRocks with it. The hub refreshes the token from the
user's refresh token when it is close to expiry, so a restarted kernel needs no
new login and a long session keeps working for as long as the hub login lasts.
Nothing in the pod holds a token longer than one login handshake. Each
single-user server can read its own user's tokens from the hub and nobody
else's.

Queries run as the individual user, so access is exactly what that user's
StarRocks roles grant, and queries are attributable to them.

Configured for users:

| Variable | Meaning |
|---|---|
| `STARROCKS_HOST` | StarRocks frontend for this environment. `ol-notebook` connects to it over TLS on port 9030. |
| `STARROCKS_CATALOG` | The data lake catalog that checks each query against your own roles, e.g. `ol_governed_lake_production` (`ol_governed_lake_qa` in QA). The templates use it to qualify table names. |

A StarRocks connection starts in `default_catalog`, not the lake, so every
table name is `catalog.schema.table`. The templates build `dimensional` (e.g.
`ol_governed_lake_production.ol_warehouse_production_dimensional`) from
`STARROCKS_CATALOG`, so the same notebook runs in QA and production.

The CI hub's StarRocks has no Keycloak login, so notebooks on `nb-ci` cannot
query it.

/// admonition | Why this did not work on Galaxy
    type: info

Starburst Galaxy does not accept externally issued JWTs (customer-JWKS JWT
authentication is a Starburst Enterprise feature), so Galaxy notebooks needed a
second, Galaxy-owned OAuth2 login with a link printed in the cell. StarRocks
accepts the Keycloak token directly, which is what removes that step. See
[issue #2624](https://github.com/mitodl/ol-data-platform/issues/2624).
///

## Finding data

The **Explore variables and data sources** panel lists the `engine`. Expand it,
then the catalog named in `STARROCKS_CATALOG`, to see schemas and tables.
Schemas load when you expand them, so an unexpanded tree is not an empty one.

The warehouse is built by dbt in layers, and the schema suffix names the layer:

| Schema suffix | Contents | Query it? |
|---|---|---|
| `_raw` | Untransformed source loads, ~1,400 tables | No — no cleaning, no keys |
| `_staging` | One model per source table, lightly cleaned | Rarely — no conformed keys |
| `_intermediate` | Reusable joins and reshapes | No — implementation detail |
| `_dimensional` | The star schema | **Start here** |
| `_mart` | Purpose-built wide tables per business area | Yes, if one fits |
| `_reporting` | Shaped for specific dashboards | Only to reproduce a dashboard figure |
| `_external` | Extracts shaped for outside consumers | Only if you are that consumer |
| `_integrations` | Payloads for other MIT applications | No |

Within `_dimensional`: `dim_*` is something to group or filter by, `tfact_*` is
a transaction fact (one row per event), `afact_*` is a pre-summarised aggregate
fact, and `bridge_*` is a many-to-many link.

**Most of what you see in the panel is not on that list.** There are also dozens
of `ol_warehouse_production_<username>_*` schemas — developer sandboxes from
`ol-dbt local`, not authoritative and not maintained. If a schema name has a
person in it, it is not for you.

/// admonition | The SCD2 trap
    type: warning

Several dimensions are slowly-changing (type 2): editing a course run writes a
new row and keeps the old one, marked by `effective_date`, `end_date` and
`is_current`. The surrogate key is **stable across versions** — the same
`courserun_pk` appears on the current row and on every historical row.

So a join on the key alone matches every version, and counts multiply by the
number of times that row has been edited. **Every join to an SCD2 dimension
needs a version filter.** Which filter depends on the question: for
current-state analysis it is `AND <dim>.is_current`, and for a point-in-time or
as-of join it is the row's `effective_date`/`end_date` interval matched against
the fact's own date — `is_current` there would assign today's attributes to a
past fact.

This produces plausible wrong numbers rather than an error, which is why
`demo.py` §4 is built around it.
///

## Two ways to query

**SQL cells**: `mo.sql(f"SELECT ... FROM {dimensional}.dim_course",
engine=engine)`. The editor treats it as SQL with column completion, the result
is a dataframe, and the cell joins the reactive graph so downstream cells update
by themselves. One statement, one result, whole result in memory, no parameter
binding.

**The DB-API cursor**: `warehouse.connect()`. Ordinary Python: loop it, build
the SQL from a list, stream with `fetchmany`. It also holds connection-scoped
state such as `SET CATALOG`, which a SQL cell cannot, because the engine opens a
fresh connection per statement. Returns tuples, no SQL editing support, and
marimo cannot see the dependency. Open the connection in the cell that uses it
and close it there (`contextlib.closing`), so each cell logs in with the
current token.

Reach for a SQL cell. It is not restricted to `SELECT`: `SHOW` and `EXPLAIN`
run there too, and `EXPLAIN` is how to find out why a query is slow. Drop to the
cursor for a loop, a stream, or session state.

## Working with personal data

`dim_user` holds names and email addresses. Joining to it is sometimes right,
but neither template does, on purpose — a getting-started file should not
normalise `SELECT *` on a table full of identifiers.

- Aggregate where possible. The fact tables carry `user_fk`, so
  `count(DISTINCT user_fk)` answers most questions about people without
  returning a person.
- Select named columns, never `*`.
- Put a floor on group sizes. A pass rate over four learners identifies them to
  anyone who knows the cohort.
- Home directories are persistent volumes. A CSV of learner rows written there
  outlives the question it was written to answer.
- Queries **through StarRocks** run as the individual user. That does not
  extend to direct S3/Glue reads, which run under the shared pod role (see
  Known gaps).

## Using Claude

Claude runs on AWS Bedrock, with no key to manage: the notebook environment's
AWS role is allowed to invoke Bedrock models, and `AWS_REGION` and
`AWS_DEFAULT_REGION` are set.

**Writing notebooks.** marimo's AI assistant (the chat panel and AI edits to
cells) defaults to Claude. Pick a different model under **Settings > AI** and
your choice is kept across restarts. Model names are
`bedrock/<inference profile>`, e.g. `bedrock/us.anthropic.claude-sonnet-5`.

**In a cell.** Add `boto3` to the `/// script` header, then:

```python
import boto3

bedrock = boto3.client("bedrock-runtime")
response = bedrock.converse(
    modelId="us.anthropic.claude-sonnet-5",
    messages=[{"role": "user", "content": [{"text": "Summarise this table..."}]}],
)
response["output"]["message"]["content"][0]["text"]
```

Use the `us.`-prefixed inference profile ID. Newer models reject the bare
model ID. Models already enabled for the AWS account work straight away. A
third-party model nobody here has used yet may answer for a few minutes, then
returns `AccessDeniedException` until the platform team enables it (see
Operating this environment).

The guidance in [Working with personal data](#working-with-personal-data)
applies to what you put in a prompt too.

## Resource limits

|                | Standard | Large |
|----------------|----------|-------|
| CPU            | 2        | 4     |
| Memory         | 8 GB     | 32 GB |
| Home directory | 5 GB persistent (EFS) | 5 GB persistent (EFS) |

After **4 hours idle** the culler stops your whole single-user server — the pod
and JupyterLab with it, not just the kernels — and there is no absolute session
limit. Home directories survive; anything held only in memory does not.

## Sharing work

- `marimo run --sandbox <file>.py` serves the notebook as an app with the code
  hidden — `mo.ui` inputs become the controls. `--sandbox` is what builds the
  environment from the `/// script` header; without it marimo uses the base
  environment, which has none of the notebook packages.
- Export to self-contained HTML, or to `.ipynb` for a Jupyter collaborator.
- The notebook is a `.py` file, so commit it. It reviews like code.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `KeyError: 'TRINO_HOST'` in QA, or a Starburst Galaxy login link | You are on a template from before the StarRocks change (in production it still works until Galaxy is shut down). The seeding hook uses `cp -n`, so it never overwrites a file you already have. Rename `getting_started.py`, `demo.py` and `README.md` in `~/notebooks/`, then restart your server from `/hub/home` so the hook reseeds them, and copy your own cells across. |
| `WarehouseAccessError: Your JupyterHub login has expired` | The hub could not renew your token because your hub login ended. Reload the JupyterHub page, sign in again, and re-run the cell. |
| `WarehouseAccessError: JupyterHub returned no Keycloak token for this server` | Your server started before JupyterHub could hand tokens to it. Stop it from `/hub/home`, start it again, and re-run the cell. |
| `WarehouseAccessError: The access token has no starrocks_username claim` | Your Keycloak account has no `saml_uid` attribute, which the claim is mapped from. Ask the platform team to fix the account. |
| `No database selected` or `Unknown database` | A table name without its catalog. Use `{dimensional}.table`, or the full `catalog.schema.table`. |
| `StarRocks planner use long time ... in logical phase` | StarRocks stopped planning at its time limit, which fetching a lake table's metadata can run past. Re-run the cell, or put `/*+ SET_VAR(new_planner_optimize_timeout = 10000) */` right after `SELECT`. |
| Counts look too high | A join to an SCD2 dimension missing its version filter, so the key matched every historical version. Add `AND <dim>.is_current` for a current-state question, or match the fact's date against the row's `effective_date`/`end_date` interval for an as-of one. |
| Data sources panel looks empty | Expand `engine`, then the lake catalog; schemas load lazily. An entry reading *no databases available* is a raw DB-API connection and can never show a tree. |
| Query never returns | Missing `LIMIT` on a fact table. Interrupt the kernel, add one, and `EXPLAIN` the query to see what it scans. |
| `ModuleNotFoundError` right after `pip install` | Sandbox mode. Add the package to the `/// script` header and restart the kernel. |
| Pod will not start | Check the chosen profile; **Large** needs a node with room. Retry with **Standard**. |
| `AccessDeniedException` calling a Bedrock model, possibly after it worked for a few minutes | The model isn't enabled for the AWS account. Ask the platform team to enable it, or use one that is (the assistant's default is). |
| The AI assistant says `pydantic-ai-slim` is required | Your server is on an image from before Bedrock support. Stop and restart your server from the hub control panel. |

## Operating this environment

| Piece | Location |
|---|---|
| Image and notebook templates | [`ol-data-platform/images/marimo-jupyterlab/`](https://github.com/mitodl/ol-data-platform/tree/main/images/marimo-jupyterlab) |
| Warehouse login (`ol-notebook`) | [`ol-data-platform/packages/ol-notebook/`](https://github.com/mitodl/ol-data-platform/tree/main/packages/ol-notebook) |
| JupyterHub deployment | [`ol-infrastructure/src/ol_infrastructure/applications/jupyterhub_data/`](https://github.com/mitodl/ol-infrastructure/tree/main/src/ol_infrastructure/applications/jupyterhub_data) |
| Published notebook apps | [`ol-infrastructure/src/ol_infrastructure/applications/marimo_data/`](https://github.com/mitodl/ol-infrastructure/tree/main/src/ol_infrastructure/applications/marimo_data) |
| Keycloak clients (`ol-marimo-client`, `ol-marimo-app-client`) | [`substructure/keycloak/ol_data_platform.py`](https://github.com/mitodl/ol-infrastructure/blob/main/src/ol_infrastructure/substructure/keycloak/ol_data_platform.py) |
| Warehouse models | [`ol-data-platform/src/ol_dbt/models/`](https://github.com/mitodl/ol-data-platform/tree/main/src/ol_dbt/models) |

The image builds and publishes to `ghcr.io/mitodl/marimo-jupyterlab` on every
push to `main` that touches `images/marimo-jupyterlab/`,
`packages/ol-notebook/` or the build workflow. The deployment pins its tag as
`MARIMO_JUPYTERLAB_VERSION` in ol-infrastructure's `src/bridge/lib/versions.py`,
so a new image reaches users only after that pin is bumped and the stack is
applied. Templates are baked into the image at
`/usr/local/share/marimo/templates/` and copied into `~/notebooks/` by a
`singleuser.lifecycleHooks.postStart` hook using `cp -n`, so a user's edited
copy on the persistent volume is never overwritten.

### Changing the templates

Edit them in `ol-data-platform`, merge to `main`, wait for the image build, then
restart notebook servers so users pull the new image. Because `cp -n` will not
overwrite, **users who already have a copy keep their old one** — that is the
right trade-off for not destroying someone's work, but it means template fixes
do not reach existing users automatically. Tell them to delete or rename their
copy **and then restart their notebook server** — the reseed runs only in the
pod's `postStart` hook, so deleting a file in a running server does not bring
the new one back and leaves them with neither.

### Warehouse tokens

Four pieces of the `jupyterhub_data` stack and the Keycloak realm make the
single sign-in work, and breaking any one of them surfaces as a
`WarehouseAccessError` in every notebook:

- `enable_auth_state` stores each user's Keycloak tokens, encrypted, in the hub
  database.
- The `user` and `server` roles carry `admin:auth_state!user`, so a single-user
  server's `JUPYTERHUB_API_TOKEN` can read its own user's tokens and no one
  else's. A server started before this scope existed keeps its old token until
  it restarts.
- A `refresh_user` hook (with `auth_refresh_age` 60s) refreshes the tokens when
  the ID token has less than two minutes left. A dead refresh token makes the
  hub answer 403, which `ol-notebook` reports as an expired hub login.
- `ol-marimo-client`, the hub's Keycloak client, has a `starrocks_username`
  mapper from the `saml_uid` attribute. StarRocks' `keycloak_jwt` integration
  logs the user in under that claim.

The tokens include a refresh token, so servers reach the hub API over HTTPS
(`KubeSpawner.hub_connect_url` is the hub's public name, routed in-cluster to
the APISIX gateway with a `hostAliases` entry), and `ol-notebook` refuses a
non-HTTPS `JUPYTERHUB_API_URL`. The StarRocks connection is TLS too: the
client plugin sends a token only over TLS, so `STARROCKS_HOST` is the FE
certificate's name and another `hostAliases` entry points it at the FE Service.

### Claude and Bedrock

The notebook IRSA role can invoke Bedrock foundation models and system-defined
(cross-Region) inference profiles, with no vendor restriction. It has no
`aws-marketplace` permissions, so enabling a third-party model (e.g.
Anthropic's) for the account stays an administrator's decision. Invoking a
model the account hasn't enabled makes Bedrock try to subscribe the account in
the background. Without the caller's Marketplace permissions that fails, and
calls return `AccessDeniedException` once the setup window (up to 15 minutes)
closes. Calls can succeed during that window, so this is not a hard block on
first use; blocking a model outright takes an explicit Deny on invoking it.
Once a model is enabled, invoking it needs no Marketplace permissions
([AWS docs](https://docs.aws.amazon.com/bedrock/latest/userguide/model-access.html)).

To enable a new one, either invoke it once as an identity holding
`aws-marketplace:Subscribe`, `Unsubscribe` and `ViewSubscriptions`, or run
`aws bedrock list-foundation-model-agreement-offers --model-id <id>` and pass
the offer token to `aws bedrock create-foundation-model-agreement`. The account
also needs a valid Marketplace payment method, and Anthropic models need the
one-time use-case form (already done for this account).
`aws bedrock get-foundation-model-availability --model-id <id>` reports
`agreementAvailability: AVAILABLE` once it is enabled. Models not sold through
Marketplace (Amazon, Meta, Mistral, DeepSeek, Qwen) need no enablement.

The assistant's default model is the `jupyterhub_data:bedrock_chat_model` stack
config value. A postStart script fills it into each user's marimo config only
where the user has not chosen a model, and moves users who never changed it
when the value changes.

### Known gaps

- **Published (run-mode) marimo apps use a different login.** They have no hub,
  so APISIX logs the viewer in through `ol-marimo-app-client` and forwards
  their access token in `X-Access-Token`, which `ol-notebook` uses in place of
  the hub token. Author code in a published app can read each viewer's token
  while it is valid; see the `marimo_data` stack's module docstring.
- **Direct lake access is not authorized or attributed per user.** The pods
  share one IRSA role with S3 and Glue read on `ol-data-lake-*-<environment>`,
  so a notebook can read a table from S3/Glue even where the user's StarRocks
  roles deny it, and CloudTrail records the pod identity rather than their SSO
  identity. The notebook templates deliberately document no direct-read recipe,
  but that is documentation, not a control. Narrowing the role or issuing
  per-user credentials is the actual fix. Bedrock calls go through the same
  shared role, so they aren't attributable to a user either.
