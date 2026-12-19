# setuptools-git-metadata

[![PyPi](https://img.shields.io/pypi/v/setuptools-git-metadata.svg)](https://pypi.python.org/pypi/setuptools-git-metadata/)
[![PyPI - Status](https://img.shields.io/pypi/status/setuptools-git-metadata)](https://pypi.python.org/pypi/setuptools-git-metadata/)
[![Python Versions](https://img.shields.io/pypi/pyversions/setuptools-git-metadata.svg)](https://github.com/nhairs/setuptools-git-metadata)
[![License](https://img.shields.io/github/license/nhairs/setuptools-git-metadata.svg)](https://github.com/nhairs/setuptools-git-metadata)
![Build Status](https://github.com/nhairs/setuptools-git-metadata/actions/workflows/test-suite.yml/badge.svg)

`setuptools-git-metadata` collects and stores metadata from your git repository during package build.

That's it. It does nothing else.

## Why use setuptools-git-metadata over X?

[`setuptools-scm`](https://github.com/pypa/setuptools-scm), [`setuptools-git-versioning`](https://github.com/dolfinus/setuptools-git-versioning), [`versioningit`](https://github.com/jwodder/versioningit) focus on deriving version information from version control, `setuptools-git-metadata` prefers commited version information only deriving buildtime information.

These tools can also write the git metadata during package build, however it tends to be fragile particularly when rebuilding from source distributions. `setuptools-git-metadata` ensures that metadata is retained and timestamps are updated during rebuilds.

`setuptools-scm` also overrides the collection of distribution files from the version controlled tracked files which can sometimes lead to unexpected behaviour. `setuptools-git-metadata` focusses only on tracking buildtime metadata.

## Setup

### Configure your project

Add the build requirement and enable metadata generation:

```toml
[build-system]
requires = ["setuptools>=80", "setuptools-git-metadata"]
build-backend = "setuptools.build_meta"

[project]
# project name and version must be static, dynamic values are not supported.
name = "example"
version = "1.2.3"

[tool.setuptools-git-metadata]
# This section is required even if empty, setuptools-git-metadata will not run if absent.
```

Metadata is included automatically in every package detected by setuptools. To select specific packages, add their import names:

```toml
[tool.setuptools-git-metadata]
packages = ["example", "example.utilities"]
```

### Add the runtime loader

Create a loader in each package where you want to import the version informaion.

```sh
uvx --from setuptools-git-metadata python3 -m setuptools_git_metadata template --output src/example/_version.py
```

Commit the generated file. You can customise its display strings and add application helpers.

Build your distributions as usual. Each selected package receives `_git_metadata.json` automatically. Keep this generated file out of your development checkout.

## Reading the metadata

Import version information from an installed package:

```python
from example._version import BUILD_INFO

print(BUILD_INFO.VERSION_INFO_SHORT)
print(BUILD_INFO.BUILD_GIT_HASH)
```

Without generated metadata, string fields use `__metadata_missing__` and source/build timestamps are zero. Nullable fields, including unavailable branch and dirty state, remain `None`. This includes editable installs from a development checkout.

### Build identity in long-running processes

The generated `_version` module reads the installed `_git_metadata.json` when the process first imports the module. If you upgrade a wheel in place before that first import, `BUILD_INFO` can identify the new wheel while the process still runs code loaded from the old wheel. Each call to `GitMetadata.from_package("example")` reads the installed file again.

For logs and diagnostics, import `BUILD_INFO` at application startup and reuse that object throughout the process. When upgrading a daemon in place, stop it before replacing the installed files and restart it after the upgrade.

### Available metadata

| Runtime fields | Meaning |
| --- | --- |
| `PACKAGE_VERSION`, `BUILD_VERSION` | Declared project version |
| `BUILD_GIT_HASH`, `BUILD_GIT_HASH_SHORT` | Full Git commit hash and Git's unique abbreviation (at least eight characters) |
| `BUILD_GIT_BRANCH` | Branch name, or `None` when unavailable |
| `BUILD_GIT_DIRTY` | Whether selected source inputs have changed |
| `BUILD_GIT_COMMIT_TIMESTAMP` | Git commit time |
| `SOURCE_TIMESTAMP` | Original source metadata time |
| `SDIST_BUILD_TIMESTAMP` | Original source distribution build time |
| `WHEEL_BUILD_TIMESTAMP` | Wheel build time |
| `BUILD_TIMESTAMP`, `BUILD_DATETIME` | Current artifact build time |

`BUILD_INFO` also provides `VERSION_INFO_SHORT`, `VERSION_INFO`, `VERSION_INFO_LONG` and `VERSION_INFO_FULL` display strings.

## Reproducable Builds

Setuptools-git-metadata supports reading from the `SOURCE_DATE_EPOCH` environment variable.

## Bugs, Feature Requests etc
Please [submit an issue on github](https://github.com/nhairs/setuptools-git-metadata/issues).

In the case of bug reports, please help us help you by following best practices [^1^](https://marker.io/blog/write-bug-report/) [^2^](https://www.chiark.greenend.org.uk/~sgtatham/bugs.html).

In the case of feature requests, please provide background to the problem you are trying to solve so to help find a solution that makes the most sense for the library as well as your usecase.

## Contributing

Contributions are welcome.

### Generative AI Policy

The continued quality, stability, and stewardship of the package is a responsibility that the maintainers take seriously.

Low effort submissions actively work against the maintainers. Every issue and pull request is considered and reviewed by the maintainers, taking a non-trivial amount of time and effort.

The use of AI tools is allowed with the following conditions:

**Human Supervision and Responsibility**: AI tools must be under supervision of a real human who takes legal and technical responsibility for all contributions made.

This means no fully autonomous systems.

**Quality**: Ensure that your submission is actually valuable to the project and meets quality expectations. If you cannot explain and defend the changes you submit, do not submit them.

**Human Communication**: Interactions with the maintainers must be by humans. [Don't be a meat-proxy](https://gruhn.me/blog/2026-08-03/).

AI tools are cheap, if the maintainers want to talk to an AI tool they will use their own.

The only exceptions to this is when a human is interacting with their own AI tools on their own pull requests, or the AI tools of the maintainers. Abuse of this exception will lead to banning.

**AI Disclosure**: The use of AI tools **must** be declared.

For issues and pull requests you should append a disclosure similar to the following template:

```md
## AI Disclosure

This <issue,pull-request> was created using: <list of tools and models e.g. 'Hermes, OpenAI models, Calude models, and Deepseek models.'>.
```

**Violations**: Low quality submissions may be closed without discussion. Repeat offenders will be blocked from the project.

### Local Development

```sh
uv sync --group dev
uvx tox -e lint
uvx tox
```

## Licence
This project is licenced under the MIT Licence - see [`LICENCE`](https://github.com/nhairs/setuptools-git-metadata/blob/main/LICENCE).

## Authors
A project by Nicholas Hairs - [www.nicholashairs.com](https://www.nicholashairs.com).

