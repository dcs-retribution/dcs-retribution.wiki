Welcome to the dev guide !

## Technical sum up

DCS Retribution is coded in Python, with QT6 as UI framework.
It uses pyDCS to generate DCS World missions.

Before contributing to DCS Retribution, you should also maybe consider contributing to [PyDCS](https://github.com/pydcs/dcs), this is a great way to contribute indirectly to the project.

## Project history

DCS Liberation was a project started in 2018 by shdwp, original repo is still available here : https://github.com/shdwp/dcs_liberation

The original UI was different, and the mission generation process was different as well from version 2.0+

DCS Retribution is a 2022 fork of DCS Liberation, and is the actively-maintained project this guide covers.

## Required tools

* [Python 3.10+](https://www.python.org/downloads/)
* A code Editor for Python. I recommend [PyCharm Community Edition](https://www.jetbrains.com/pycharm/download/#section=windows), you can add plugin for Lua.

When you install Python, make sure to install pip for dependencies management. This should come preinstalled.

## Checkout the repository code with git

**Branches**

* **dev** : the default integration branch and the current version being worked on; might be unstable. This is the branch a fresh clone checks out, and the branch all pull requests should target.

The following instructions work for the git command line. If using the GitHub Desktop or `gh` tools, the steps will be the same but the exact commands will differ.

To get started with development, fork the repository through the github UI. Then clone your fork by running:

```
git clone https://github.com/<username>/dcs-retribution.git
```

This will automatically check out the `dev` branch.

Please see [Pull requests](#Pull-requests) for instructions on which branch should be targeted with PRs.

## Creating a Python virtual environment

A Python virtual environment (virtualenv) is a local copy of the Python distribution for a specific project. This allows you to install the project dependencies local to the environment rather than globally on your system, which makes it easier to reset your environment if something goes wrong.

To create and use a virtualenv, run:

```
cd dcs-retribution
python -m venv ./venv
```

Then activate it. The command depends on your shell:

* **Windows, git-bash** : `source venv/Scripts/activate`
* **Windows, PowerShell** : `.\venv\Scripts\Activate.ps1`
* **Windows, cmd.exe** : `.\venv\Scripts\activate.bat`
* **macOS / Linux** : `source venv/bin/activate`

Once the virtualenv is **activated**, install the dependencies and the pre-commit hooks:

```
python -m pip install -r requirements.txt
pre-commit install
```

The first command creates the virtualenv in the directory `venv` (this matches the directory name the CI pipeline uses). Activating it replaces the `python` and `pip` for the current shell with the ones in the virtualenv — do this **before** installing, otherwise the dependencies land in your system Python. The last two commands install the project's dependencies and the pre-commit hooks that run the auto-formatter on commit.

Whenever you open a new terminal, you'll need to re-run the activate command for your platform.

If you're using PyCharm, you can configure the project to use your virtualenv in the project settings: ![virtualenv project settings](https://user-images.githubusercontent.com/315852/117738890-e6890800-b1b1-11eb-9eec-1796af594e79.png)

## Running from sources

### Windows terminal (using git-bash)
If you run from sources for the first time, you need to build the frontend, otherwise you won't be able to see the map. For the frontend to build, you need npm installed, which you can get on the [Node.js webpage](https://nodejs.org/en/download/). After installing node.js and npm, do the following for the first build:
```
cd client
npm install
npm run build
```

Every time you update the repo you should rebuild the front-end:

```
cd client
npm run build
```

If you're not developing the front-end (or the API boundary) that's enough. Otherwise, see `client/README.md`.

Set up your virtual env (described above), activate your env, then:

```
PYTHONPATH=. python ./qt_ui/main.py
```

### OS X terminal

Set up your virtual env (described above), activate your env, then:

```
PYTHONPATH=. LOCALAPPDATA=. python ./qt_ui/main.py
```

The LOCALAPPDATA=. environment variable will result in settings files being put in a sub folder in your local dev directory.

### Running from PyCharm

You can run DCS Retribution from source with this configuration: (Adapt it to your env)

![PyCharm run configuration](https://user-images.githubusercontent.com/89945461/132121682-0c48c318-dd70-4d82-a506-fd62be241403.png)

### Command-line options

`qt_ui/main.py` accepts a few options beyond a plain launch:

* `--dev` — enable development mode (used with the front-end dev server above).
* `--show-sim-speed-controls` / `--no-show-sim-speed-controls` — show or hide the sim-speed controls in the top panel.

It also has subcommands for headless / tooling tasks:

* `new-game` — generate a game without the UI. Flags include `--blue`, `--red`, `--supercarrier`, `--auto-procurement`, `--use-new-squadron-rules`, `--inverted`, `--date`, `--restrict-weapons-by-date`, `--cheats`, and `--advanced-iads`.
* `lint-weapons <aircraft>` — check the weapon data for an aircraft variant.
* `dump-task-priorities` — dump the AI task-priority tables.

## Type checkers and linters

We use [black](https://github.com/psf/black) for auto-formatting. The pre-commit hook will automatically run the formatter when you make a commit. See their docs for instructions on configuring black to run in your editor.

We use [mypy](https://mypy.readthedocs.io/en/stable/) for type checking. Python has built-in support for type annotations but does not perform any checking; that work is delegated to tools like mypy. All new code should include type annotations, and it's generally a good idea to add type annotations to any function you touch.

To check for type errors, run both of these — CI runs each as a required gate on PRs:

```
mypy game
mypy tests
```

`qt_ui` is not type-checked because `PySide6` (the Python Qt API) contains many patterns that do not play well with the type checker, but it's good to add the annotations anyway as they help the reader.

The type checker is **not** run as part of pre-commit, since that makes it harder to create WIP commits, but is run as a part of the PR and build checks, so it's best to run before uploading a PR, and definitely should be run before a push to `dev`.

## Making a release

[Release Process](Release-process)

## Pull requests

Please make a new branch from `dev`, and make your pull requests to `dcs-retribution/dev`.

We can only merge/revert whole PRs, which means you should try and keep the size of each individual PR as small as possible. Ideally, one PR for one feature/bugfix/change. Also, review latency doesn't scale linearly with review time, and review time doesn't scale linearly with PR complexity. **Smaller PRs will likely get reviewed sooner and faster.** In addition, it's not possible for the testers to isolate bugs on a sub-build level.

New features and bug fixes in pull requests are usually worth mentioning in the changelog. Exceptions are fixes for bugs that never shipped (were only present in a canary build), and changes with no intended user observable behavior, such as a refactor. If you're comfortable writing the note yourself, add it to `changelog.md` in the root of the project in the section for the upcoming release.

If you're new to GitHub, https://guides.github.com/introduction/flow/ and the other tutorials on that site may be helpful.