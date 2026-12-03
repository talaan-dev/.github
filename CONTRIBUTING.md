# Contributing to Talaan

Thank you for helping. This guide covers every repository in the
[talaan-dev](https://github.com/talaan-dev) organization; a repository's own README may add to it.

- **Questions and ideas:** [Discussions](https://github.com/talaan-dev/talaan/discussions).
- **Bugs and feature requests:** an issue in the repository concerned, or in
  [talaan](https://github.com/talaan-dev/talaan/issues) if you're not sure.
- **Security problems:** never in public. See the [security policy](SECURITY.md).
- Everyone taking part follows the [code of conduct](CODE_OF_CONDUCT.md).

## Before you start

For anything bigger than a small fix, open an issue or a discussion first, so we can agree on the
approach before you spend time on it. The documentation's
[Where we are now](https://talaan-dev.github.io/docs/about/where-we-are.html) page lists the known
issues and what's planned.

## Build and test

Talaan is a set of repositories linked through crates.io. Each one checks itself in CI; run the same
commands locally before opening a pull request.

| Repository | Before you push |
|---|---|
| Rust crates (`talaan-core`, `talaan-ldap`, …) | `cargo fmt --check`, `cargo clippy --locked --all-targets -- -D warnings`, `cargo test --locked` |
| `talaan` (the server) | the same, plus each module on its own: `cargo clippy --locked --no-default-features --features <module> -- -D warnings` (CI loops over every module) |
| `talaan-web-tailwind` | `npm ci --ignore-scripts`, `npm run lint`, `npm test`, `npm run e2e` |
| `helm-charts` | `helm lint charts/talaan` and `helm template t charts/talaan`; CI also runs the scripts in `ci/` (config, NOTES, `--reuse-values` and promtool checks) and the chart's refusals |
| `docs` | `python3 -I ci/check-links.py src`, `python3 -I ci/check-versions.py`, `python3 -I ci/commands.py --check`, then `mdbook build` |
| `talaan-e2e` | the Rust checks above; its README explains the end-to-end and load tests |

**Working on a crate and the server together:** clone the repositories side by side and point Cargo
at your local copies with a `[patch]` section in a `.cargo/config.toml` in their parent directory,
outside every repository. Never commit a `Cargo.lock` written while that patch is active: it records
the local paths.

## Pull requests

- **One change per pull request,** with a description of what it changes and why, and how you
  tested it.
- **Tests:** new behaviour comes with a test; a bug fix with one that fails before the fix.
- **CHANGELOG:** add a line under `[Unreleased]` for anything a user would notice. Say what changes
  for them, not how the code changed.
- **Docs:** if users need to know, update the README or the documentation
  ([talaan-dev/docs](https://github.com/talaan-dev/docs)) in the same change or a linked one.
- **Review:** every pull request is reviewed by a maintainer other than its author, and CHANGELOG,
  README and documentation changes get a documentation review. Pull requests merge only with all
  checks green.
- **Releases:** documentation for a release is merged before the release is tagged.

## Licence and commits

Talaan is licensed under [Apache-2.0](https://github.com/talaan-dev/talaan/blob/main/LICENSE). By
contributing, you agree that your contribution is licensed under the same terms (section 5 of the
licence). A `Signed-off-by` line isn't required.

Commits carry the email address in your Git configuration, and it becomes public. If you'd rather
keep yours private, use the no-reply address GitHub gives you (Settings → Emails).
