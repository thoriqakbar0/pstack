# pstack

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-support-yellow?logo=buy-me-a-coffee&logoColor=white)](https://buymeacoffee.com/codenyer)

If you’ve ever had to remind a coding agent to reproduce a bug before trying to fix it, you’ve already got the beginnings of a playbook. With `poteto-mode` you describe the bug and the agent has instructions for getting it to fail, investigating it and checking the same case after the fix.

This is a port of Lauren Tan’s [pstack](https://github.com/cursor/plugins/tree/main/pstack) for Cursor. You can use it with Claude Code, Codex, Pi, GitHub Copilot, Muse and other agent harnesses. To see where this port deliberately differs from upstream, have a look at [`tools/forks.json`](tools/forks.json).

For a race that’s particularly hard to reproduce, try `/create-formal-verification-skill`. It picks a property to check and leaves a skill in the project so the next agent can run the check again. The separate [agent-formal-verify](https://github.com/michael-denyer/agent-formal-verify) plugin goes into more detail on TLA+, Lean and Kani for Rust.

## Built for Claude Code

There are two places you could translate the Cursor names. In [the upstream Claude Code install](https://github.com/cursor/plugins/tree/c742dd6/harness/pstack/claude-code) the agent does it as it goes along. Here it’s done once, before installation. A SessionStart hook takes care of pointing the agent at `poteto-mode`.

## Install

<details>
<summary><strong>Claude Code</strong></summary>

Run in Claude Code 2.1.292 or later:

```text
/plugin marketplace add thoriqakbar0/pstack
/plugin install pstack@pstack-remix
```

Claude Code leaves auto-update off for third-party marketplaces, so pstack stays on the version you installed. To turn it on, run `/plugin`, open the **Marketplaces** tab, select `pstack-remix`, and choose **Enable auto-update**. To update once by hand, run `claude plugin update pstack@pstack-remix`.

</details>

<a id="codex"></a>
<details>
<summary><strong>Codex</strong></summary>

Run in your terminal:

```shell
codex plugin marketplace add thoriqakbar0/pstack
codex plugin add pstack@pstack-remix
```

</details>

<details>
<summary><strong>Pi</strong></summary>

Run in your terminal:

```shell
pi install git:github.com/thoriqakbar0/pstack
```

The package loads the skills and the pstack Pi extension, which adds the subagent, question, and wake-up tools the skills use, plus `/loop` and the routing instruction. Invoke a skill with `/skill:<name>`.

</details>

<details>
<summary><strong>GitHub Copilot</strong></summary>

Run in your terminal:

```shell
copilot plugin marketplace add thoriqakbar0/pstack
copilot plugin install pstack@pstack-remix
```

This installs pstack for the Copilot CLI and the GitHub Copilot app, which share `~/.copilot`. Start a new session afterwards. Copilot ships no default pstack models, so the first skill that needs one runs `setup-pstack` to pick from the models your account lists, and later sessions reuse that choice.

We’ve tried this with Copilot CLI 1.0.87 through 1.0.92. On those versions you should get our routing instructions as well as the startup context from your other plugins. If a later CLI only keeps one, ask `setup-pstack` for a [standing instruction](plugins/pstack/skills/setup-pstack/copilot.md#wire-it-in) to put in `~/.copilot/copilot-instructions.md`.

One oddity on 1.0.92 is worth knowing about. Try the same request interactively if you get “Skill not found” with `copilot -p`. Once the CLI has cached its assignment for the computer-use experiment, the list of plugin skills in a `-p` session comes back empty. The hooks and agents still work.

</details>

<details>
<summary><strong>Muse</strong></summary>

Run in your terminal:

```shell
git clone https://github.com/thoriqakbar0/pstack
cd pstack
muse plugins install ./plugins/pstack
muse plugins approve pstack
```

The first command installs the native Muse plugin bundle. The second approves its `SessionStart` hook and agent definitions, which Muse runs only after approval. Start a new session afterwards. Invoke a skill with `/<name>` (for example `/poteto-mode`), which Muse lists for each user-invocable skill.

</details>

<a id="other-harnesses"></a>
<details>
<summary><strong>Other harnesses</strong></summary>

OpenCode (the CLI and the desktop app), Gemini CLI, Prime Agent, and skills-only Codex installs read skills from `~/.agents/skills/`. Run in your terminal:

```shell
git clone https://github.com/thoriqakbar0/pstack
cd pstack
mkdir -p ~/.agents/skills
for s in plugins/pstack/skills/*/; do
  target=~/.agents/skills/"$(basename "$s")"
  test -e "$target" || test -L "$target" || ln -s "$(pwd)/$s" "$target"
done
```

I’d hang on to the clone. To update it, run `git pull` there and repeat the `for` loop. Otherwise you’ll miss any skills added since your last install. There’s no hook with this method. Ask for `poteto-mode` by name or put it in your harness instructions. For details or to undo the install, see [shared installation](docs/reference.md#shared-skills-installation).

</details>

### Configure

How does the agent know to use `poteto-mode`? On Claude Code, Codex, GitHub Copilot and Muse it gets a note from a hook at the start of a session. On Pi the extension does that job. In Codex you’ll first need to trust the hook in `/hooks`. In Muse run `muse plugins approve pstack`. There’s no startup hook for other harnesses.

Run `setup-pstack` to turn automatic routing on or off, change model defaults, or set a reasoning effort per role (`arena runners: opus @xhigh, fable @max`).

## Getting started

```text
Use poteto-mode to fix the search filter resetting when I change pages.
```

What I’d like to see in this case is what happened on page two, both before and after the fix. The bug playbook asks the agent to reproduce the failure, investigate it with `how` and `why`, delegate the change and try the same case again. If the fix crosses a function boundary, `architect` gets a look in before implementation.

[Other playbooks](plugins/pstack/skills/poteto-mode/SKILL.md#playbooks) cover planning, features, refactoring, performance issues, investigations, prototypes, PR maintenance, shipping, and longer projects.

![poteto-mode on Claude Code, Codex, and Pi turns a request into verified work. Choose a playbook, plan and delegate with architect, arena, or swarm, then review and verify with interrogate, tests, and measurements. Project playbooks customize the workflow, and setup-pstack configures the model and reasoning effort per role. Supporting skills include how, why, and unslop.](assets/pstack-overview.png)

## Details

- [Skills and slash commands](docs/reference.md#slash-commands)
- [Runtime setup](docs/reference.md#runtime-support)
- [Models and dependencies](docs/reference.md#configuration-and-dependencies)
- [Maintenance and port scope](docs/reference.md#maintenance)

## Data handling

pstack has no server or telemetry. Anything its skills ask your agent to read, including session transcripts, goes to your model provider. Scripts run locally, and PR tools use your GitHub CLI login.

## Contributing

Thanks for helping make this port better. Bug reports, documentation fixes, and runtime improvements are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for the checks and where your change belongs. Report vulnerabilities privately as described in [SECURITY.md](SECURITY.md).

To support maintenance of this port, [buy the maintainer a coffee](https://buymeacoffee.com/codenyer).

## License

This port, including its modifications and additions, is also [MIT-licensed](LICENSE), © 2026 Michael Denyer. Original pstack © 2026 Lauren Tan; imported cursor-team-kit and thermos skills © 2026 Cursor. See [LICENSE-cursor-team-kit](LICENSE-cursor-team-kit), [LICENSE-thermos](LICENSE-thermos), and [NOTICE.md](NOTICE.md).
