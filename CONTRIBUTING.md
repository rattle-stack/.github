# Your first RattleStack contribution

Choose the change closest to a problem you have actually seen.

The [public roadmap](https://github.com/rattle-stack/core/issues/9) shows what people are building. Read the [community guidelines](CODE_OF_CONDUCT.md) and check the issue for an existing patch before you start.

- **A library is missing.** Tell us what a caller needs to do and which input is hard to get right. [Suggest a library](https://github.com/rattle-stack/core/issues/new/choose).
- **A command was confusing.** Paste the command, the shortest useful output and what you expected. [Improve the tools](https://github.com/rattle-stack/tools/issues/new/choose).
- **An answer passed when it should fail.** Give a small public counterexample with a clear expected result. [Improve a benchmark](https://github.com/rattle-stack/rattlebench/issues/new/choose).
- **You have a package.** Keep it in your own repository and [submit the version you want listed](https://github.com/rattle-stack/registry/blob/main/CONTRIBUTING.md).

New to the language? Running a documented example and reporting the first unclear step is useful. Include your operating system, versions and what you already tried. Keep customer data, secrets, archived conversations and private benchmark inputs out of issues and patches.

## Reviewing a change

A useful review describes what happens when a real caller uses the change. Identify the input, compare the result to the stated contract and describe the smallest change needed. If you cannot run the compiler, say which parts you checked instead.

Use the contribution guide in each repository for its tests. Give credit for borrowed code, test cases and ideas, and keep required license and attribution notices with the work. Discuss corrections in the original issue so future readers can follow the decision.
