New to this? Do these in order, skipping any you already have.

1. Git, with Git Bash on Windows ([Install Git](Install-Git)).
2. The GitHub CLI, signed in ([Install the GitHub CLI](Install-GitHub-CLI)). Only for opening pull requests.
3. Python 3.9 or later ([Install Python](Install-Python)).
4. The plugin, as below.

Stuck? See [Troubleshooting](Troubleshooting).

## Install

From a clone (not run for this wiki):

<!-- snippets: skip (install commands change the agent setup) -->
```sh
git clone https://github.com/m4bwav/evergreen-protocol <plugins root>/evergreen
```

Then follow the README's [Install](https://github.com/m4bwav/evergreen-protocol#install) section for your agent: it registers the clone as a local marketplace and installs the plugin. The easy way is to paste `templates/INSTALL-PROMPT-GIT.txt` into your agent and let it do every step.

## Check the tools

Each of these should print a version:

```sh
git --version
gh --version
python --version
```

On the PC that checked this page, on 2026-12-06:

```text
git version 2.55.0.windows.3
gh version 2.100.0 (2026-09-03)
Python 3.14.6
```

## First run

From the plugin folder:

```sh
python scripts/evergreen.py where
python scripts/evergreen.py audit
```

`where` prints the plugin root and the store path; `audit` prints a status table of every unit it knows. On the PC that checked this page, `evergreen.py --help` printed its usage line with no error. Then ask your agent "evergreen status" or "make this skill self-maintaining".
