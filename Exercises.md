# AI-assisted coding: demos and exercises

Each part starts with a demo, which you can follow on your own copy or just watch, followed by a short exercise. Work from the root of the `rainfall` repository. The prompts and file contents are also in `snippets.md` in the repository, to copy and paste.

Everything happens in Copilot Chat in VS Code. Before you start, open the Chat view, start a new chat with **+**, and set the **Session Target** picker to **Copilot**. If the chat shows a **Sign in** button, select it and sign in with your GitHub account.

## Part 1: Instructions

The repository has conventions, set out in `CONTRIBUTING.md` and the tool configuration in `pyproject.toml`. In this part you'll see how much of that the agent picks up without help, then give it an instructions file.

| File | Read by |
|---|---|
| `AGENTS.md` | Copilot, Codex and many other agents ([agents.md](https://agents.md)) |
| `CLAUDE.md` | Claude Code, and Copilot in VS Code if the `chat.useClaudeMdFile` setting is on |
| `.github/copilot-instructions.md` | GitHub Copilot only |

### Demo

Make sure **Agent** is selected in the dropdown in the chat box. It edits files, runs commands and keeps going until it decides the task is done.

1. With no instructions file, ask:

   > What does this codebase do?

   Then:

   > Add a function to `src/rainfall/stats.py` that returns the longest run of consecutive dry days (0 mm), with tests.

   Watch which files it reads and edits, and which commands it asks to run.

2. Compare the result with `CONTRIBUTING.md`, then select **Undo** in the chat view to reject the agent's changes. Check the Source Control view, and discard anything left over.

3. Start a new chat with **+**, and ask:

   > Create an `AGENTS.md` for this repository from `CONTRIBUTING.md` and `pyproject.toml`. Keep it short: how to run the checks, and the conventions you couldn't work out from the code.

   Check that the file includes these four rules from `CONTRIBUTING.md`, and add any that are missing:

   - Thresholds are module-level constants ending with their unit, such as `WET_DAY_THRESHOLD_MM`
   - New public functions are added to `src/rainfall/__init__.py` and `__all__`
   - A bug fix needs a test that fails without the fix
   - Changes a user would notice get a line under Unreleased in `CHANGELOG.md`

4. Start another new chat, and ask for something larger:

   > Add a function to `src/rainfall/stats.py` that returns the longest run of consecutive dry days (0 mm), and include it in the summary that the `rainfall` command prints. Add tests.

### Your turn

1. In a new chat, ask Copilot to create an `AGENTS.md`, with the prompt from step 3 of the demo.
2. Check it against the four rules in step 3 of the demo, and add any that are missing.
3. In another new chat, give Copilot the larger request from step 4 and check whether the result follows the rules that apply.

## Part 2: Slash commands and skills

A skill is a folder containing a `SKILL.md` file: a name, a description and instructions, in the open [Agent Skills](https://agentskills.io/specification) format. Copilot reads skills from `.github/skills/`.

You can run a skill yourself by typing `/` and its name. The agent can also load it by itself: it compares your request with each skill's description, so the description should say what the skill is for and when to use it.

### Demo: a slash command

Create `.github/skills/release/SKILL.md`:

```markdown
---
name: release
description: Prepare a new release of the rainfall package, following the release steps in CONTRIBUTING.md.
argument-hint: <version, for example 0.4.0>
disable-model-invocation: true  # only runs when you type /release
---

# Release rainfall

Prepare a release with the version number you were given.

1. Run `ruff check .`, `ruff format --check .`, `mypy` and `python -m pytest`. If any of them fail, stop and report the failures.
2. Set the version in `pyproject.toml` and `__version__` in `src/rainfall/__init__.py`.
3. In `CHANGELOG.md`, move the entries under `## [Unreleased]` into a new section, `## [<version>] - <today's date>`, leaving an empty `## [Unreleased]` section above it. Update the comparison links at the bottom of the file.
4. In `CITATION.cff`, update `version` and `date-released`.
5. Don't commit, tag or push. List the files you changed, and suggest the commit message (`chore: release <version>`) and the tag (`v<version>`).
```

In Copilot Chat, type `/release 0.4.0` and review the changes it makes. Then select **Undo** in the chat view before moving on.

### Your turn: a skill the agent picks up

1. Create `.github/skills/add-statistic/SKILL.md` with this checklist, taken from `CONTRIBUTING.md`:

   ```markdown
   ---
   name: add-statistic
   description: Checklist for adding a new statistic to rainfall, such as a total, mean, maximum or count over daily rainfall records. Use whenever adding a public function to src/rainfall/stats.py.
   user-invocable: false  # the agent loads it; it isn't a / command
   ---

   # Adding a statistic to rainfall

   1. Put the function in `src/rainfall/stats.py`, with records as the first argument.
   2. Decorate it with `@validate_records` rather than checking the input in the function.
   3. End every quantity's name with its unit, such as `window_days` and `total_mm`.
   4. Put any threshold in a module-level constant ending with its unit, with a docstring.
   5. Write a NumPy docstring that gives the unit of every quantity.
   6. Raise an exception from `rainfall.exceptions` for bad input, such as a window longer than the records.
   7. Add it to `rainfall/__init__.py` and `__all__`.
   8. Add tests named `test_<function>_<behaviour>` to `tests/test_stats.py`.
   9. Add a line under Unreleased in `CHANGELOG.md`.
   10. Run `ruff check .`, `ruff format --check .`, `mypy` and `python -m pytest`.
   ```

2. In a new chat, without mentioning the skill, ask Copilot:

   > Add a function `max_total_rain` that returns the highest total rainfall over any run of a given number of consecutive days.

3. Check whether it read your `SKILL.md` (the chat lists the files it reads), and whether the result follows the checklist.
4. If you have time, select **Undo**, change the description to something vague, such as `Rainfall helpers.`, and try the same request in a new chat.

## Part 3: Hooks

A hook runs a command at a fixed point in every agent session. Copilot reads hooks from `.github/hooks/`, in VS Code, the Copilot CLI and the cloud agent. Hooks are in preview in VS Code.

### Demo

1. Create `.github/hooks/tests.json`, so the tests run every time the agent finishes and the results are saved to `test-results.txt`:

   ```json
   {
     "version": 1,
     "hooks": {
       "agentStop": [
         {
           "type": "command",
           "command": "python -m pytest -q > test-results.txt 2>&1 || true",
           "timeoutSec": 120
         }
       ]
     }
   }
   ```

2. In **Agent**, ask:

   > Write a test for `moving_average` that checks the last window is included. Don't change `src/rainfall/stats.py`.

   When the agent finishes, open `test-results.txt`: the new test fails. The existing test passed all along, because it only checks that the result isn't empty.

3. Ask Copilot to fix `moving_average`. When it finishes, `test-results.txt` shows every test passing.

### Your turn

The docstring for `total_rain` says its date range is inclusive.

1. Add the hook file above to your copy.
2. In **Agent**, ask for a test for `total_rain` based only on its docstring, without changing `src/rainfall/stats.py`. When the agent finishes, open `test-results.txt`: the new test should fail.
3. Ask Copilot to fix `total_rain`, then check `test-results.txt` again.

## Part 4: MCP

An MCP server gives the agent tools that reach outside your workspace. GitHub's MCP server lets it read and write issues, pull requests and other things on GitHub, acting as you. The repository has some open issues from users.

If your Copilot licence comes through your institution (Copilot Business or Enterprise), its administrators may have switched MCP off. If the server won't start, follow on the shared screen.

### Demo

1. Add GitHub's MCP server to `.vscode/mcp.json`:

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

2. Start it from the Start action VS Code shows above the server in `.vscode/mcp.json`, and sign in to GitHub when asked.
3. Open **Configure Tools** in the chat input and look at the GitHub tools. Some of them create issues, comment and merge pull requests.
4. The agent only needs to read issues today, so limit the server to the issues tools, read-only, by changing the URL:

   ```json
   "url": "https://api.githubcopilot.com/mcp/x/issues/readonly"
   ```

5. Restart the server, check the tool list again, then ask Copilot:

   > What open issues are there on this repository?

### Your turn

1. Add the read-only configuration above to your copy, start the server and sign in.
2. Ask Copilot to read the issue about `mean` and reproduce it.
3. Ask for a test that fails because of the bug, check in `test-results.txt` that it does, then ask for the fix.
4. Ask Copilot to draft a reply to the issue. The read-only server can't post it, so you decide what, if anything, is posted.

## Part 5: Recording AI use

### Demo

Write the commit message yourself in the Source Control view, following the project's convention, and credit the tool with an `Assisted-by:` trailer on the last line:

```text
fix: include the end date in total_rain

Fixes #1.

Assisted-by: GitHub Copilot
```

If you use the Copilot CLI, `/share` saves the session transcript as a Markdown file or a GitHub Gist.

A note for the README:

```markdown
## Use of AI tools

Parts of this code were written with GitHub Copilot (agent mode) in
October 2026. The authors reviewed all AI-assisted changes, and they
are covered by tests in `tests/`. Commits with AI assistance include
an `Assisted-by:` trailer.
```

### Your turn

1. In the Source Control view, stage only your `mean` fix from Part 4 and its test. Leave out `test-results.txt` and anything from earlier parts.
2. Commit it with a message following the project's convention, a line saying it fixes #2, and an `Assisted-by:` trailer.
