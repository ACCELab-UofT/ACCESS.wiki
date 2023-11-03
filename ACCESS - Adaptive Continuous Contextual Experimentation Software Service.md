---
Tags: [SoftwareInfrastructure]
---

# ACCESS - Adaptive Continuous Contextual Experimentation Software Service

## Reading List 
- [ ] [[PostgreSQL + Prisma Python]] - DB + ORM
- [ ] [[Environment Management - Prod vs Dev]] - general Env management principles
- [ ] [[Railway]] - CLI, Env
- [ ] [[FastAPI]] - just general usage
- [ ] [[Pydantic + Pyright]] - Typing
- [ ] [[Python Poetry]] - package management + venv
	- [ ] How does Poetry work with Railway?
- [ ] [[Uvicorn]] - ASGI web server. Deploys FastAPI
- [ ] [[Python Testing]]
	- [ ] [[Python: Hypothesis]]
	- [ ] [[PyTest]]
- [ ] [[FastAPI Key Auth]] - gotta secure those endpoints 
- [ ] [[GitHooks and GitActions]] - good practices enforced
- [ ] [[Ruff: Python Code Formatting]] - gotta stay clean

## Non-Software Aspects of ACCESS
[[ACCESS Stats and Research Notes]]

## Developer Setup

[[ACCESS Developer Instructions]]
[[ACCESS Stack]]

## Core Principles

### UX and DX for Creating Adaptive Contextual Experiments

- via front-ends that will be built later like ABScribe, it should be incredibly easy for anyone to build an ABTest that is adaptive and contextually sensitive
- via our API it should be easy for a developer with little knowledge about ABTesting to create an ABTest on their platform. 
	- example: React hook for useABTest

### Software Done Right 
- Good project management
- Linting and formatting
- CI/CD
- Rock solid documentation
- Railway used throughout, not as an after-thought
- Solid choices for backend design



### What makes a well structured software project?

* solid commit messages - consistent formatting
* pull requests that get REVIEWED
* good branching practices
* trackable tasks - git issues
* consistent formatting
* consistent and well used tooling - like CI/CD, railway, etc.
* Incredible documentation - you should not have to google external documentation to learn what needs to be known
* TESTS - NO PULL REQUESTS APPROVED WITHOUT TESTS
* github is home for devs - wiki and issues all live there and only there

## Project Milestones
---
### Create the full documentation for the project structure
#Milestone 

#TODOs: 

- [ ] outline the full software stack + tooling before-hand. 
- [ ] review tooling and software stack as a team - consider alternatives
- [ ] decide on linting and formatting standards as a team - what + why?
    - [ ] get everyone's editors to support the linting and formatting standards together
- [ ] Outline commit message formatting
- [ ] Outline what makes a good test
- [ ] document the shit out of this in a shareable location - git wiki
    - [ ] must include onboarding procedure - how do you go from "I'm new here" -> I just nailed my dev env + first ticket
- [ ] accountability - we all need to sign on that we will follow these structures. If something can't get out the door on time BECAUSE we're following these strict procedures, that means the procedures are preventing us from releasing something half-assed and we need to slow down. Good shit takes time. Take the time to do good shit.
--- 
### Get skeleton of project structure out + template it
#Milestone 

- [ ] Build the project according to spec
- [ ] Create a template so that you can clone this project structure every time

---
###  Outline the software architecture
#Milestone 

#GuidingQuestions:
- What does the finished product look like for a developer of the project?
- What does the finished product look like for a developer using the project?
- How do we want users to interact with it?

* Basically, I want it to be stupid easy for a developer to create an adaptive experiment
* Then I want it to be really easy for a dev to create front-ends that create adaptive experiments, that way anyone can use their front-end to create a specific kind of adaptive experiment quickly and easily.

- [ ] Create a list of classes and their interactions
- [ ] outline the user workflows - we're creating an API so how does a dev navigate using the API to create and interact with an Experiment (ACE - Agile Component Experiment)
- [ ] Outline the necessary software components + how to test them properly
- [ ] Create tickets

---
### Version 0.1 launch
#Milestone 

- [ ] Get to work and create the software according to spec


## Project Decisions

### Software stack
#todo read all this:
* DB + ORM -> PostgreSQL + Prisma Python
* Type Safety -> Prisma Python + Pydantic + pyright (disabling everything that ruff does) 
* Framework for API -> FastAPI
* Hosting -> Railway for PostgreSQL + the FastAPI server
    * uvicorn + gunicorn for running the server?
* Package and Project management -> Poetry
* Testing -> pytest + hypothesis + https://fastapi.tiangolo.com/tutorial/testing/
* Auth -> API Keys via fastapi.security.APIKeyHeader 
    * https://itsjoshcampos.codes/fast-api-api-key-authorization
    * https://fastapi.tiangolo.com/reference/security/?h=api
* CI/CD -> git hooks (local) + github actions (server-side)
	* https://docs.github.com/en/actions/quickstart
* formatting -> ruff - black

#### ruff 

https://docs.astral.sh/ruff/configuration/

```toml
[tool.ruff]
# Exclude a variety of commonly ignored directories.
exclude = [
    ".bzr",
    ".direnv",
    ".eggs",
    ".git",
    ".git-rewrite",
    ".hg",
    ".mypy_cache",
    ".nox",
    ".pants.d",
    ".pytype",
    ".ruff_cache",
    ".svn",
    ".tox",
    ".venv",
    "__pypackages__",
    "_build",
    "buck-out",
    "build",
    "dist",
    "node_modules",
    "venv",
]

# Same as Black.
line-length = 88
indent-width = 4

# Assume Python 3.8
target-version = "py38"

[tool.ruff.lint]
# Enable Pyflakes (`F`) and a subset of the pycodestyle (`E`)  codes by default.
# Unlike Flake8, Ruff doesn't enable pycodestyle warnings (`W`) or
# McCabe complexity (`C901`) by default.
select = ["E4", "E7", "E9", "F"]
ignore = []

# Allow fix for all enabled rules (when `--fix`) is provided.
fixable = ["ALL"]
unfixable = []

# Allow unused variables when underscore-prefixed.
dummy-variable-rgx = "^(_+|(_+[a-zA-Z0-9_]*[a-zA-Z0-9]+?))$"

[tool.ruff.format]
# Like Black, use double quotes for strings.
quote-style = "double"

# Like Black, indent with spaces, rather than tabs.
indent-style = "space"

# Like Black, respect magic trailing commas.
skip-magic-trailing-comma = false

# Like Black, automatically detect the appropriate line ending.
line-ending = "auto"

```

```toml
[tool.ruff.lint]
# 1. Enable flake8-bugbear (`B`) rules, in addition to the defaults.
select = ["E4", "E7", "E9", "F", "B"]

# 2. Avoid enforcing line-length violations (`E501`)
ignore = ["E501"]

# 3. Avoid trying to fix flake8-bugbear (`B`) violations.
unfixable = ["B"]

# 4. Ignore `E402` (import violations) in all `__init__.py` files, and in select subdirectories.
[tool.ruff.lint.per-file-ignores]
"__init__.py" = ["E402"]
"**/{tests,docs,tools}/*" = ["E402"]

[tool.ruff.format]
# 5. Use single quotes for non-triple-quoted strings.
quote-style = "single"

```

#### pyright

```
[tool.pyright]
include = ["src"]
exclude = ["**/node_modules",
    "**/__pycache__",
    "src/experimental",
    "src/typestubs"
]
ignore = ["src/oldstuff"]
defineConstant = { DEBUG = true }
stubPath = "src/stubs"
venv = "env367"

reportMissingImports = true
reportMissingTypeStubs = false

pythonVersion = "3.6"
pythonPlatform = "Linux"

executionEnvironments = [
  { root = "src/web", pythonVersion = "3.5", pythonPlatform = "Windows", extraPaths = [ "src/service_libs" ] },
  { root = "src/sdk", pythonVersion = "3.0", extraPaths = [ "src/backend" ] },
  { root = "src/tests", extraPaths = ["src/tests/e2e", "src/sdk" ]},
  { root = "src" }
]

```

#### Auth via FastAPI api Keys

https://fastapi.tiangolo.com/reference/security/?h=api

```python
from fastapi import Depends, FastAPI
from fastapi.security import APIKeyHeader

app = FastAPI()

header_scheme = APIKeyHeader(name="x-key")


@app.get("/items/")
async def read_items(key: str = Depends(header_scheme)):
    return {"key": key}
```

#### Github Actions
https://docs.github.com/en/actions/quickstart
```yaml
name: GitHub Actions Demo
run-name: ${{ github.actor }} is testing out GitHub Actions 🚀
on: [push]
jobs:
  Explore-GitHub-Actions:
    runs-on: ubuntu-latest
    steps:
      - run: echo "🎉 The job was automatically triggered by a ${{ github.event_name }} event."
      - run: echo "🐧 This job is now running on a ${{ runner.os }} server hosted by GitHub!"
      - run: echo "🔎 The name of your branch is ${{ github.ref }} and your repository is ${{ github.repository }}."
      - name: Check out repository code
        uses: actions/checkout@v4
      - run: echo "💡 The ${{ github.repository }} repository has been cloned to the runner."
      - run: echo "🖥️ The workflow is now ready to test your code on the runner."
      - name: List files in the repository
        run: |
          ls ${{ github.workspace }}
      - run: echo "🍏 This job's status is ${{ job.status }}."
```

#### gitignore
```toml
# =================================
# Editors and IDEs
# =================================

# Visual Studio Code
.vscode

# PyCharm, etc.
.idea
*.iml

# vim
*.swp


# =================================
# Python artifacts
# =================================

# Byte-compiled / optimized / DLL files
__pycache__/
*.py[cod]
*$py.class

# Hiding your virtual environment folder
env/
venv/
myenv/
venv.bak/
myenv.bak/

# Pytest
.pytest_cache/

# Pyre type checking files
.pyre/

# Pybuilder
target/

# Jupyter Notebook
.ipynb_checkpoints

# IPython
profile_default/
ipython_config.py

# Pipenv
#   According to pypa/pipenv#598, it is recommended to include Pipfiles to control:
#   > the pipenv environment and what is downloaded when a pipenv install is initiated
#   > This can be crucial to replicate test environments more effectively.
#   Therefore, you might want to comment the relevance sweep first.
#Pipfile
#Pipfile.lock

# PEP 582; Used by e.g. github.com/David-OConnor/pyflow
__pypackages__/

# Celery
celerybeat-schedule
celerybeat.pid

# SageMath parsed files
*.sage.py

# =================================
# Environment
# =================================

# dotenv environment variables file
.env
.env.test

# Packages
*.egg
*.egg-info
dist/
build/
eggs/
parts/
var/
sdist/
develop-eggs/
.installed.cfg
lib/
lib64/
__pycache__/
*.pyc
*.pyo
*.pyd
*.pyi proceeded
.Python
pip-log.txt
pip-delete-this-directory.txt


# =================================
# Log files
# =================================

*.log

# =================================
# OS generated files
# =================================

# macOS
.DS_Store

# Linux
*~

# Windows
desktop.ini
*.lnk

# =================================
# Poetry
# =================================

# .lock file at the root dir, is used to "freeze" the exact versions of the dependencies

# =================================
# Prisma
# =================================

# generated client
@prisma/client

```

### Project structure

/ACCESS                 # Root directory
├── .github/workflows  # Contains Github Actions CI/CD scripts
├── prisma             # Contains prisma related files for ORM
│   └── schema.prisma
├── tests              # Contains automated tests
│   ├── __init__.py
│   ├── test_main.py
│   └── data_for_test.py
├── app                # Application specific code
│   ├── __init__.py
│   ├── models.py      # Pydantic models, could also be under api/
│   ├── main.py        # FastAPI app initialization
│   ├── api.py         # FastAPI routes
│   │   └── auth.py    # FastAPI endpoints related to authentication
│   └── db.py          # Handles db specific stuff, initialises prisma-python
├── githooks           # Contains git hooks scripts
│   ├── pre-commit
│   ├── post-checkout
│   └── pre-push
├── poetry.lock
├── pyproject.toml     # Poetry dependencies for project
├── README.md
└── .gitignore
```

Here is an explanation of what the Python files generally contain:

- `main.py`: contains your FastAPI app and routes. The functions here respond to incoming HTTP requests and return HTTP responses.
- `models.py`: It contains the Pydantic and Prisma models of your app that help with reading data from requests and in the database.
- `api.py`: It includes the code that handles HTTP requests and produces responses.
- `api/auth.py`: code related specifically to things like logging in and generating/clearing authentication tokens.
- `db.py`: this file sets up anything database related using prisma-python.

The structure is geared towards a middleware scale app, you can elaborate it more elaborated based on your needs.

For larger applications, you can go even further by breaking the `api.py` file into multiple files underneath a new `routes` directory.

## Resources 
* https://fastapi.tiangolo.com/deployment/https/?ref=vidavolta.io
