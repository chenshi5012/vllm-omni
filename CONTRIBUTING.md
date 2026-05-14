# Contributing to vLLM-Omni

Thank you for your interest in contributing to vLLM-Omni. The canonical and more detailed contribution guide is available in the [vLLM-Omni documentation](https://vllm-omni.readthedocs.io/en/latest/contributing/). This page is a GitHub-facing quick reference for contributors who are opening issues or pull requests directly from the repository.

## Before You Start

Please search the existing issues and pull requests before opening a new one. If you are reporting a bug, proposing a feature, adding a model, or discussing performance, choose the closest issue template from `.github/ISSUE_TEMPLATE/` and include the requested environment, reproduction, and expected behavior details.

For implementation guidance, the in-tree contribution documents are often the fastest place to start:

| Topic | Where to Look |
|---|---|
| General setup, linting, DCO, PR titles, and review process | [`docs/contributing/README.md`](docs/contributing/README.md) |
| Documentation authoring and preview workflow | [`docs/contributing/DOCS_GUIDE.md`](docs/contributing/DOCS_GUIDE.md) |
| Test levels, test markers, and CI expectations | [`docs/contributing/ci/test_guide.md`](docs/contributing/ci/test_guide.md) |
| CI failure triage | [`docs/contributing/ci/failures.md`](docs/contributing/ci/failures.md) |
| Adding diffusion, omni-modality, or TTS models | [`docs/contributing/model/README.md`](docs/contributing/model/README.md) |
| Profiling guidance | [`docs/contributing/profiling.md`](docs/contributing/profiling.md) |

## Development Environment

vLLM-Omni uses `uv` as its Python environment manager. The project recommends Python 3.12 for development, while remaining compatible with Python 3.10 to 3.12. A typical setup starts with:

```bash
uv venv --python 3.12 --seed
source .venv/bin/activate
```

For linting, install and enable the pre-commit hooks:

```bash
uv pip install pre-commit
pre-commit install
```

You can also run the hooks manually before pushing changes:

```bash
pre-commit run --show-diff-on-failure --color=always --all-files
```

## Documentation Changes

Documentation sources live in the repository and are built with MkDocs. To preview documentation locally, install the documentation extras and start a local server from the repository root:

```bash
uv pip install -e ".[docs]"
API_AUTONAV_EXCLUDE=vllm_omni mkdocs serve
```

If you update generated documentation, follow the related instructions in [`docs/contributing/DOCS_GUIDE.md`](docs/contributing/DOCS_GUIDE.md) and include the relevant preview or build result in your pull request.

## Pull Request Checklist

Before opening a pull request, please make sure the following items are covered:

1. Use a clear PR title with the appropriate prefix, such as `[Doc]`, `[Bugfix]`, `[Model]`, `[CI/Build]`, `[Frontend]`, `[Kernel]`, `[Core]`, `[Hardware][Vendor]`, or `[Misc]`.
2. Include a `Signed-off-by:` line in commits to acknowledge the [Developer Certificate of Origin](https://developercertificate.org/). You can do this automatically with `git commit -s`.
3. Fill in the pull request template, especially the **Purpose**, **Test Plan**, and **Test Result** sections.
4. Keep changes focused. Major design or architecture changes should first be discussed in an RFC issue.
5. Run the relevant local checks when possible. If a documentation-only change does not require runtime tests, state that explicitly in the PR test plan.

## Review Expectations

After a pull request is submitted, a reviewer will be assigned based on expertise and availability. The project aims to provide regular review updates, and contributors are encouraged to respond to requested changes or ask clarifying questions when review comments are unclear.

Thank you for helping improve vLLM-Omni.
