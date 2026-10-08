# Building ITEMS from source

For development, or if you want to run ITEMS without Docker.

## Requirements

- Python 3.13 or newer
- Git

## Get the code

```bash
git clone https://github.com/SwatKat1977/items.git
cd items
```

To build a release rather than the development branch, check out its tag
first, e.g. `git checkout V0.3.0`.

## Create a virtual environment and install dependencies

Each service has its own requirements file in `requirements/`. For a full
local setup install all four:

```bash
python -m venv .venv
# Linux / macOS
source .venv/bin/activate
# Windows
.venv\Scripts\activate

pip install -r requirements/requirements_identity.txt
pip install -r requirements/requirements_cms.txt
pip install -r requirements/requirements_gateway.txt
pip install -r requirements/requirements_web_portal.txt
```

## Create the databases

Ready-made databases are in `databases/` (`items_cms.LATEST.db` and
`items_identity.LATEST.db`). To build fresh ones:

**Identity** (creates the tables and the default administrator):

```bash
export PYTHONPATH=items/tool_identity_db_builder:items/shared
python items/tool_identity_db_builder/db_builder.py -d items_identity.db -r
```

`-r` generates a random admin password; use `-a <password>` to set your own.
See `db_builder.py -h` for all options.

**CMS** (must be run from inside its folder):

```bash
cd items/tool_cms_db_builder
PYTHONPATH=../.. python db_builder.py -d ../../items_cms.db
```

## Run the services

Scripts for each service are in `scripts/` (`.sh` for Linux/macOS, `.bat`
for Windows). Start each in its own terminal, from the repository root:

```bash
./scripts/runIdentity.sh
./scripts/runCMS.sh
./scripts/runGateway.sh
./scripts/runWebPortal.sh
```

The service configuration files are in `configs/`.

<!-- TODO(Swatkat1977): confirm which config files and URLs to use for a non-Docker run. configs/gateway.cfg points at Docker hostnames (identity_svc, cms_svc ...); a local run needs localhost URLs. Also confirm the local web portal port (Postman environment uses 8080). -->

## Run the tests

```bash
./scripts/testCMS.sh        # or testCMS.bat on Windows
```

Each service has its own test script (`testIdentity`, `testGateway`,
`testWebPortal`, `testShared`). The CMS gate requires 100% coverage.

## Linting

```bash
./scripts/lintCms.sh        # lintGateway, lintIdentity, lintWebPortal
```
