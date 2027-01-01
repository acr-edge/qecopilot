[![Watch the 90-second QECopilot demo — Write tests in YAML. Run them in a browser. The SauceDemo starter includes 33 tests across 9 suites.](https://repository-images.githubusercontent.com/1270483755/2f9abc4f-2858-4a20-a880-ffa79ae25957)](https://www.youtube.com/watch?v=Fylgad4mJSI)

# QECopilot · Browser testing with YAML

[![QECopilot on npm](https://img.shields.io/npm/v/@acr-edge/qecopilot)](https://www.npmjs.com/package/@acr-edge/qecopilot)
[![Monthly CLI downloads](https://img.shields.io/npm/dm/@acr-edge/qecopilot)](https://www.npmjs.com/package/@acr-edge/qecopilot)
[![Apache 2.0 license](https://img.shields.io/badge/license-Apache%202.0-blue)](LICENSE)

Describe a test in YAML, run it in a browser through [Playwright MCP](https://github.com/microsoft/playwright-mcp), and review the result in an HTML report with screenshots. You can run the model locally with Ollama.

[**▶ Watch the 90-second demo**](https://www.youtube.com/watch?v=Fylgad4mJSI) · [Website](https://qecopilot.com/) · [Quick start](#quick-start) · [SauceDemo starter](https://github.com/acr-edge/qecopilot-saucedemo) · [CLI reference](#cli-reference) · [Discussions](https://github.com/acr-edge/qecopilot/discussions)

[Watch checkout and sign-out](https://youtu.be/Fylgad4mJSI?t=45), [compare two runs of the template logout test](https://youtu.be/Fylgad4mJSI?t=62), or [inspect the HTML report](https://youtu.be/Fylgad4mJSI?t=72).

**Choose a starting point.** This repository is the public project template. The CLI runtime is distributed separately on [npm](https://www.npmjs.com/package/@acr-edge/qecopilot). Its source repository is private.

| Project | What you get | Use it when you want to… |
| --- | --- | --- |
| [This template](#quick-start) | 2 smoke tests and 3 actions | Learn the format and adapt it to your application |
| [SauceDemo starter](#try-the-full-saucedemo-starter) | 33 tests and 25 actions in 9 suites | Explore cart, inventory and checkout workflows |

## Quick start

Use **Node.js 22 or later**, npm and a browser. The default is Microsoft Edge. For Chrome, set `execution.browser` to `chrome` in [the project configuration](configs/ai-test-config.yml) before running the suite.

```bash
npm install -g @acr-edge/qecopilot
qecopilot init my-tests
cd my-tests
qecopilot validate
```

Validation should find 3 actions, 2 tests and 1 suite. `init` downloads the project from its GitHub release and creates `.env` from [`.env.example`](.env.example) using public demo accounts.

<details>
<summary>Already cloned this repository?</summary>

Install the CLI, skip `init` and work from the repository root. If you have no `.env` file yet, run `Copy-Item .env.example .env` in PowerShell or `cp .env.example .env` on macOS or Linux. Then run `qecopilot validate`. Keep real credentials out of Git.

</details>

**Choose a model.** If you already have a working QECopilot profile, skip this block. To use a local model, start [Ollama](https://ollama.com/) and run the following commands. `qe` is shorthand for `qecopilot`. The `use` command changes your active profile across projects.

```bash
qe ollama pull gemma4:e2b
qe ollama use gemma4:e2b
```

**Run the smoke suite** from the project directory.

```bash
qecopilot run suite smoke
```

Open `reports/latest/report.html` to review the results and screenshots. The first test checks that SauceDemo rejects a locked account. The second signs in, checks the Products page, opens the menu and signs out.

## Read a test

Here is [TC-002](testcases/authentication/TC-002.yml) from this template. Its two steps refer to reusable [login and logout actions](actions/common/auth.yml). The test names the user, and [the test data](testdata/users.yml) supplies the credentials.

```yaml
test_case:
  id: TC-002
  title: Standard user can view Products and sign out through the menu
  persona: standard_user
  steps:
    - Login as User
    - Logout
  expected:
    - The Products page is visible after login.
    - >-
      After logout the Username and Password fields and Login button are
      visible.
  feature: Authentication
  priority: high
  tags:
    - smoke
  test_data:
    user: users.standard_user
  step_params:
    Login as User:
      username: ${testdata.users.standard_user.username}
      password: ${testdata.users.standard_user.password}
```

Run `qecopilot run test TC-002` after the smoke suite to repeat just this flow. A fresh compiled plan lets QECopilot reuse the planned steps. The browser still performs the actions and checks the outcome.

## Try the full SauceDemo starter

From a parent directory, create a **separate project** for the [full example](https://github.com/acr-edge/qecopilot-saucedemo). You can reuse your model profile.

```bash
qecopilot init my-saucedemo-tests --starter saucedemo
cd my-saucedemo-tests
qecopilot validate
qecopilot run suite smoke
```

Test IDs belong to each project. In this larger starter, **TC-002** checks a locked account, **TC-003** tests menu logout and **TC-004** buys a backpack and signs out.

## Adapt the template

1. Set `BASE_URL` in your local `.env` and update [test data](testdata/) for your application. Keep separate project folders for different environments so their plans and evidence stay separate.
2. Define browser interactions in [actions](actions/) using [the action template](templates/actions.yml). Use the names of controls a user sees, such as **Open Menu** or **Logout**.
3. Copy [the test case template](templates/testcase.yml) into `testcases/<feature>/`. Give the case a unique ID and reference the actions by name. Describe what should be visible after the steps.
4. Add the ID to [a suite](suites/smoke.yml) and run `qecopilot validate`. Validation rebuilds [the action catalog](actions/action-catalog.yml) and checks references. Run the new case on its own before running the suite.

To start without the sample tests and suites, use `qecopilot init my-project --empty`.

## Ways to run

| Interface | How to use it |
| --- | --- |
| Terminal | Run `qecopilot run suite smoke` or a single test by ID. The CLI starts Playwright MCP. |
| Interactive terminal | Run `qecopilot` in the project directory, then try `list suites`, `list tests smoke` or `run suite smoke`. Use `help` for more commands. |
| Coding agent | Ask an agent with project access to read [AGENT.md](AGENT.md), run the smoke suite and summarize any failures. It can invoke the CLI or use its own [Playwright MCP connection](https://github.com/microsoft/playwright-mcp). |

## CLI reference

Run project commands from the directory containing [`configs/ai-test-config.yml`](configs/ai-test-config.yml). Use `qe --help` to see commands supported by your installed runtime.

| Command | Purpose |
| --- | --- |
| `qe validate` | Check project assets and variables before opening a browser |
| `qe run test <id>` | Run one case |
| `qe run suite <name>` | Run a named suite |
| `qe compile --suite smoke` | Prepare execution plans for the smoke suite |
| `qe compile status` | Check which saved plans are still fresh |
| `qe compile --tc TC-002 --force` | Rebuild one plan after changing a test or action |
| `qe runs --limit 5` | List recent runs |
| `qe report latest` | Locate the most recent report |
| `qe report show <run-id>` | Locate an earlier report |
| `qe llm status` | Check the configured model provider |
| `qe mcp status` | Check the browser adapter |

### Model profiles

For a provider other than Ollama, run `qe config profile add --help` to see provider-specific settings. The command requires both `--provider` and `--model`. Profiles are shared across projects in `~/.qecopilot/config.json`. Keep this file private.

| Command | Purpose |
| --- | --- |
| `qe config profile add <name> --provider <provider> --model <model>` | Define a profile with the required options |
| `qe config profile list` | List available profiles |
| `qe config profile use <name>` | Activate a profile |
| `qe config profile remove <name>` | Remove a profile |

## Configuration and results

| Location | What to look for |
| --- | --- |
| [Project configuration](configs/ai-test-config.yml) | Browser, headless mode, timeouts, default suite and reporting options |
| [QA environment](configs/qa.yml) | Environment settings and the base URL reference |
| [Knowledge files](knowledge/) | Application entities, workflows and observations from runs |
| `reports/latest/` | The latest HTML and JSON reports |
| `reports/history/<run-id>/` | Reports for a particular run |
| `runs/<run-id>/` | Execution logs, screenshots and evidence for troubleshooting |

## Community

[Introduce yourself](https://github.com/acr-edge/qecopilot/discussions/3), [ask a question](https://github.com/acr-edge/qecopilot/discussions/categories/q-a) or [suggest a feature](https://github.com/acr-edge/qecopilot/discussions/categories/ideas). We’d love to hear which browser workflow you tried first.

For a reproducible bug, [open an issue](https://github.com/acr-edge/qecopilot/issues/new/choose) with the CLI version, browser, test ID and steps to reproduce. Remove credentials and private data from logs and screenshots before sharing.

[Contributing](CONTRIBUTING.md) · [Changelog](CHANGELOG.md) · [Apache License 2.0](LICENSE)
