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
working there until then. QA and CI no longer set them. The seeded templates
are replaced with the StarRocks versions on each user's next server start; see
[Templates stay current](#templates-stay-current).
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
3. The server opens `~/notebooks/getting_started.py` in the marimo editor. Run
   the cells top to bottom. There is no second login: the notebook queries the
   warehouse with the token from the SSO sign-in in step 1.

Three files are seeded into every user's `~/notebooks/`:

| File | Purpose |
|---|---|
| `getting_started.py` | Minimal template. Connects to the warehouse as you, registers the `engine`, loads the usual libraries. Duplicate it to start something new. |
| `demo.py` | Full tour — finding tables, both query styles, star-schema joins, reactive inputs, charts, and the traps. |
| `README.md` | In-notebook quick reference; this page is the fuller version. |

### Templates stay current

The platform owns these three files. On every server start, any of them that
differs from the version in the image is replaced, and one the image stops
shipping is removed. If you had edited one, your version is moved to
`~/notebooks/template-backups/<UTC timestamp>/` first, so nothing is lost, but
edits made in place don't survive the next start. Work in a copy
(right-click > **Duplicate** in the file browser) or a notebook of your own.
Those are never touched, even if a later template takes the same name.

## Opening notebooks

Double-clicking any `.py` file opens it in the marimo editor. To edit a plain
Python helper module as text, right-click it and choose
**Open With > Editor**. `.ipynb` files open in JupyterLab's notebook editor as usual.

The first open of a notebook builds its environment from its `/// script`
header (see [Sandbox mode](#sandbox-mode-one-environment-per-notebook)). The
editor opens straight away and shows that it is preparing the environment
while uv installs packages, then starts the kernel. The templates' environments
are built into the image, so they skip that step. A notebook that names a
package the templates don't use waits for that download the first time.

Built environments live in a cache on the node's local disk, not in your home
directory, so they last as long as the server does. After the server stops
(including the idle cull, see [Resource limits](#resource-limits)), a notebook
with extra packages builds its environment again on its first open.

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

## Versioning with GitHub

The **Git** panel in the left sidebar clones, commits, diffs, pushes and pulls.
Sign in to GitHub once, from a terminal (**File > New > Terminal**):

```bash
gh auth login --web --git-protocol https
```

Open the URL it prints and enter the code. git then uses that sign-in for every
`github.com` remote, from the panel and the terminal alike. The token is kept
under `~/.config/gh` in your home volume, so it survives restarts. It carries
gh's minimum scopes (`repo`, `read:org`, `gist`), which reach every repository
your GitHub account can. `gh auth logout` removes it, and you can revoke it
under GitHub **Settings > Applications**.

Your commits carry the name and email from your MIT OL login unless you set
your own, which is kept across restarts:

```bash
git config --global user.email "you@users.noreply.github.com"
```

A marimo notebook is a `.py` file, so it diffs and reviews like code. Clone
repositories under `~/notebooks/` or anywhere else in your home; the home volume
keeps them.

## Sharing and publishing

There are two ways to let someone else use a notebook, and they differ in whose
server runs it.

| | Share a link | Publish an app |
|---|---|---|
| Who can open it | Anyone with a server on this hub | Anyone who can log in to the `ol-data-platform` Keycloak realm, no hub server needed |
| Where it runs | In the viewer's own server, as an editable notebook | In its own pod on the apps host, code hidden (`marimo run`) |
| Whose warehouse access | The viewer's | The viewer's |
| Changes | Live: the viewer opens your current file | A snapshot: viewers see what you last published |
| Use it for | A colleague picking up, checking or extending your analysis | A finished tool or report for people who just want the result |

### Share a link

Every server mounts a shared folder at `~/shared_nb/` with one subfolder per
user, named from their username (e.g. `jdoe-mit-edu---1a2b3c4d` for
`jdoe@mit.edu`). You can write only to your own; everyone else's is read-only.
Copy the notebook into yours, then send:

```text
https://nb.data.ol.mit.edu/hub/user-redirect/marimo/?file=shared_nb/<your folder>/<notebook>.py
```

(`nb-qa.data.ol.mit.edu` in QA.) The link opens the notebook in the viewer's
own server, so once they run it, the author's code runs as them: their
warehouse roles, their home directory and anything saved there (such as a `gh`
login), their resource profile. marimo doesn't run a notebook when it opens, so
read the code before running one from someone you don't know. To keep a copy
they can change, they duplicate it into their own home.

### Publish an app

Publishing turns a notebook into an app at
`https://apps.nb.data.ol.mit.edu/<name>/` (`apps.nb-qa.data.ol.mit.edu` in QA).
Viewers log in through MIT OL SSO, see the app with its code hidden, and use
its `mo.ui` controls. Any hub user may publish.

Publish from any of these, which all do the same thing:

- The **Publish** button on the toolbar of a marimo editor tab.
- Right-click a `.py` file in the file browser > **Publish notebook…**.
- **Publish notebook…** in the command palette (Ctrl+Shift+C).
- `ol-notebook publish <file>.py --name <name>` in a terminal.

The name is the app's path: lowercase letters, digits and hyphens, starting
with a letter and not ending with a hyphen, up to 40 characters. `api`, `auth`,
`healthz`, `login`, `logout` and `notebook-publisher` are reserved. It defaults to the file name. Publishing
waits until the app is serving, which can take a few minutes while the app
installs the packages in its `/// script` header, then
gives you the URL. In JupyterLab you can close the dialog while it runs; a
notification reports the result.

Publishing again under a name you already own replaces the app with the
current file. A name someone else owns is refused. Before anything is
deployed, the publisher checks that the notebook has a single valid
`/// script` header, that `marimo check` passes, and that the file is under
900 KiB.

**Queries run as the viewer.** The app uses the same `ol_notebook.warehouse`
code as the editor, but in an app the token comes from the viewer's SSO login
rather than the hub. Each viewer sees only what their own StarRocks roles
grant, so an app that works for you can show a viewer an error or less data.
The flip side: the app's code runs with the token of whoever is viewing it.
Publish only code you would run on a colleague's behalf, and open only apps
from people you trust.

When the notebook is in a git repository, the app records its `origin` remote
(without credentials), and the commit too if the file's committed copy matches
what you published, so you can tell later which version is live.

Manage your apps from **My published notebooks** at
`https://nb.data.ol.mit.edu/services/notebook-publisher/`, which lists each
app's URL, status, restarts and recent log lines and has an **Unpublish**
button, or from a terminal:

```bash
ol-notebook list
ol-notebook status <name>    # pod state, restarts and events
ol-notebook logs <name>
ol-notebook unpublish <name>
```

Limits: ten apps per person, each with 100m CPU reserved, 512 MiB of memory
(up to 1 GiB) and up to 8 GiB of scratch disk. All apps together share a cap of
40 pods and 4 CPU, so a publish can fail when that is full even if you have
fewer than ten. Published apps have no home directory and no access to yours,
so read data from the warehouse, not from files.

**Public apps are not available yet.** Every app requires an SSO login. Making
an app public, with a restricted warehouse role and a review before it goes
live, is planned for a later release.

**Unused apps will be cleaned up.** An app with no viewers for 30 days will be
flagged and unpublished after 60, and an app whose owner's account is disabled
will be unpublished 14 days later unless the platform team transfers it. This
isn't automated yet, so for now please unpublish what you no longer need.

### Other ways to share

- Export to self-contained HTML, or to `.ipynb` for a Jupyter collaborator,
  from **Export…** in the marimo editor's menu.
- Run `marimo run --sandbox <file>.py` on your own machine; uv installs
  `ol-notebook` from PyPI there. To query the warehouse, run it under
  `starrocks-auth` from an ol-data-platform checkout, which logs you in, opens
  a tunnel to StarRocks, and keeps your token fresh while the app runs (see
  [Querying the warehouse](../data_platform/querying_the_warehouse.md) for the
  kubectl context it needs). The tunnel ends at `127.0.0.1`, so turn off the
  TLS hostname check:

  ```bash
  STARROCKS_TLS_VERIFY_IDENTITY=false uv run bin/starrocks-auth --env production \
    --port-forward --output exec -- uvx marimo run --sandbox /path/to/notebook.py
  ```

  `--sandbox` is what builds the environment from the `/// script` header;
  without it marimo uses the base environment, which has none of the notebook
  packages.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `KeyError: 'TRINO_HOST'` in QA, or a Starburst Galaxy login link | The notebook was written against Galaxy (in production it still works until Galaxy is shut down). The templates are replaced with the StarRocks versions when your server restarts, so restart it from `/hub/home`. For a notebook of your own, copy the connection cell from the new `getting_started.py`. |
| A template you edited lost your changes | The templates are reset on every server start. Your version is in `~/notebooks/template-backups/<UTC timestamp>/`. Work in a duplicate from now on. |
| `WarehouseAccessError: Your JupyterHub login has expired` | The hub could not renew your token because your hub login ended. Reload the JupyterHub page, sign in again, and re-run the cell. |
| `WarehouseAccessError: JupyterHub returned no Keycloak token for this server` | Your server started before JupyterHub could hand tokens to it. Stop it from `/hub/home`, start it again, and re-run the cell. |
| `WarehouseAccessError: The access token has no starrocks_username claim` | The Keycloak client is missing its `starrocks_username` mapper (it maps the Keycloak user id). Ask the platform team. |
| `No database selected` or `Unknown database` | A table name without its catalog. Use `{dimensional}.table`, or the full `catalog.schema.table`. |
| `StarRocks planner use long time ... in logical phase` | StarRocks stopped planning at its time limit, which fetching a lake table's metadata can run past. Re-run the cell, or put `/*+ SET_VAR(new_planner_optimize_timeout = 10000) */` right after `SELECT`. |
| Counts look too high | A join to an SCD2 dimension missing its version filter, so the key matched every historical version. Add `AND <dim>.is_current` for a current-state question, or match the fact's date against the row's `effective_date`/`end_date` interval for an as-of one. |
| Data sources panel looks empty | Expand `engine`, then the lake catalog; schemas load lazily. An entry reading *no databases available* is a raw DB-API connection and can never show a tree. |
| Query never returns | Missing `LIMIT` on a fact table. Interrupt the kernel, add one, and `EXPLAIN` the query to see what it scans. |
| `ModuleNotFoundError` right after `pip install` | Sandbox mode. Add the package to the `/// script` header and restart the kernel. |
| Pod will not start | Check the chosen profile; **Large** needs a node with room. Retry with **Standard**. |
| `AccessDeniedException` calling a Bedrock model, possibly after it worked for a few minutes | The model isn't enabled for the AWS account. Ask the platform team to enable it, or use one that is (the assistant's default is). |
| The AI assistant says `pydantic-ai-slim` is required | Your server is on an image from before Bedrock support. Stop and restart your server from the hub control panel. |
| Publishing says the name is taken | Someone else published under that name. Pick another; you can only update apps you published. |
| Publishing says `marimo check` failed | The notebook has an error marimo can see without running it, e.g. two cells defining the same name. The message lists it; fix it in the editor and publish again. |
| Publishing says you have the most published notebooks allowed | The limit is ten. Unpublish one from **My published notebooks** or with `ol-notebook unpublish`. |
| A published app shows `WarehouseAccessError: This cell ran without a browser request` | A query ran with no browser request behind it, so there was no viewer token to log in with. Reload the page or interact with the app. |
| A published app shows `WarehouseAccessError: The access token has no starrocks_username claim` | `ol-marimo-app-client` is missing its `starrocks_username` mapper. Ask the platform team. |
| Publishing times out after 5 minutes with "The notebook didn't start serving" | One cause is that all published apps together have hit the namespace's 40-pod / 4-CPU cap, so the app's pod is never admitted. Unpublish apps you no longer need, or ask the platform team to check the `marimo` namespace's quota. |
| A published app is down and stays down | Its pod was evicted (usually for going over its 8 GiB scratch-disk limit) or lost with its node, and isn't replaced automatically. `ol-notebook status <name>` shows why; publish it again to bring it back. |

## Operating this environment

| Piece | Location |
|---|---|
| Image and notebook templates | [`ol-data-platform/images/marimo-jupyterlab/`](https://github.com/mitodl/ol-data-platform/tree/main/images/marimo-jupyterlab) |
| Warehouse login (`ol-notebook`) | [`ol-data-platform/packages/ol-notebook/`](https://github.com/mitodl/ol-data-platform/tree/main/packages/ol-notebook) |
| JupyterHub deployment | [`ol-infrastructure/src/ol_infrastructure/applications/jupyterhub_data/`](https://github.com/mitodl/ol-infrastructure/tree/main/src/ol_infrastructure/applications/jupyterhub_data) |
| JupyterLab Publish command | [`ol-data-platform/packages/ol-notebook-jupyterlab/`](https://github.com/mitodl/ol-data-platform/tree/main/packages/ol-notebook-jupyterlab) |
| Notebook publisher service | [`ol-data-platform/services/notebook-publisher/`](https://github.com/mitodl/ol-data-platform/tree/main/services/notebook-publisher) |
| Published app runtime image | [`ol-data-platform/images/marimo-runtime/`](https://github.com/mitodl/ol-data-platform/tree/main/images/marimo-runtime) |
| Publisher deployment, `marimo` namespace guardrails, apps host | [`ol-infrastructure/src/ol_infrastructure/applications/marimo_data/`](https://github.com/mitodl/ol-infrastructure/tree/main/src/ol_infrastructure/applications/marimo_data) |
| Published app alerts | [`grafana_alerting/metric_rules/marimo_published_apps.py`](https://github.com/mitodl/ol-infrastructure/blob/main/src/ol_infrastructure/infrastructure/grafana_alerting/metric_rules/marimo_published_apps.py) |
| Keycloak clients (`ol-marimo-client`, `ol-marimo-app-client`) | [`substructure/keycloak/ol_data_platform.py`](https://github.com/mitodl/ol-infrastructure/blob/main/src/ol_infrastructure/substructure/keycloak/ol_data_platform.py) |
| Warehouse models | [`ol-data-platform/src/ol_dbt/models/`](https://github.com/mitodl/ol-data-platform/tree/main/src/ol_dbt/models) |

The image builds and publishes to `ghcr.io/mitodl/marimo-jupyterlab` on every
push to `main` that touches `images/marimo-jupyterlab/`,
`packages/ol-notebook/`, `packages/ol-notebook-jupyterlab/` or the build
workflow. The deployment pins its tag as `MARIMO_JUPYTERLAB_VERSION` in
ol-infrastructure's `src/bridge/lib/versions.py`, so a new image reaches users
only after that pin is bumped and the stack is applied. The runtime image and
the publisher are pinned the same way, as `MARIMO_RUNTIME_VERSION` and
`NOTEBOOK_PUBLISHER_VERSION`.

### Changing the templates

Templates are baked into the image at `/usr/local/share/marimo/templates/`.
The `singleuser.lifecycleHooks.postStart` hook runs
`seed_notebook_templates.py` (in the `jupyterhub_data` stack), which makes the
copies in `~/notebooks/` match them on every server start. It records what it
wrote, and the hash of each file, in `~/notebooks/.managed-templates.json`. A
copy whose hash differs from the record was edited by the user, so it is moved
to `~/notebooks/template-backups/<UTC timestamp>/` before being replaced. Only
names in that record are managed, so a new template never overwrites a user's
own notebook of the same name.

So: edit the templates in `ol-data-platform`, merge to `main`, wait for the
image build, bump `MARIMO_JUPYTERLAB_VERSION`, and apply. Each user gets the new
templates on their next server start. The image also builds the templates' uv
environments, at the paths the copies have in a user's home, so a template
change rebuilds that cache layer.

### Published notebook apps

The publisher is a JupyterHub service (`notebook-publisher`, a Deployment in the
hub's `jupyter-data` namespace). It authenticates callers with their hub token,
so it never trusts a header set by the gateway. Each publish creates, in the
`marimo` namespace:

- a `MarimoNotebook` (`kubectl get marimos -n marimo`), which marimo-operator
  turns into a bare Pod and a Service. The owner is in the
  `ol.mit.edu/owner` annotation.
- two Secrets owned by it: the marimo token and the `Authorization` header
  APISIX injects with it. Each revision gets a new token.
- an `ApisixRoute` on the apps host that logs the viewer in through
  `ol-marimo-app-client` and forwards their access token in `X-Access-Token`.

**Pulumi does not own these objects.** They are user content. The
`marimo_data` stack owns only the shared pieces: the publisher, its RBAC, the
apps host certificate and OIDC plugin config, a ResourceQuota and LimitRange,
the restricted Pod Security Standard on the namespace, and
ValidatingAdmissionPolicies on `MarimoNotebook`s, Secrets and `ApisixRoute`s.
The `MarimoNotebook` policy admits only `run` mode, the runtime image and the
`marimo-published` ServiceAccount, and rejects sidecars, extra volumes and
Secret-backed env. The publisher's Role can create and delete Secrets in
`marimo` but never read them.

Day-to-day operations:

- **Unpublish an app for someone:** `kubectl delete marimo <name> -n marimo`.
  Garbage collection removes its Secrets and route.
- **A Failed app stays down.** marimo-operator v0.3.0 recreates a pod only
  when its spec hash changes, so an evicted app stays down. Delete the pod
  (`kubectl delete pod <name> -n marimo`) and the operator recreates it, or
  the owner publishes again.
- **Operator upgrades:** the spec hash is computed from the pod the operator
  builds (`pkg/resources/pod.go` in v0.3.0), so a release that changes that
  pod restarts every app at once. Read the release's diff before bumping
  `MARIMO_OPERATOR_VERSION`.
- **Alerts:** the `marimo-published-apps` rule group fires on a crash-looping,
  OOM-killed, failed or long-pending app (to `devops-warnings`) and on the
  namespace quota passing 90% (Rootly, `severity=warning`). The alert names the
  notebook; the owner is on the `MarimoNotebook`.
- **Stale apps:** the policy (decided 2026-12-07, which settles the stale-app
  open question in the
  [marimo-first data notebooks spec](https://github.com/mitodl/ol-infrastructure/blob/main/docs/plans/marimo-first-data-notebooks-spec.md))
  is to flag an app after 30 days with no viewer
  traffic and unpublish it at 60, and to unpublish an app 14 days after its
  owner's Keycloak account is disabled unless ownership is transferred (rewrite
  the `ol.mit.edu/owner` annotation and the `ol.mit.edu/owner-hash` label).
  Neither runs automatically yet.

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
  mapper from the Keycloak user id, which every account has however it logs
  in. StarRocks' `keycloak_jwt` integration logs the user in under that claim.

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

- **A published app's code can read each viewer's access token.** Apps query
  as the viewer with the token APISIX forwards in `X-Access-Token`, and nothing
  stops the author's code from reading that header and using the token
  elsewhere while it is valid. Any hub user may publish, so this is trust in
  the author, not a technical control; see the `marimo_data` stack's module
  docstring.
- **Opening a shared link runs the author's code as you.** The `~/shared_nb`
  mounts make each subfolder writable only by its owner, so nobody but the
  author can change what a link runs. The code itself still runs with the
  viewer's warehouse access, as in a published app.
- **Direct lake access is not authorized or attributed per user.** The pods
  share one IRSA role with S3 and Glue read on `ol-data-lake-*-<environment>`,
  so a notebook can read a table from S3/Glue even where the user's StarRocks
  roles deny it, and CloudTrail records the pod identity rather than their SSO
  identity. The notebook templates deliberately document no direct-read recipe,
  but that is documentation, not a control. Narrowing the role or issuing
  per-user credentials is the actual fix. Bedrock calls go through the same
  shared role, so they aren't attributable to a user either.
