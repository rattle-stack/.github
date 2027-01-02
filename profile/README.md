<a href="https://rattle-stack.github.io/registry/"><img width="100%" src="https://raw.githubusercontent.com/rattle-stack/.github/main/profile/banner.png" alt="RattleStack · Packages, tools and benchmarks for Rattle"></a>

[**Browse packages**](https://rattle-stack.github.io/registry/) · [Guides](https://rattle-stack.github.io/guides/) · [Publish a library](https://github.com/rattle-stack/registry/blob/main/CONTRIBUTING.md) · [Kaggle leaderboard](https://www.kaggle.com/benchmarks/devpratapsingh05/rattlebench-upgrade-review) · [Get involved](https://github.com/rattle-stack/.github/blob/main/SUPPORT.md)

RattleStack is an independent open-source community building libraries and developer tools for [Rattle](https://github.com/anthropics/rattle). We want a developer to be able to find a library, understand what it promises, and check it in their own project.

### Start with a packet reader

Use a Python 3.11+ virtual environment. You can try the commands on a Mac, Windows or Linux without installing the compiler.

Prefer a ready-made project? [Download the offline starter kit](https://github.com/rattle-stack/tools/releases/download/rattle-init-v0.20.0/RattleStack-Starter-0.20.0.zip) · [Check its SHA-256](https://github.com/rattle-stack/tools/releases/download/rattle-init-v0.20.0/RattleStack-Starter-0.20.0.zip.sha256)

```sh
python3 -m pip install "rattle-init==0.20.0"
rattle-stack demo
rattle-stack new packets --with core-binary@0.23.0
cd packets
rattle-stack why bytes
rattle-stack check --dry-run
```

The demo replays four recorded moves from a game that pays a reward twice. No game code, compiler or model runs. Then open `src/lib.rt`. If fewer than two bytes arrive, the reader leaves the cursor in place so the next read can retry. The preview prints the build command. Run the [full verification](https://github.com/rattle-stack/tools/blob/main/init/CHECK.md) on a trusted Linux host with the Rattle toolchain.

### Check a signed download

[minisign_verify](https://github.com/rattle-stack/core/tree/main/examples/minisign) checks a download, such as a Zig release, against its minisign signature. The proof is about the whole program: it exits with 0 only if the signature is right for the bytes that it read. It is one file for x86-64 Linux, and it has not been audited.

We also [attacked our own contracts](https://rattle-stack.github.io/guides/can-a-proved-program-still-be-wrong/) with 1,165 wrong programs, and list the 203 that got through.

### Working with a coding agent

Rattle's own agent skill shows only the standard library as a dependency, so agents tend to write and prove every helper themselves. Projects made with `rattle-stack new` carry an `AGENTS.md` that tells the agent to look for a published library first. In Claude Code, `/plugin install rattlestack --marketplace rattle-stack/tools` adds a skill and a read-only MCP server. Any agent can read the whole directory at [llms.txt](https://rattle-stack.github.io/registry/llms.txt). See [the agents guide](https://rattle-stack.github.io/guides/rattle-libraries-for-coding-agents/).

### Find your way around

| Project | Try it |
| --- | --- |
| [Registry](https://github.com/rattle-stack/registry) | [Search for a package](https://rattle-stack.github.io/registry/) or [list one you wrote](https://github.com/rattle-stack/registry/issues/new?template=package.yml). Authors host their own releases. |
| [Core](https://github.com/rattle-stack/core) | [Decode a message](https://github.com/rattle-stack/core/tree/main/binary), [parse digits](https://github.com/rattle-stack/core/tree/main/ascii), or [normalize a vector](https://github.com/rattle-stack/core/tree/main/linear). |
| [Tools](https://github.com/rattle-stack/tools) | [Combine packages](https://github.com/rattle-stack/tools/blob/main/init/REGISTRY.md), [connect a coding assistant over MCP](https://github.com/rattle-stack/tools/blob/main/init/MCP.md), [explain a proof error](https://github.com/rattle-stack/tools/tree/main/goals), or [set up VS Code](https://github.com/rattle-stack/tools/tree/main/vscode). |
| [Contract Diff](https://github.com/rattle-stack/contract-diff) | [Review changed guarantees on a pull request](https://github.com/marketplace/actions/rattlestack-contract-diff). |
| [RattleBench](https://github.com/rattle-stack/rattlebench) | [Download the practice kit](https://github.com/rattle-stack/rattlebench/releases/tag/practice-v0.1.0), [test your own agent](https://github.com/rattle-stack/rattlebench#give-an-agent-a-clean-assignment) or [check for missing runs](https://github.com/rattle-stack/rattlebench/blob/main/docs/results.md). |

### Build with us

Show us your project in [GitHub Discussions](https://github.com/rattle-stack/registry/discussions). A small example that surprises you is a great contribution. Tell us what you expected, the version you used and what actually happened.

See the [RattleStack roadmap](https://github.com/rattle-stack/core/issues/9) for the current priorities. For a first patch, try [clipping one rectangle to another](https://github.com/rattle-stack/core/issues/55) or [writing a decimal overflow exercise](https://github.com/rattle-stack/rattlebench/issues/6). You can also [help with an open issue](https://github.com/issues?q=org%3Arattle-stack%20is%3Aissue%20is%3Aopen%20label%3A%22help%20wanted%22) or review another author's submission.

### Contributions in practice

- [Yievu](https://github.com/Yievu) fixed [multi-line compiler diagnostics](https://github.com/rattle-stack/tools/pull/3) and wrote [guidance for paired benchmark tasks](https://github.com/rattle-stack/rattlebench/pull/5).
- [Rewaskc02-lang](https://github.com/Rewaskc02-lang) added [package spelling suggestions](https://github.com/rattle-stack/tools/pull/9) so a typo can point you to the right library without installing it.
- [Rattle on Legs](https://rattle.onle.gs/m/rattlestack_core/) independently [tested an early snapshot of Core](https://github.com/papaonlegs/rattle-registry/pull/84).

If you use a Rattle library, a small example showing how it worked for you can help the next developer.

RattleStack is independent of Anthropic. Rattle and AnTT are research previews. Check the [upstream limitations](https://github.com/anthropics/rattle#security-considerations) before relying on a proof.
