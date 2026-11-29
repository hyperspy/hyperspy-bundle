# Repository Guidelines

## Project Structure

HyperSpy-bundle builds conda installers for Linux, macOS and Windows, and a portable WinPython bundle for Windows. `conda_distribution/` holds the constructor recipe and install scripts; `requirement_portable_distribution.txt` lists portable dependencies. Root Python scripts support releases; `docs/` contains Sphinx sources and assets; `.github/workflows/` defines CI.

## Build and Documentation

- `conda env create -f conda_environment.yml`, then `conda activate hyperspy-bundle`: set up build and documentation tools.
- `constructor -v conda_distribution`: build a local installer; `VERSION` and `BLAS_IMPL` select its version and BLAS implementation.
- `python parse_list_libraries.py`: regenerate the platform-specific `docs/specs.rst`.
- `sphinx-build -M html docs docs/_build`: build docs; replace `html` with `linkcheck` to check links.

## Testing and Style

There is no local test suite or defined coverage threshold. In an installed bundle with the CI test dependencies, run `pytest --pyargs hyperspy` or `pytest --pyargs rsciio`. Consult `.github/workflows/release.yml` for the platform matrix, exclusions, cached data and headless setup; report validation limitations.

Use four-space Python indentation and `snake_case` names; follow HyperSpy's Ruff style and existing YAML, batch and shell conventions. No linter or formatter is configured here.

## Commits and Pull Requests

Use concise imperative subjects, such as `Update HyperSpy ecosystem packages`. Explain motivation, platforms and validation; link relevant issues and include screenshots for visible changes. Update documentation as needed; follow `RELEASING_GUIDE.md` for releases.

<!-- MANUAL: Any manually added notes below this line are preserved on regeneration -->

The shared hook, compliance workflow and policy updater use `main`. Install the hooks with `pre-commit install --install-hooks`. Pre-commit caches this moving ref; see the [shared setup guide](https://github.com/hyperspy/.github#1-add-the-pre-commit-hooks) to refresh it. Without a PR template, disclose AI assistance in the PR description.

<!-- hyperspy-ai-policy:begin -->
## HyperSpy AI policy (ecosystem contract)

Canonical source: https://github.com/hyperspy/.github/blob/main/AI-POLICY.md - do not reword
this block; the `check-agents-policy` CI script keeps it synchronized.

- Non-trivial AI-assisted changes need an accepted proposal in
  https://github.com/hyperspy/hyperspy-proposals BEFORE the implementation PR is reviewed.
  Trivial changes: PR review suffices.
- Every AI-assisted commit carries the trailer `Assisted-by: <tool>:<model>`
  (example: `Assisted-by: OpenCode:deepseek-4.0-pro`). Attribute the tool you interact with,
  not a wrapper.
- NEVER add `Co-authored-by:` trailers for AI tools; they are reserved for human co-authors.
  The `check-ai-co-author` commit-msg hook and the `compliance / ai-trailers` CI check reject
  them.
- Disable your tool's automatic co-author injection before committing: Claude Code
  `"includeCoAuthoredBy": false`; GitHub Copilot `github.copilot.chat.commitMessageGeneration`
  off; Cursor commit attribution off; OpenCode / oh-my-openagent: check skill and plugin configs.
- Run `pre-commit install` (installs the commit-msg stage) before your first commit; CI
  re-checks every PR commit regardless.
- Declare AI assistance in the pull-request template and link the accepted proposal when one
  is required.
<!-- hyperspy-ai-policy:end -->
