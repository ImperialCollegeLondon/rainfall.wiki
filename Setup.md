# Setup

## Prerequisites

Participants will need a [GitHub account](https://github.com/), [VS Code](https://code.visualstudio.com/) with the [GitHub Copilot extension](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot), and the [GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli). If you are eligible, you may want to sign up for [GitHub Education](https://github.com/education) for free access to additional Copilot benefits (registration can take up to one week), although the free version will be sufficient for this session. Foundational knowledge of Python and git would also be an advantage.

If you don't have the required prerequisites for the session, you are still welcome to join the session and watch the instructor working through the interactive aspects of the session.

If you'd rather not install anything, you only need a GitHub account: open the repository in a GitHub Codespace with the button at the top of the README, and everything else is already set up there.

In case you haven't installed these ahead of time, please follow the instructions below.

## 1. GitHub account

Sign up at [github.com](https://github.com/). The free version of Copilot is enough for this session.

## 2. VS Code and the GitHub Copilot extension

1. Install [VS Code](https://code.visualstudio.com/).
2. Install the [GitHub Copilot extension](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot) and sign in with your GitHub account when asked.

## 3. The Copilot CLI

Install it with any one of these:

```bash
npm install -g @github/copilot          # needs Node.js 22 or later
brew install --cask copilot-cli         # macOS and Linux
winget install GitHub.Copilot           # Windows
curl -fsSL https://gh.io/copilot-install | bash   # macOS and Linux
```

Run `copilot` in a terminal. The first time, it asks you to sign in with `/login`.

## 4. Get the repository

You'll also need Python 3.10 or later and Git.

```bash
git clone https://github.com/ImperialCollegeLondon/rainfall.git
cd rainfall
```

Create an environment and install the package, with pip:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e ".[dev]"
```

or with uv:

```bash
uv venv --python 3.13
source .venv/bin/activate
uv pip install -e ".[dev]"
```

On Windows, activate the environment with `.venv\Scripts\activate` instead of `source .venv/bin/activate`.

Check that it works with `python -m pytest`. You should see 16 tests pass.

Activate the environment before starting `copilot`, so that the commands it runs, including the hook in Part 3, use the right Python. In VS Code, select the `.venv` interpreter (Command Palette, then **Python: Select Interpreter**).

The hook in Part 3 is written for bash. On Windows, the simplest option is to use a Codespace or WSL for that part.

## The slides

The slides are linked from the [Home](Home) page, as a PDF.
