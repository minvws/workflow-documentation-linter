# Documentation Linter GitHub Workflow

This workflow runs the [DavidAnson Markdown linter](https://github.com/DavidAnson/markdownlint?tab=readme-ov-file#markdownlint)
when a pull request is created. The pipeline is designed to be as generic as possible, so it can be easily reused in any
project. This repository is part of the generic GitHub Actions pipeline collection that can be used in any project.

## Installation

### Requirements

- A `.markdownlint.json` configuration file in the root of the calling repository: the workflow checks out the
  repository and runs `markdownlint-cli2` with `config: .markdownlint.json`.

### Install

No installation is needed. Reference the workflow in a job:

```yml
uses: minvws/workflow-documentation-linter/.github/workflows/documentation-linter.yml@main
```

## Configuration

The workflow has no inputs. It lints all Markdown files matching `**/*.md` with
[markdownlint-cli2-action](https://github.com/DavidAnson/markdownlint-cli2-action), using the `.markdownlint.json`
configuration file of the repository.

## Usage

The documentation linter workflow is called from a workflow in a repository.
Here is a basic example of how you can integrate it in your project.

This workflow is executed automatically when a pull request is created or updated that includes changes to Markdown
files (`**.md`).

```yml
name: Documentation linter

on:
    pull_request:
        paths:
            - '**.md'

jobs:
    documentation-linter:
        uses: minvws/workflow-documentation-linter/.github/workflows/documentation-linter.yml@main
```

## Contributing

If you encounter any issues or have suggestions for improvements, please open an issue or submit a pull
request on the [GitHub repository](https://github.com/minvws/workflow-documentation-linter). For non-trivial changes, we recommend
opening an issue first so we can discuss your planned changes. This increases the chance that your pull
request will be accepted.

If you want to contribute a new pipeline, please check the reusable workflow guidelines in the
[GitHub documentation](https://docs.github.com/en/actions/using-workflows/reusing-workflows#creating-a-reusable-workflow).

## License

This repository is released under the EUPL-1.2 license. See [LICENSE](./LICENSE) for details.

This repository follows the [REUSE Specification](https://reuse.software/spec-3.3/).
See [REUSE.toml](./REUSE.toml) for details.

## Part of iCore

This package is part of the iCore project.
