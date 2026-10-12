# AI-assisted coding: demos and exercises

Each part has a demo, which you can follow along with or just watch, then a short exercise. Copy prompts and files from the boxes on this page with the copy button in their top-right corner.

## Before you start

1. Open the `rainfall` repository in VS Code or a Codespace (see [Setup](Setup)).
2. In the Chat view, set the **Session Target** picker to **Copilot**, and select **Sign in** if the chat shows it.
3. Make sure **Agent** is selected in the dropdown in the chat box.

**New chat** means select **+** at the top of the Chat view first, so the agent starts with no memory of earlier chats.

**Discard** means undo the agent's changes in the Source Control view: select **Discard All Changes**. It throws away everything you haven't committed, so commit the files you want to keep first (stage them in the Source Control view, type a message and select **Commit**).

## Part 1: Instructions

The repository has conventions, set out in `CONTRIBUTING.md` and the tool configuration in `pyproject.toml`. In this part you'll see how much of that the agent picks up without help, then give it an instructions file.

| File | Read by |
|---|---|
| `AGENTS.md` | Copilot, Claude, Codex and many other agents ([agents.md](https://agents.md)) |
| `CLAUDE.md` | Claude Code, and Copilot in VS Code if the `chat.useClaudeMdFile` setting is on |
| `.github/copilot-instructions.md` | GitHub Copilot only |

### What to look for

These are all in `CONTRIBUTING.md`:

- A NumPy docstring that gives the unit of every quantity
- `@validate_records` on the function, rather than its own input checks
- Units at the end of names, such as `longest_days`
- A named constant, such as `DRY_DAY_THRESHOLD_MM`, instead of a bare `0.0`
- The function added to `__init__.py` and `__all__`
- Tests in `tests/test_stats.py`, named `test_<function>_<behaviour>`
- A line under Unreleased in `CHANGELOG.md`

### Demo

1. **New chat.** With no instructions file, ask:

   ```text
   What does this codebase do?
   ```

   Then, in the same chat:

   ```text
   Add a function to `src/rainfall/stats.py` that returns the longest run of consecutive dry days (0 mm).
   ```

   Watch which files it reads and edits, and which commands it asks to run.

2. Check the result against **What to look for**, then **discard** the agent's changes.

3. **New chat.** Ask:

   ```text
   Create an `AGENTS.md` for this repository from `CONTRIBUTING.md` and `pyproject.toml`. Keep it short but comprehensive: how to run the checks, and every convention a contributor needs to follow.
   ```

   Check that the file includes these four rules from `CONTRIBUTING.md`, and add any that are missing:

   - Thresholds are module-level constants ending with their unit, such as `WET_DAY_THRESHOLD_MM`
   - New public functions are added to `src/rainfall/__init__.py` and `__all__`
   - New functions need tests, and a bug fix needs a test that fails without the fix
   - Changes a user would notice get a line under Unreleased in `CHANGELOG.md`

   Then commit `AGENTS.md`, with a message such as `docs: add AGENTS.md`.

### Your turn

1. **New chat.** Ask for the same function as in step 1 of the demo, now that there's an `AGENTS.md`:

   ```text
   Add a function to `src/rainfall/stats.py` that returns the longest run of consecutive dry days (0 mm).
   ```

2. Check it against **What to look for** again. What's different from the first attempt? Then **discard** the changes.

## Part 2: Slash commands and skills

A skill is a folder containing a `SKILL.md` file: a name, a description and instructions, in the open [Agent Skills](https://agentskills.io/specification) format. Copilot reads skills from `.github/skills/`.

You can run a skill yourself by typing `/` and its name. The agent can also load it by itself: it compares your request with each skill's description, so the description should say what the skill is for and when to use it.

### Demo: a slash command

1. Create `.github/skills/release/SKILL.md`, and commit it:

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

2. **New chat.** Type:

   ```text
   /release 0.4.0
   ```

3. Review the changes it makes, then **discard** them.

### Your turn: a skill the agent picks up

1. Create `.github/skills/add-statistic/SKILL.md`, a checklist taken from `CONTRIBUTING.md`, and commit it:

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

2. **New chat.** Without mentioning the skill, ask:

   ```text
   Add a function `max_total_rain` that returns the highest total rainfall over any run of a given number of consecutive days.
   ```

3. Check whether it read your `SKILL.md` (the chat lists the files it reads), and whether the result follows the checklist.

4. If you have time, **discard** the changes, change the description to something vague, such as `Rainfall helpers.`, and try the same request in a new chat.

## Part 3: Hooks

A hook runs a command at a fixed point in every agent session. Copilot reads hooks from `.github/hooks/`, in VS Code, the Copilot CLI and the cloud agent. Hooks are in preview in VS Code.

### Demo

1. Create `.github/hooks/tests.json`, and commit it. It runs the tests every time the agent finishes. If any fail, the output is saved to `failing-tests.txt`; if they all pass, the file is deleted:

   ```json
   {
     "version": 1,
     "hooks": {
       "agentStop": [
         {
           "type": "command",
           "bash": "python -m pytest -q > failing-tests.txt 2>&1 && rm -f failing-tests.txt || true",
           "timeoutSec": 120
         }
       ]
     }
   }
   ```

2. **New chat.** Ask:

   ```text
   Write a test for `moving_average` that checks the last window is included. Don't change `src/rainfall/stats.py`.
   ```

   When the agent finishes, `failing-tests.txt` appears: the new test fails. The existing test passed all along, because it only checks that the result isn't empty.

3. In the same chat, ask:

   ```text
   Fix `moving_average` so the new test passes.
   ```

   When it finishes, `failing-tests.txt` is gone: every test passes.

### Your turn

The docstring for `total_rain` says its date range is inclusive.

1. If you haven't already, create and commit `.github/hooks/tests.json` as in step 1 of the demo.

2. **New chat.** Ask:

   ```text
   Write a test for `total_rain` based only on its docstring. Don't change `src/rainfall/stats.py`.
   ```

   When the agent finishes, `failing-tests.txt` should appear, showing the new test failing.

3. In the same chat, ask:

   ```text
   Fix `total_rain` so the new test passes.
   ```

   Then check that `failing-tests.txt` is gone.

## Part 4: MCP

An MCP server gives the agent tools that reach outside your workspace. GitHub's MCP server lets it read and write issues, pull requests and other things on GitHub, acting as you. The repository has some open issues from users.

If your Copilot licence comes through your institution (Copilot Business or Enterprise), its administrators may have switched MCP off. If the server won't start, follow on the shared screen.

### Demo

1. Create `.vscode/mcp.json`:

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

2. Start the server with the **Start** action that VS Code shows above it in `.vscode/mcp.json`, and sign in to GitHub when asked.

3. Open **Configure Tools** in the chat input and look at the GitHub tools. Some of them create issues, comment and merge pull requests.

4. The agent only needs to read issues, so change the `url` line to the read-only issues tools:

   ```json
   "url": "https://api.githubcopilot.com/mcp/x/issues/readonly"
   ```

5. Restart the server and check the tool list again.

6. **New chat.** Ask:

   ```text
   What open issues are there on this repository?
   ```

### Your turn

1. If you haven't already, create `.vscode/mcp.json` with the read-only URL, then start the server and sign in:

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/x/issues/readonly"
       }
     }
   }
   ```

2. **New chat.** Ask:

   ```text
   Read the open issue about `mean` and reproduce the problem.
   ```

3. In the same chat, ask for a failing test, check that `failing-tests.txt` appears, then ask for the fix:

   ```text
   Write a test that fails because of this bug. Don't change `src/rainfall/stats.py`.
   ```

   ```text
   Fix `mean` so the new test passes.
   ```

4. In the same chat, ask for a reply. You decide what, if anything, gets posted.

   ```text
   Draft a reply to the issue. Don't post it.
   ```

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

1. In the Source Control view, stage your `mean` fix from Part 4 and its test.

2. Commit it with a message like this:

   ```text
   fix: raise EmptyRecordsError from mean for an empty list

   Fixes #2.

   Assisted-by: GitHub Copilot
   ```
