# Contributing to Neul Labs projects

Thanks for your interest. This guide applies to every repository in the [neul-labs](https://github.com/neul-labs) organization that does not have its own CONTRIBUTING.md. If a repository has its own, that one takes precedence.

## Pick an issue

All open work is on the public roadmap board: **https://github.com/orgs/neul-labs/projects/1**

Each item has a **Priority** (P0 is most urgent, P2 least) and a **Size**:

- **S**: under two hours
- **M**: about a day
- **L**: several days

Labels tell you how ready an issue is for outside help:

| label | meaning |
|---|---|
| `good first issue` | Small and self-contained. A good way to learn a codebase. |
| `help wanted` | The maintainers would welcome a contribution. |
| `agent-ready` | The issue names the files involved and has clear "Done when" criteria, so a coding agent (or a person who likes a precise brief) can pick it up. |

Every issue also carries one `track: …` label, so you can follow a kind of work across repositories. Each track has a thread in Discussions with live links to its open tickets and hand-picked starter, next and stretch picks; start from [Pick a track](https://github.com/orgs/neul-labs/discussions/16).

| track | repositories |
|---|---|
| [`track: agent-frameworks`](https://github.com/orgs/neul-labs/discussions/9) | fast-langgraph, fast-litellm, fast-crewai, fastagentic |
| [`track: rust-performance`](https://github.com/orgs/neul-labs/discussions/10) | PyO3 extensions and Rust hot paths in the fast-* accelerators |
| [`track: developer-tools`](https://github.com/orgs/neul-labs/discussions/11) | stout, rpytest, rjest, gity, recurl, rewget, rninja |
| [`track: workflow-automation`](https://github.com/orgs/neul-labs/discussions/12) | m9m |
| [`track: agent-infra`](https://github.com/orgs/neul-labs/discussions/13) | ormai, memorg, mcp-pay, stratafs, fastworker |
| [`track: ml-training`](https://github.com/orgs/neul-labs/discussions/14) | fast-axolotl |
| [`track: docs-and-content`](https://github.com/orgs/neul-labs/discussions/15) | docs and examples everywhere, and the awesome lists |

Some issues are deliberately left without these labels. They usually need a decision from the maintainers or access to release credentials.

Before you start:

1. **Comment on the issue to claim it** ("I'd like to take this"), so nobody duplicates the work. Hold one claim at a time. A claim with no activity for 7 days is released, so someone else can pick it up.
2. If the issue is unclear, or you want to take a different approach, ask in the issue first.
3. For larger changes or new features, open a discussion in the repository's **Ideas** category before writing code.

## Make the change

1. Fork the repository and create a branch from `main`, for example `fix/123-short-description`.
2. Read the repository's `AGENTS.md` (or `CLAUDE.md`). It lists the build, test, lint and format commands, the project layout, and anything you should not touch.
3. Keep the change focused on one issue. Separate refactors from behaviour changes.
4. Add or update tests for any behaviour change.
5. Run the same checks CI runs before you push. These are in `.github/workflows/` and summarised in `AGENTS.md`. For most repositories:
   - Rust: `cargo fmt --all -- --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test`
   - Python: the repository's lint and format commands (usually `ruff`) and `pytest`
   - Go: `gofmt`, `go vet ./...`, `go test ./...`
   - TypeScript: the `lint` and `test` scripts in `package.json`

## Open a pull request

- Link the issue in the description (`Fixes #123`).
- Say what you changed, why, and how you tested it.
- Update docs when behaviour changes.
- Small PRs are reviewed faster than large ones.
- Do not edit benchmark figures or performance claims without a reproducible benchmark to back them.

Every pull request gets a review from the maintainer. Contributors are credited in release notes and on the contributor wall on the [neul-labs profile](https://github.com/neul-labs).

### Agent-assisted contributions

Pull requests written with the help of a coding agent are welcome. You are responsible for the change: read it, understand it, run the tests, and be ready to answer review questions about it. Mention in the PR that an agent helped.

## Get hired for your work here

Once a pull request of yours has merged in a public neul-labs repository, you can add a page to [neul-labs/talent](https://github.com/neul-labs/talent): a directory of people who have shipped neul-labs work, each linked to their merged pull requests. See its [JOINING.md](https://github.com/neul-labs/talent/blob/main/JOINING.md). A page there is separate from team membership below.

## Mentorship

If you'd like ongoing guidance while you contribute, see the [Open Source Mentorship Programme](https://github.com/orgs/neul-labs/discussions/1).

## Becoming a member

Contributors with **at least four merged pull requests** are invited to join the organisation's **Contributors** team. (The first three outside members of the team were invited earlier, at the maintainers' discretion; from then on, four merged pull requests is the bar.) Access is per repository: members get triage access on the repositories where they have had pull requests merged, so they can label and close issues, request reviews and help steer pull requests there. When your first pull request is merged in another repository, you are added to that repository too. Membership is a thank-you, not an obligation, and you can leave at any time. Once you accept, you can choose to show your membership publicly on the organisation page.

## Security issues

Please do **not** report security vulnerabilities in public issues or discussions. Use private vulnerability reporting instead: open the repository's **Security** tab and choose **Report a vulnerability**. Only the maintainers can see the report, and we will work with you on a fix and a coordinated disclosure.

## Questions

Ask in the repository's **Q&A** discussions, or in the [organization Q&A](https://github.com/orgs/neul-labs/discussions/categories/q-a) for anything that spans projects.

## Code of conduct

Everyone taking part is expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## License

By contributing, you agree that your contributions are licensed under the license of the repository you are contributing to.
