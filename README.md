# pstack

pstack gives your coding agent a set of steps to follow when it fixes bugs, builds features, or reviews code.

For example, ask `poteto-mode` to fix a search filter that resets on page two. Its bug-fix playbook tells the agent to reproduce the problem, find the cause, and try the same steps after the fix.

This is Thoriq’s remix of [Michael Denyer’s port](https://github.com/michael-denyer/pstack-claude) of [Lauren Tan’s pstack for Cursor](https://github.com/cursor/plugins/tree/main/pstack).

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-support-yellow?logo=buy-me-a-coffee&logoColor=white)](https://buymeacoffee.com/codenyer)

## Install

Choose your app below. If you already have pstack, [try the search filter example](#getting-started).

This repository calls its [marketplace](.agents/plugins/marketplace.json) `pstack-remix`. If you use another port, check which copy is enabled before installing this one.

<a id="codex"></a>
<details open>
<summary><strong>Codex</strong></summary>

Run these commands in a terminal with the Codex CLI installed.

```shell
codex plugin marketplace add thoriqakbar0/pstack
codex plugin add pstack@pstack-remix
codex plugin list --marketplace pstack-remix
```

Check the first three columns. The version may differ.

```text
PLUGIN               STATUS              VERSION
pstack@pstack-remix  installed, enabled  0.9.111
```

Start a new Codex session. You can now ask for `pstack:poteto-mode` by name. For automatic routing, review the [session hook](plugins/pstack/hooks/codex-hooks.json) and trust it in `/hooks`.

</details>

<details>
<summary><strong>Claude Code</strong></summary>

In Claude Code 2.1.292 or later, run these two commands.

```text
/plugin marketplace add thoriqakbar0/pstack
/plugin install pstack@pstack-remix
```

In your terminal, run `claude plugin list`. Look for `pstack@pstack-remix` with the status `enabled`. Start a new session and use `/pstack:poteto-mode`.

Third-party marketplaces have automatic updates off by default. To update once, run `claude plugin update pstack@pstack-remix` in your terminal. To enable automatic updates, run `/plugin` in Claude Code, open **Marketplaces**, select **pstack-remix**, and choose **Enable auto-update**.

</details>

<details>
<summary><strong>Pi</strong></summary>

Run these commands in your terminal.

```shell
pi install git:github.com/thoriqakbar0/pstack
pi list
```

Look for `git:github.com/thoriqakbar0/pstack` under **User packages**. Start a new session and type `/skill:poteto-mode`. The Pi extension tells the agent when to use pstack. It also adds `/loop` and tools for starting subagents, asking questions, and waking up later.

</details>

<details>
<summary><strong>GitHub Copilot</strong></summary>

The Copilot CLI and the GitHub Copilot app share `~/.copilot`, so this installs the plugin for both. Run these commands in your terminal.

```shell
copilot plugin marketplace add thoriqakbar0/pstack
copilot plugin install pstack@pstack-remix
```

Start a new session. The first skill that needs a model runs `setup-pstack` to choose from the models your account lists. Later sessions reuse that choice.

The port has been tested with Copilot CLI 1.0.87 through 1.0.92. On 1.0.92, `copilot -p` can report “Skill not found” after the CLI caches its computer-use experiment assignment. Retry interactively. Hooks and agents still work.

If a later CLI keeps only one plugin’s startup instructions, ask `setup-pstack` for a [standing instruction](plugins/pstack/skills/setup-pstack/copilot.md#wire-it-in) to put in `~/.copilot/copilot-instructions.md`.

</details>

<details>
<summary><strong>Muse</strong></summary>

Run `muse plugins --help` first. If Muse says plugins are unavailable in your build, the commands below won’t work.

```shell
git clone https://github.com/thoriqakbar0/pstack
cd pstack
muse plugins install ./plugins/pstack
```

Review the plugin before you approve it. Approval lets Muse run the session hook and use the agent definitions.

```shell
muse plugins approve pstack
```

Start a new session and type `/poteto-mode`.

</details>

<a id="other-harnesses"></a>
<details>
<summary><strong>Other harnesses</strong></summary>

OpenCode, Gemini CLI, Prime Agent, and Codex can read skills from `~/.agents/skills/`. Use this method if you want the skills without a plugin or startup hook.

Clone the repository somewhere permanent. Moving it later breaks the links. These commands link each skill to its folder in the clone and skip any name that already exists.

```shell
git clone https://github.com/thoriqakbar0/pstack
cd pstack
mkdir -p ~/.agents/skills
for s in plugins/pstack/skills/*/; do
  target=~/.agents/skills/"$(basename "$s")"
  test -e "$target" || test -L "$target" || ln -s "$(pwd)/$s" "$target"
done
```

Ask for `poteto-mode` by name or add it to your agent instructions. To update, run `git pull --ff-only` in the clone and repeat the loop to pick up new skills. See [shared installation](docs/reference.md#shared-skills-installation) for how to remove the links.

</details>

## Getting started

Pick a bug you can reproduce in a project you’re comfortable letting the agent edit. The [bug-fix playbook](plugins/pstack/skills/poteto-mode/playbooks/bug-fix.md) includes a step to open a pull request. If you want the changes to stay local, say so in the request.

If your app loses a search filter on page two, try this request.

```text
Use poteto-mode to fix the search filter resetting when I change pages.
Select a filter, go to page two, and check which results appear.
Show me what happens before and after the fix. Keep the changes local.
```

Look for evidence from the same steps both times. Before the fix, page two shows unfiltered results. After the fix, the filter stays selected and the results still match it. If the agent can’t open the app, that check is still outstanding.

The playbook uses `how` and `why` to investigate the cause. If the fix crosses a function boundary, it calls `architect` before delegating the change. [Other playbooks](plugins/pstack/skills/poteto-mode/SKILL.md#playbooks) cover planning, features, refactoring, performance, investigations, prototypes, PR maintenance, shipping, and longer projects.

![How poteto-mode selects a playbook, plans a change, and checks the result in Claude Code, Codex, and Pi.](assets/pstack-overview.png)

### Configure

The session hook tells Claude Code, Codex, GitHub Copilot, and Muse when to use `poteto-mode`. Pi uses its extension. Run `setup-pstack` to change automatic routing, model defaults, or reasoning effort for a role.

## Built for Claude Code

[Cursor’s Claude Code installation](https://github.com/cursor/plugins/tree/c742dd6/harness/pstack/claude-code) asks the agent to translate Cursor tool names as it works. This port translates the names before installation. See [the list of deliberate changes](tools/forks.json) for where the port differs from upstream.

## Details

- [Skills and slash commands](docs/reference.md#slash-commands)
- [Runtime setup](docs/reference.md#runtime-support)
- [Models and dependencies](docs/reference.md#configuration-and-dependencies)
- [Maintenance and port scope](docs/reference.md#maintenance)

For a race that’s hard to reproduce, `create-formal-verification-skill` picks a property to check and leaves a reusable skill in the project. The separate [agent-formal-verify plugin](https://github.com/michael-denyer/agent-formal-verify) covers TLA+, Lean, and Kani for Rust.

## Data handling

pstack has no server or telemetry. Your agent can send what it reads, including session transcripts, to your model provider. Scripts run locally. Pull request tools use your GitHub CLI login.

## Contributing

Bug reports, documentation fixes, and runtime improvements are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for the checks and where your change belongs. Report vulnerabilities privately as described in [SECURITY.md](SECURITY.md).

To support maintenance of this port, [buy the maintainer a coffee](https://buymeacoffee.com/codenyer).

## License

The [MIT license](LICENSE) covers both the original pstack (© 2026 Lauren Tan) and this port (© 2026 Michael Denyer). The imported cursor-team-kit and thermos skills are © 2026 Cursor. See [LICENSE-cursor-team-kit](LICENSE-cursor-team-kit), [LICENSE-thermos](LICENSE-thermos), and [NOTICE.md](NOTICE.md).
