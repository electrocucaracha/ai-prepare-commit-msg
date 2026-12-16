<!-- Repeated section headings (Added/Changed/Fixed) per release are expected
     in the Keep a Changelog format, so MD024 is disabled for this file. -->
<!-- Markdownlint-disable MD024 -->

<!-- markdown-link-check-disable -->

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [20.18.4] - 2026-12-16

### Changed

- Updated project dependencies to leverage the latest versions of reusable workflows and lockfile dependencies, ensuring consistent execution and resolution of dependencies within existing requirements. [ea170e7a](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/ea170e7a0215d168c56943c7e4cb5a34641e4e35)

## [20.18.3] - 2026-12-15

### Changed

- Routine maintenance expands the janitor agent's granted capabilities to include reading, editing, and command execution, materially increasing what that automation can do in a repository. [f14f6bdb](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/f14f6bdbe4352e97ba8745653774c96f944965ae)

## [20.18.2] - 2026-12-11

### Changed

- Routine maintenance bump that refreshes pinned tooling versions without changing project behavior. [2b96a7c7](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/2b96a7c7a434cf01fa0ed3ff97f6ae73032d95e7)

## [20.18.1] - 2026-12-10

### Changed

- The installation guide now directs users to obtain the commit message generation tool straight from the project repository instead of a published package, so the documented steps no longer depend on that package name being available. [a66a7c27](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/a66a7c271a613a9c045450f375451f15060c063a)

## [20.18.0] - 2026-12-08

### Added

- A new how-to guide documents connecting to an Ollama server running on a different host, clarifying that OLLAMA_API_BASE is the setting Lite [2d35a10a](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/2d35a10a52407189224b5bb73ba085fef7f313ef)

## [20.17.0] - 2026-12-08

### Added

- The changelog now documents the four releases published after the previous tagged version, bringing the recorded history in line with the actual tags. [0d37f470](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/0d37f4700d4c3b8f02db09e2381b7e1bd7e67c25)

## [20.16.4] - 2026-12-04

### Changed

- Updated several dependencies to their latest versions. [3dda2cc0](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/3dda2cc00fbbc205731ca8cb0d83ca7327a36c08)

## [20.16.3] - 2026-11-27

### Changed

- Updated several dependencies in the project's configuration files, including uv, markdownlint-cli, and charset-normalizer, which may impact the project's build and testing processes. [1a575d61](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/1a575d612ecb033db233b0619c79d465f886b202)

## [20.16.2] - 2026-11-20

### Changed

- Updated CI workflows and pre-commit config to the latest versions, incorporating upstream improvements and fixes. [335bc81f](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/335bc81fcefe16c0447e5bb168860007033f5eec)

## [20.16.1] - 2026-11-20

### Changed

- Refined markdown-link-check configuration to improve link check reliability by generalizing the pattern that ignores YouTube links, removing an incorrect filename pattern, and enabling retries on HTTP 429 responses. [b3c794ad](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/b3c794adde744f22e7583ef5183c7d2838f50dc9)

## [20.16.0] - 2026-11-20

### Added

- Enabled more reliable and targeted Markdown link checking by introducing a custom configuration file that ignores known problematic patterns and enables retries for HTTP 429 errors. [da5d0327](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/da5d03271e8f54fb926dc155639a6336928dc62f)

## [20.15.1] - 2026-11-16

### Changed

- Updated the Apache 2.0 license badge in the readme to link directly to the official Apache license page at apache.org, ensuring users access the correct license text. [bf026e34](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/bf026e34401e96313a915985480ff92c417e3e3d)

## [20.15.0] - 2026-11-16

### Added

- Enabled detailed changelog entries for versions 20.12.0 through 20.14.3, providing users with key information about recent updates, enhancements, and dependency updates, and improving project transparency. [fc623768](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/fc623768a180942295f96c38fc92b8d6787db771)

## [20.14.3] - 2026-11-16

### Changed

- Updated GitHub workflows and dependencies to their latest versions, bumping the `electrocucaracha/gh-workflows` action to version 14.0.0 and `isort` to version 10.0.0b3 in the pre-commit configuration, to maintain compatibility and keep workflows current with upstream changes. [6d99d5d2](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/6d99d5d2f7a1bf3219e761084b96bb6f2e6d550e)

## [20.14.2] - 2026-11-13

### Changed

- Updated dependencies in GitHub Actions workflows to improve reliability and functionality. [970f10a5](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/970f10a5f5dd1597f51f1776c4c1157c3a628ba7)

## [20.14.1] - 2026-11-06

### Fixed

- The `make fmt` trap in the `ci/update_versions.sh` script now produces detailed tracing output only when debugging is enabled, improving log clarity. [3561c6c7](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/3561c6c77f0a4723fd0271a982259b11cec75fa8)

## [20.14.0] - 2026-11-06

### Added

- Centralized code review responsibility by introducing a CODEOWNERS file that automatically requests @electrocucaracha for review on all pull requests. [2a0f006f](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/2a0f006f4eb01c0b550e2e60761c483bb5d7247f)

## [20.13.2] - 2026-11-06

### Changed

- Updated dependencies in GitHub Actions workflows to the latest versions, ensuring continued secure and correct functionality. [818a52b9](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/818a52b9d0e1c31db227f9887462c4c5d74820d9)

## [20.13.1] - 2026-11-05

### Changed

- Enabled users who prefer manual or editor-based commit message generation to create and test commit messages directly from the commit buffer without relying on a Git hook. [319d968f](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/319d968f4997900a6d090e147c7acd8b23bafc18)

## [20.13.0] - 2026-11-05

### Added

- Enabled consistent pre-commit environments across developers and CI systems by setting a default Python version of 3.14. [4bc68185](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/4bc68185775fa99e52562c7a796e52efc2181202)

## [20.12.0] - 2026-10-30

### Added

- Updated the changelog to provide users with a comprehensive release history, including key additions, dependency updates, and clarified procedures for better project transparency and upgrade planning. [1070b26e](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/1070b26e39b68691444d6198becf61a029411bbe)

## [20.11.0] - 2026-10-30

### Added

- Clarified the installation and upgrade process for pre-commit by explicitly requiring Python 3.12, which enables users to prepare their environment and avoid potential delays. [99ce1c52](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/99ce1c520574cedcd9541d84d0b8c34c0460f859)

## [20.10.6] - 2026-10-30

### Changed

- Enabled the uv sync command to include all optional dependency groups by default and updated the hf-xet package to version 1.8.0, bringing the lockfile and environment up to date with the latest features and fixes. [5b6def99](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/5b6def99f2cc9e1c96c817e0fad08e4e3e164602)

## [20.10.5] - 2026-10-29

### Changed

- Updated dependencies in the uv.lock file to their latest versions, including boto3, botocore, huggingface-hub, opentelemetry-api, and pydantic, bringing in upstream bugfixes and features from the latest releases without any code changes or impact on the project's behavior or API. [684c2f93](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/684c2f9373ff6e8b5d6154da8356564e951264d9)

## [20.10.4] - 2026-10-29

### Changed

- clarified the telemetry guide with an Aspire Dashboard example that demonstrates in-memory OTLP/HTTP metrics consumption, providing workflow-oriented metric usage tips and including screenshots of invocation and time-savings visualizations. [20394d59](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/20394d59690510ba352b51f2f2fc970fae7dfc29)

## [20.10.3] - 2026-10-29

### Changed

- Updated the project's supported Python version to ensure compatibility with newer environments by updating the prepare-commit hook's language version from python3.11 to python3.12. [076fd93e](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/076fd93e73136a811845e061bdd1f8127b670450)

## [20.10.2] - 2026-10-29

### Fixed

- Stabilized mypy linter behavior by including opentelemetry in the ignore_missing_imports list, preventing potential errors in environments without this dependency installed. [93b59153](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/93b59153b5c3ff0626086b829ccf3e313d3b92da)

## [20.10.1] - 2026-10-29

### Changed

- Stabilized the fmt target to consistently use the cleanup procedure as other commands, ensuring task dependency consistency. [9850830e](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/9850830e03384ec5b799567ccd15a15d1570fe3f)

## [20.10.0] - 2026-10-28

### Added

- Modernized Python version support to include versions 3.12, 3.13, and 3.14, and updated dependencies to their latest versions, including aiohttp, black, charset_normalizer, and coverage, potentially requiring migration steps to ensure compatibility. [a35693a2](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/a35693a2b4a61139288241405a1677e7aa18c82c)

## [20.9.3] - 2026-10-28

### Changed

- Updated dependencies to their latest versions, including aiohttp, black, charset_normalizer, and coverage, and raised the minimum required Python version to 3.12, potentially requiring migration steps to ensure compatibility. [c5d741d8](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/c5d741d88007403ec1486db9525ca966b1208521)

## [20.9.2] - 2026-10-28

### Changed

- Expanded test and coverage support to Python 3.12, 3.13, and 3.14, enabling parallel test execution and maintaining mutation tests' serial execution due to shared resources. [0bc4ecad](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/0bc4ecad3a8bfcffb4e5a37b745a4c8bb5709a4f)

## [20.9.1] - 2026-10-28

### Changed

- The build process now automatically cleans up the environment before running lint and fmt tasks, preventing issues caused by leftover artifacts from previous runs. [790feb92](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/790feb923fa7362ff36590b3e2d86e558a8fc4c3)

## [20.9.0] - 2026-10-28

### Added

- Enabled unit tests to run consistently with the desired Python 3.12 interpreter version across development and CI environments. [8cfc9209](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/8cfc920915ab92b1a3aa2ef16b4ca7ce1a3c5ed1)

## [20.8.1] - 2026-10-28

### Changed

- Updated dependencies in uv.lock to the latest versions, including boto3, botocore, headroom-ai, hf-xet, litellm, mutmut, onnxruntime, platformdirs, pydantic-settings, pytest, and ruff, ensuring CI, linting, and local environments remain current. [9e9e6e0c](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/9e9e6e0c6bf19605c24bb3c154ffe1796809e805)

## [20.8.0] - 2026-10-28

### Added

- Enabled optional, content-free OpenTelemetry metrics export for the pre-commit hook, allowing detailed tracking of AI usage and estimated time and cost savings, with non-blank endpoints and full OTLP/HTTP URLs required to activate export and telemetry disabled by default. [c3e579e6](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/c3e579e652d3b8059a33628118bbaed64b7e8f08)

## [20.7.0] - 2026-10-25

### Added

- Enabled explicit support for Python 3.11, automated formatting, and ONNX model inference support, while updating dependencies to include filelock 4.2.1 and higher Python versions, and enhancing project compatibility and automation. [06fd315a](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/06fd315a7bb5aa910f431317d64ed0d00b492b1b)

## [20.6.1] - 2026-10-25

### Changed

- Optimized project compatibility with features or modules that depend on file-based locking by requiring filelock as a dependency with a minimum version of 4.2.1. [4d31d904](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/4d31d9040891c2c96af0b4c1d578a01032d54ed6)

## [20.6.0] - 2026-10-25

### Added

- Enabled consistent runtime environment for the prepare-commit hook by explicitly specifying Python 3.11. [509a81b9](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/509a81b912e932a7f6f2e89ec3260bb9a5980c50)

## [20.5.3] - 2026-10-25

### Changed

- Optimized the project's compatibility by requiring Python 3.11 or higher, ensuring the project remains compatible with the latest Python versions. [5a641a98](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/5a641a98a070e68fc419bb2e926374e841c3fa4a)

## [20.5.2] - 2026-10-25

### Changed

- Enabled automated formatting during the fmt make target, allowing these tools to run automatically without user interaction, thereby improving CI and developer workflows with consistent, non-interactive formatting. [054fce30](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/054fce30a9ac49a58ffeac7d97e5f1e49607d35f)

## [20.5.1] - 2026-10-25

### Changed

- Modernized agent formatting and CI dependencies to enhance maintenance and tooling consistency across the project through improved copypaste detection, upgraded workflow reliability, and enhanced security. [ea9b97e5](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/ea9b97e59dd7d2fca5e9baeb5afe815479b8c47d)

## [20.5.0] - 2026-10-25

### Added

- Enabled machine learning model inference through ONNX by adding onnxruntime and its transitive dependencies, including flatbuffers, numpy, and protobuf, to the project's dependencies and lockfile. [cf92877c](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/cf92877c395a2cd029721e9f813d954c76df983d)

## [20.4.0] - 2026-10-16

### Added

- Expanded release notes for versions 20.1.0 through 20.3.7 were documented in the CHANGELOG.md file, detailing enhancements to Markdown linting, tool management, GitHub Actions workflows, unified linting, reviewer agent roles, and automation permissions. [33c064ef](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/33c064efaf5e15447ca59b2e60181de9f353b0f6)

## [20.3.7] - 2026-10-16

### Changed

- Expanded Markdown linting to ensure consistent formatting and lint compliance across all Markdown documentation in the repository, previously only formatted for CHANGELOG.md. [37b77dcc](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/37b77dcc6df99e0bdb4bd79ab4095ff4d82deb42)

## [20.3.6] - 2026-10-16

### Changed

- Streamlined tool management and improved efficiency by replacing execute and web/fetch with the graphify/\* tool in agent definitions. [bac54a75](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/bac54a75141801c6b798a9f188b2ed63277c6e3b)

## [20.3.5] - 2026-10-16

### Changed

- Updated GitHub Actions workflows to utilize the latest version of the `gh-workflows` repository, specifically version 9.4.4, with corresponding updates to the `aiohttp` library and the `ruff` pre-commit hook. [ef48eb13](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/ef48eb13700587e6e20342b80433797bf894ba56)

## [20.3.4] - 2026-10-15

### Changed

- Unified the linting process for contributors by enabling the 'make lint' target, which encompasses Ruff and all relevant lint checks, replacing direct invocation of Ruff and promoting a consistent and unified workflow aligned with the project's tooling. [5ca73bb3](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/5ca73bb3ed633baa9d168f58a79560ddab5eb424)

## [20.3.3] - 2026-10-15

### Changed

- Clarified the delegation logic for test handlers in the FakeClient.system_one method, and enabled pylint to ignore excessive line counts in large test files, improving test clarity and adherence to Python idioms without introducing breaking behavior or API changes. [a29da218](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/a29da218e72cadbd99740cad3e86f31614ce467a)

## [20.3.2] - 2026-10-15

### Changed

- Stabilized code coverage and mutation score by introducing targeted unit tests across the test suite, resulting in a 15.59% improvement in mutation score from 82.8% to 98.47%. [e85783a7](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/e85783a70d7615f811ccd443614ef954eaa2c4fc)

## [20.3.1] - 2026-10-15

### Changed

- Simplified test setup and teardown by extracting shared helpers, reducing duplicated code and test duplication from 71 to 37 lines without introducing any behavior changes. [c4bcb411](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/c4bcb4116fdee7abc10503017625a1f4af49debd)

## [20.3.0] - 2026-10-15

### Added

- Enabled structured, role-based codebase and documentation review workflows by introducing seven specialized reviewer agent roles with clear expectations and guidelines for reviewers to follow. [9f4276e1](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/9f4276e122fa2513ca21634eb345d10b909ff89e)

## [20.2.0] - 2026-10-15

### Added

- Enabled improved automation for issue management by granting the workflow permission to create or update GitHub issues. [63271b4a](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/63271b4af841c07cba0cef100ece5c273af8749e)

## [20.1.0] - 2026-10-12

### Added

- Expanded the CHANGELOG.md file to include detailed release notes for versions 19.9.0 through 20.0.3, providing users and maintainers with an accurate project history and facilitating easier tracking of recent development activity. [e169f374](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/e169f374c3bcc6a84271dd30ff760ae8c59ef765)

## [20.0.3] - 2026-10-12

### Changed

- Clarified the integration documentation to provide detailed explanations of the hook's behavior, including compression, fallback handling, and metric reporting, as well as the implications of lossy compression and token limits. [56673c81](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/56673c81b78fc2e7e52d8a4ad245d05b54b8b930)

## [20.0.2] - 2026-10-11

### Changed

- Simplified CI configuration and tool versions to improve consistency and reduce maintenance overhead. [7b5fe02c](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/7b5fe02c8e7da67ec1dbe64d6ad8158fd8ab9c9f)

## [20.0.1] - 2026-10-09

### Changed

- Updated GitHub Actions workflows to use the latest versions of dependencies, specifically aiohttp 3.14.4, potentially requiring updates or migrations to ensure compatibility. [193efa78](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/193efa78e031763174041cc46eddb7bbee7bcfa8)

## [20.0.0] - 2026-10-09

### Removed

- Simplified the test fake client's behavior by removing the redundant return of None from the **exit** method, which has no functional impact but improves code readability. [67358138](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/673581382c65420dfc30a2268ea9103d6428ff55)

## [19.10.1] - 2026-10-05

### Changed

- Updated dependencies in the `uv.lock` file to reflect the latest version of the `aiohttp` library, version 3.14.3, and corresponding dependencies, including `yarl`, with new wheel files for various platforms now available. [b2defe37](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/b2defe37b8a2d1ad60a9a4ac9e42d0d4954fe962)

## [19.10.0] - 2026-10-04

### Added

- pytest now fails if coverage falls below 80% due to enforced thresholds for unit tests and mutation coverage in CI. [7d52eabd](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/7d52eabdd50ce0e1e6e16cb6b6abcaacc1cf4e16)

## [19.9.4] - 2026-10-04

### Changed

- Simplified the conventional commit instruction constant usage, enabling consistent and reusable commit messages across the AI, and improving test reliability and maintainability. [ae6037ea](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/ae6037eaf0afec5b274e213796cb3be53fe5ec24)

## [19.9.3] - 2026-10-04

### Changed

- Optimized the CI workflow to run each tox environment as a separate job, enabling faster overall execution through parallelism and more precise identification of failing environments. [8a5978f1](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/8a5978f190e86729d9f5a4fa1e077df38971b3d0)

## [19.9.2] - 2026-10-04

### Changed

- Optimized test coverage and error handling for the llm, summarize, and token_budget modules, enabling more robust detection of API or user misconfiguration and bolstering regression safety. [dded647b](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/dded647bf79095d6d7ee8005300d8c06f420a78c)

## [19.9.1] - 2026-10-03

### Changed

- Expanded the on-demand CI workflow to run a broader range of test environments, including coverage, mutation, and BDD tests, thereby improving CI verification and validation of branches. [3c5e63ad](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/3c5e63adb3137408c5163f19b9225adcc784628c)

## [19.9.0] - 2026-09-30

### Added

- Enabled comprehensive release notes for versions 19.3.0 to 19.8.1, documenting significant changes and informing users and contributors of recent project developments. [04b90679](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/04b906799be9ee3dd0f110e0d84e6b01e71aab4d)

## [19.8.1] - 2026-09-30

### Changed

- Consistent terminology has been enforced throughout project documentation by standardizing the pull request template's checklist option for bugfixes to use 'Bugfix'. [d5f9e8bb](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/d5f9e8bbbd8029897569db0b3dc088fe4d1c8e40)

## [19.8.0] - 2026-09-30

### Added

- Standardized community contributions and streamlined project maintenance are enabled by the introduction of GitHub issue and pull request templates that guide contributors through bug reports and feature requests. [4d471cbe](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/4d471cbe0d6922e0fc50d82023aa60740f3bd95f)

## [19.7.0] - 2026-09-30

### Added

- Clarified the terms under which the code is distributed and used by introducing the standard Apache License, Version 2.0, which grants permission to reproduce, distribute, and modify the code while requiring attribution notices in derivative works. [5cc1edf5](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/5cc1edf51aecaec044597ace8af06ffbec9954ff)

## [19.6.0] - 2026-09-30

### Added

- Enabled a contributing guide to help new contributors get started and clarify project contribution expectations by outlining development environment setup, testing procedures, commit policies, and pull request guidelines. [e0459af5](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/e0459af528ba305fcd944a9bad5a50588e970509)

## [19.5.0] - 2026-09-30

### Added

- Enabled local large language model support by introducing the ollama feature and exposing its port, along with relevant environment variables and updated image and feature versions for improved compatibility. [e87f73d0](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/e87f73d0674d465966bbc67a742f0af472728dc7)

## [19.4.3] - 2026-09-29

### Changed

- Upgraded GitHub Actions workflows to leverage the latest improvements in version 9.3.6 of the electrocucaracha/gh-workflows repository, and the isort pre-commit hook was updated to version 9.0.2 to include the latest enhancements. [ee058a7a](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/ee058a7a01afe5941eeb522ae7458b2f816118e2)

## [19.4.2] - 2026-09-29

### Changed

- Enabled the mypy configuration to ignore missing imports for behave modules, resolving type checking failures in CI and dev environments where behave is not installed. [1add960e](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/1add960ef6158ae0a0cceda423237c12b77e7d57)

## [19.4.1] - 2026-09-29

### Changed

- Enabled comprehensive testing capabilities by introducing 'behave' and 'mutmut' for mutation and coverage testing, and updating the Makefile and pyproject.toml to include new targets for pytest and mutmut. [097664e2](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/097664e2090f84faf1445afd2f47ca7bc6b83627)

## [19.4.0] - 2026-09-29

### Added

- Enabled robust testing of the commit message generation CLI behavior with the introduction of a comprehensive feature suite using Behave, covering key scenarios and user flows without introducing any breaking behavior or API changes. [c654ae53](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/c654ae5330396e7085a5cbec000e1edcaa398a1a)

## [19.3.1] - 2026-09-29

### Changed

- Improved the onboarding experience by relocating the architecture diagram to the feature overview section, making architectural context more readily available to new users. [7bc2260b](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/7bc2260b468c992a64068ad8a06cb02ebc2ac399)

## [19.3.0] - 2026-09-28

### Added

- Updated release notes for versions 19.1.0 through 19.2.4 to document recent changes including simplified URL validation, enhanced API key instructions, mypy configuration improvements, new decision service support for commit typing, and dependency updates with no breaking behavior or API changes introduced. [0e28b9a6](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/0e28b9a65ef07c869234a9f69ab8af3f3537dddf)

## [19.2.4] - 2026-09-28

### Changed

- Simplified the URL validation logic in the choose_type function to use a clearer expression, has_disallowed_url_parts, for checking disallowed URL parts without introducing any breaking behavior or API changes. [b996cc89](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/b996cc8952d039cac6b95ab45cb5d1b7bba83e39)

## [19.2.3] - 2026-09-28

### Changed

- Simplified the process for users to obtain their TypeSafe API key by directly linking to the relevant section in the TypeSafe documentation. [9a77b880](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/9a77b880117218bdeb1fa140c1b3099c2fc574df)

## [19.2.2] - 2026-09-28

### Changed

- Optimized mypy configuration to prevent false positives during CI runs by enabling typesafe_sdk in the ignore_missing_imports rule. [f5f5469d](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/f5f5469dbbdd442be15a934201562cfe87374613)

## [19.2.1] - 2026-09-28

### Changed

- The readme now uses Crossref API URLs for external links, enabling direct access to article metadata in machine-readable format that may support automated tools or integrations referencing key studies. [411cb6b6](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/411cb6b6b51ceed22f6c4fc2fb93486ca492d292)

## [19.2.0] - 2026-09-28

### Added

- Enabled support for classifying and prepending Conventional Commit types to generated commit messages using a TypeSafe-compatible decision model, with new CLI options and environment variable configuration for decision service integration. [fcfc669e](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/fcfc669efea4152adc6c2b4a3efc0e7f34a538e1)

## [19.1.1] - 2026-09-27

### Changed

- Updated several dependencies to their latest versions, including gh-workflows to 9.3.1, ruff-pre-commit to 0.16.9, and uv to 10.2.0. [4aa426b1](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/4aa426b14c0fab052fc0647141f5392527bd1234)

## [19.1.0] - 2026-09-27

### Added

- Optimized project dependencies and workflows to ensure accurate and up-to-date documentation of major and minor changes since version 16.9.0. [de2e1363](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/de2e13639ddb73f78e83bb0bb5d7228b5ff19df9)

## [19.0.0] - 2026-09-27

### Removed

- Simplified the CI workflow by eliminating the automated Dockerfile updates and pull requests previously managed by the check-dockerfile job. [f6b25f11](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/f6b25f11f49e7cc73df35479a86e5c730dc48b34)

## [18.1.0] - 2026-09-18

### Added

- Automated version updates are now centralized and streamlined through the introduction of a new check-versions job. [644f4529](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/644f45292a6fa2694648f61f9bbc24c5162064b4)

## [18.0.2] - 2026-09-18

### Changed

- Updated the project dependencies by upgrading the `aiohttp` library version to 3.14.3. [33dbd628](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/33dbd628fe01994defa3690c8e2aa2f971e69966)

## [18.0.1] - 2026-09-18

### Changed

- Automated weekly checks for Dockerfile base image updates are now enabled, simplifying workflow management and reducing duplication. [0fdd0ded](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/0fdd0ded1cf8af390aa59de87e1d169260372cea)

## [18.0.0] - 2026-09-17

### Removed

- Simplified the documentation for GitHub Actions workflows by eliminating all references to the obsolete spell.yml spelling check workflow. [ae673c6c](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/ae673c6c25d6798d6fcc97ac8a874533eaeb7351)

## [17.0.1] - 2026-09-17

### Changed

- Updated GitHub workflows and pre-commit hooks to use newer versions of dependencies, enabling improved compatibility with upstream tool releases and bringing bugfixes and new features. [40033867](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/40033867a1c4c0f367febeb5909449d63088402e)

## [17.0.0] - 2026-09-17

### Removed

- Simplified the project's workflow by eliminating the spell checking functionality from CI and development tasks. [c718a9ce](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/c718a9ce414a0cfc004384ebfd7e33d416dabd5b)

## [16.12.0] - 2026-09-17

### Added

- Optimized LLM request timeouts with configurable environment variable support, allowing users to adjust the default 60-second timeout to suit their environment's latency or reliability requirements. [8601722c](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/8601722ccc873f4fee1aa58769fda85ab52af395)

## [16.11.0] - 2026-09-17

### Added

- Enabled the use of three additional words: bddecfa, edce, and edcee, in project word lists and checks. [c4c4016e](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/c4c4016ea146cce404afac0b6bc1f6aeb43ae284)

## [16.10.0] - 2026-09-17

### Added

- Enabled recognition of 'minified' and 'unmapped' terms in code and content analysis, enhancing the tool's ability to accurately identify and process related content in automated workflows or validation steps. [a492a21f](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/a492a21f2a215f05c2ae6265d71dfc7f09b985d7)

## [16.9.0] - 2026-09-17

### Added

- Enabled dynamic determination of maximum input sizes for each model, allowing for more robust handling of varying context windows and custom provider aliases. [28b5ad19](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/28b5ad19de13cd87bddecfa7a8750364d6f03137)

## [16.8.0] - 2026-09-15

### Added

- Expanded the GitHub wordlist with the entries 'ade', 'baab', and 'bdd' to improve coverage for automated workflows or code validation dependent on this list. [0148edce](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/0148edcee288c5e653589b9d002d057a528a3965)

## [16.7.0] - 2026-09-15

### Added

- Enabled accurate tracking of recent releases with the addition of entries in the CHANGELOG, including features, dependency updates, improved test coverage, refactored helpers, and explicit lint suppression justifications, without introducing breaking behavior or security issues. [80d20a6c](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/80d20a6c8196265ec455ee8da7dde5e1b9975584)

## [16.6.0] - 2026-09-15

### Added

- Enabled explicit justification for all lint suppressions in the Makefile, ensuring each suppression is necessary to avoid false-positive failures or breaking underlying constraints. [7923ae61](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/7923ae61789d6b51ecd6452bb2f4e96765b83b9c)

## [16.5.1] - 2026-09-15

### Changed

- Simplified test code maintainability by consolidating repeated helper classes into shared module-level helpers, reducing duplication by approximately 62%. [93e0e482](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/93e0e482e44de98c1baab50af1932c5d2ba88290)

## [16.5.0] - 2026-09-15

### Added

- Stabilized code coverage for the src/ai_prepare_commit_msg module by introducing targeted unit tests that ensure all scenarios are accounted for. [90aa4449](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/90aa444906d554c05dd4bdd88ca51aa33b453a03)

## [16.4.1] - 2026-09-15

### Changed

- Updated GitHub Actions workflows to use the latest versions of dependencies, specifically aiohttp version 3.14.3, to improve the reliability and performance of the workflows without introducing breaking behavior or security issues. [8c4f9933](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/8c4f9933f6b08b5ade7e20da5e5367de24192211)

## [16.4.0] - 2026-09-12

### Added

- Improved spell check accuracy during Continuous Integration by expanding the project's wordlist to include additional project and domain-specific terminology. [e0636d0d](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/e0636d0db4a318ad9492e0bf096179bb2913091c)

## [16.3.0] - 2026-09-12

### Added

- Enabled the project to tolerate the term "drawio" in spell checks, preventing CI failures for this project-specific term. [40374ffe](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/40374ffee99f2c78c17c386c1937010db5d9af56)

## [16.2.1] - 2026-09-12

### Changed

- Optimized the Headroom integration to improve clarity and usability by introducing a new sequence diagram for compression rationale and operation, and enhancing the summarization chain diagram to better illustrate worker pool and queueing behavior. [525f7bb0](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/525f7bb0d67b0241810fe6deeac6dd40f5667694)

## [16.2.0] - 2026-09-10

### Added

- Enabled users to customize per-request headers without code changes by introducing support for custom LiteLLM headers via the LITELLM_EXTRA_HEADERS_JSON environment variable, which must be a JSON object with string values. [b255f833](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/b255f833e68eabb500f46921d73112f5ea14ea9c)

## [16.1.3] - 2026-09-08

### Changed

- Optimized the summarization chain flow to provide early exit for diffs within token budget, improved concurrent chunk processing with safety-focused fallback logic, and clarified handling for low-signal files and oversized diffs. [0e426eb0](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/0e426eb035271ecd5450d703678bb7b0094d2719)

## [16.1.2] - 2026-09-08

### Changed

- Clarified the headroom integration explanation to provide a clearer description of project behavior and integration boundaries for users and maintainers. [4e5365c8](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/4e5365c8e985d633581e22a2e38940bc77a74bd6)

## [16.1.1] - 2026-09-08

### Changed

- Simplified the initial setup and project understanding for new users by clarifying the project's purpose and benefits through a rewritten index page and updated documentation. [67a4bfa0](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/67a4bfa0b0ab04c490eee7a35356568d590bdee3)

## [16.1.0] - 2026-09-04

### Added

- Expanded the project wordlist to improve spell check accuracy during Continuous Integration and enhanced project traceability by updating the CHANGELOG to document recent features and enhancements. [dc0d5172](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/dc0d51722dde6f410a132cc7998d5b4f34ded184)

## [16.0.0] - 2026-09-04

### Removed

- Simplified the spell checking process by removing the reviewdog misspell job and relying solely on pyspelling for spell checking, resulting in reduced maintenance burden for the spell checking process. [c0453914](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/c0453914ae77bd79236946a17a1ee22df968c328)

## [15.4.2] - 2026-09-04

### Changed

- Enabled consistent Markdown formatting across the project by enforcing standardized YAML styles in the agent configuration file, specifically using array notation for tool listing. [419bebc0](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/419bebc02621f4a4eda08028abd896ab7f1bbce4)

## [15.4.1] - 2026-09-04

### Changed

- Optimized map_chunks test assertions to use 'not' instead of equality checks, enhancing test expressiveness without altering behavior. [857791cb](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/857791cb588bf5627264054ed995500148e8fe18)

## [15.4.0] - 2026-09-04

### Added

- Enabled principal software engineers with expert-level engineering guidance balancing craft excellence with pragmatic delivery through actionable guidelines on clean code, quality attributes, and technical leadership. [9570ee8a](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/9570ee8a2cbb0d20bb7521eba56b7708e721c574)

## [15.3.10] - 2026-09-04

### Changed

- Updated reusable GitHub Actions in the improvers, linter, release, and update workflows to v7.0.6, allowing users to benefit from the latest improvements and fixes without any breaking behavior or API changes. [99adbbfa](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/99adbbfadec619fdb2e7aff9da13862ff54687e7)

## [15.3.9] - 2026-09-04

### Changed

- Updated GitHub workflow actions to version 7.0.5, ensuring consistency across the pipeline and leveraging the latest improvements and fixes without altering workflow logic. [12eed2ef](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/12eed2ef313a96b92586eb8a35585a1a7363e6c3)

## [15.3.8] - 2026-09-04

### Changed

- Updated reusable workflow dependencies to v7.0.0, incorporating upstream improvements and ensuring continued compatibility with enhancements and fixes from the provider. [b059710b](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/b059710b410e0d68928b45ef35cc3a520170fe16)

## [15.3.7] - 2026-09-04

### Changed

- Optimized workflow reliability and consistency by updating reusable workflows to the latest version, v6.7.1. [ea99989c](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/ea99989ce94d6b8c048dc2ce563879174dd0c1ea)

## [15.3.6] - 2026-09-04

### Changed

- Enabled GitHub workflows to use version 6.7.0 and introduced the COPILOT_TOKEN secret to improvers and linter jobs, ensuring compatibility with updated workflow requirements and enabling new features. [b96acf8d](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/b96acf8d9e98e3d29b3cc5c9251762347b604062)

## [15.3.5] - 2026-09-04

### Changed

- Optimized GitHub workflow templates to use version v6.5.0 of electrocucaracha/gh-workflows, benefiting four workflows with recent bugfixes and enhancements. [81e3863f](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/81e3863feefd5d6daada536966ec9b799c2762b9)

## [15.3.4] - 2026-09-04

### Changed

- Upgraded all referenced GitHub workflows actions to v6.3.3 to incorporate the latest security and reliability enhancements, ensuring the project benefits from upstream improvements without introducing any breaking behavior or migration requirements. [7e7c485e](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/7e7c485eed993100b67847ba36138b77980e9fc0)

## [15.3.3] - 2026-09-04

### Changed

- Stabilized the project by updating multiple Python package versions in uv.lock to bring in bugfixes, new features, and compatibility improvements from upstream dependencies, with no application code changes. [ae665a85](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/ae665a8504a02cae49380cb9911187061ed2efe4)

## [15.3.2] - 2026-09-04

### Changed

- Optimized code linting by updating the ruff-pre-commit hook to version 0.16.6, ensuring developers benefit from the latest fixes and improvements without introducing any breaking behavior or migration requirements. [c1801fe9](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/c1801fe92f696dd5ffe003e590827cc2a1492879)

## [15.3.1] - 2026-09-04

### Changed

- Upgraded GitHub Actions workflows to use version 6.2.2 of electrocucaracha/gh-workflows, bringing improvements and bugfixes that ensure consistency and access to the latest enhancements. [70c437c8](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/70c437c8a5e8917aaccb1c7bfe3c256fd872b4e5)

## [15.3.0] - 2026-09-04

### Added

- Updated the wordlist to enhance spell checking and expanded the CHANGELOG to document improvements to summarization, workflow permissions, and action version upgrades. [16d0ccfb](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/16d0ccfb050278670a95eb7405e10f662b229063)

## [15.2.2] - 2026-09-04

### Changed

- Optimized the map-reduce summarization chain to support mixed diff shapes and variable chunk units, enabling more efficient summarization of oversized Git diffs. [5120c3fc](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/5120c3fc045d376dcb5d1c5d2e93d6c87ba114c8)

## [15.2.1] - 2026-09-04

### Changed

- Upgraded all GitHub Actions workflow references to v6.0.0, ensuring compatibility with the latest features and bugfixes. [3dfed55e](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/3dfed55e94164e2f688c9ef24382aad98f9b7dda)

## [15.2.0] - 2026-09-04

### Added

- Enabled the reusable workflow to perform authenticated operations by making the WORKFLOW_TOKEN secret available to it. [aef5947d](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/aef5947d99f9997cc687a9cf4c35d77c9841a3a4)

## [15.1.0] - 2026-09-04

### Added

- Enabled write permissions for contents and pull-requests in the Update Managed Version Files job, allowing it to update files and manage pull requests as expected. [e5d13a5a](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/e5d13a5acd4a5b219331e66f35b6b0a350ceb9ea)

## [15.0.1] - 2026-09-04

### Changed

- Updated GitHub workflow actions to v5.4.3, ensuring compatibility and leveraging the latest features and maintenance for improvers, linter, release, and update CI jobs. [a7854f97](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/a7854f97eea994e5177383d43efa9bb63a70c824)

## [15.0.0] - 2026-09-04

### Removed

- Simplified the GitHub Actions update workflow job to no longer require write access to contents and pull requests, reducing its security exposure and aligning with best practices for workflow security. [218a5e1c](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/218a5e1c2e00c6f5655f61cb4274aef89e5da4de)

## [14.1.0] - 2026-09-01

### Added

- Expanded the project's wordlist to improve spell checking and linting accuracy, and updated the CHANGELOG to provide detailed release notes for versions 10.0.0 through 14.0.0. [0b617248](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/0b617248820e81a45b8b5dbbbcb0405b63bc76c5)

## [14.0.0] - 2026-09-01

### Removed

- Simplified configuration by removing explicit 'secrets: inherit' lines from workflow jobs, which are now inherited by default in reusable workflows. [7377f774](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/7377f7745283594d6bd726c151b46052ad7c7c9a)

## [13.0.1] - 2026-09-01

### Changed

- Updated multiple dependencies in uv.lock to their latest versions, including ast-grep-cli, boto3, botocore, filelock, litellm, platformdirs, and regular expression, to ensure alignment with upstream bugfixes and improvements. [086e0ee5](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/086e0ee51728b574d6a67d328be79c1dc9aa9e8e)

## [13.0.0] - 2026-09-01

### Removed

- Simplified CI workflow configuration by removing redundant secrets inheritance from GitHub workflows. [20f62fef](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/20f62fefb087f103463bd7a2a5d6d245449d8eac)

## [12.1.1] - 2026-09-01

### Changed

- Updated GitHub Actions workflows to reference the v5.0.0 release instead of a commit hash on the main branch, and optimized version resolution logic to output release tags instead of commit hashes, improving maintainability and alignment with workflow versioning best practices. [6c16b227](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/6c16b227637d784b2541c12a6d9881f99ba23e35)

## [12.1.0] - 2026-09-01

### Added

- Enabled mypy linter environments to ignore missing imports for certain packages during CI, ensuring more accurate type checking and eliminating false-positive errors. [373bdc8a](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/373bdc8aab1762add044a6cc6ce431e4699fcb7c)

## [12.0.2] - 2026-09-01

### Changed

- Hardened supply chain security by pinning reusable workflows to specific commit hashes in GitHub Actions configuration. [e7e10d45](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/e7e10d45c574c676bfd59c67e4ab5dbe102fc7ce)

## [12.0.1] - 2026-08-31

### Changed

- Simplified explanations for prompt compression and summarization, including Headroom integration and system execution flow, to prioritize developer usability and project guardrails. [29cf66cb](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/29cf66cb42313c56e9f63164f35035969f00d3df)

## [12.0.0] - 2026-08-31

### Removed

- Simplified the codebase by removing unnecessary suppressions and addressing underlying issues, resulting in improved code quality and adherence to best practices. [e7ea07e9](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/e7ea07e95db2ed350a4361907b7ca2e9da88538b)

## [11.0.0] - 2026-08-31

### Removed

- Simplified the project's dependencies by removing the unused aiohttp and python-dotenv packages, which are already transitively included by litellm, resulting in a more streamlined dependency list with no observable impact on API or CLI usage. [58d10ffd](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/58d10ffd6a1299233fba8cea310e3ac3e86cdf7e)

## [10.2.0] - 2026-08-31

### Added

- Enabled comprehensive code coverage of 100% by adding targeted unit tests that cover previously untested code paths in ai_prepare_commit_msg, git.py, and llm.py, including CLI confirmation flow, Git repository interactions, and LLM-related functions. [09a28aec](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/09a28aec7d784a08069e21d113dd44fec516b65d)

## [10.1.1] - 2026-08-31

### Changed

- Enabled comprehensive codebase quality improvements through the introduction of standardized automated refactoring and testing practices facilitated by the Universal Janitor and QA subagent guidelines. [8285c7b9](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/8285c7b993bf1992da8e63cc3409ead56617f3a0)

## [10.1.0] - 2026-08-29

### Added

- Enabled selection of GitHub Copilot models through LiteLLM using the `github_copilot/` provider prefix, allowing users to choose from various models supported by their LiteLLM version and GitHub Copilot account. [22dd98da](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/22dd98da95d13ab2bd4cad8cba9a8d3bbf01cf20)

## [10.0.0] - 2026-08-29

### Removed

- Optimized LLM requests to litellm.completion by enabling the client to filter out unsupported parameters, reducing failures caused by parameter rejection, and removing explicit temperature and num_ctx arguments. [d2e44c9e](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/d2e44c9e7781fa12b9d073d582a252c28af595dc)

## [9.0.4] - 2026-08-29

### Changed

- Clarified the system prompt to provide more detailed guidance for generating commit messages, emphasizing writing for future maintainers and ensuring Conventional Commit compliance. [3651b469](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/3651b469218f84e77375b7055f167a8de0109e47)

## [9.0.3] - 2026-08-29

### Changed

- Upgraded dependencies to ensure compatibility and improved stability, including bugfixes and minor improvements from upstream, with no breaking changes expected but downstream consumers should test integrations as a precaution. [6535e8d7](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/6535e8d7186b854ccd23ae28327b0db7d18b95f6)

## [9.0.2] - 2026-08-29

### Changed

- Switched the prepare-commit hook to run as a shell command, improving compatibility and reducing dependency on Python in environments where it's not available or desired. [50ef55ee](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/50ef55ee4a7b0c9dad80eec24505d85d71738d6a)

## [9.0.1] - 2026-08-29

### Changed

- Expanded the changelog with detailed release entries for versions 8.0.0 through 9.0.0, and enhanced the wordlist with new abbreviations and technical vocabulary to improve spell checking and linting accuracy, thereby increasing project transparency and developer experience. [13227727](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/13227727c959d222e6432565507344a9b36e0b1a)

## [9.0.0] - 2026-08-29

### Removed

- BREAKING: Migrated local workflow logic for linter, release, and update automation to upstream reusable workflows from electrocucaracha/gh-workflows, requiring customizations to be made upstream due to a breaking change. [05a7864a](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/05a7864a12319a5b24bcaa41a1c7599f9162d87f)

## [8.1.0] - 2026-08-29

### Added

- enabled support for custom LiteLLM providers via entry points, allowing integration with corporate gateways or self-hosted servers without modifying the core codebase. [c4f4da09](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/c4f4da0969eff567423410baf2ae73e9f9560a10)

## [8.0.2] - 2026-08-29

### Changed

- Enabled extensibility and transparency in the model routing architecture by introducing a plugin system for custom LLM providers, allowing users to register and integrate private or unsupported backends without modifying the project. [bea11b91](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/bea11b91ad87b963169fb3b629178bca3458aad5)

## [8.0.1] - 2026-08-28

### Changed

- Expanded the wordlist to include new project-specific terminology, abbreviations, and common words, enabling better spell checking and linting accuracy for technical documentation and code comments, particularly for current workflows. [e4ca8fb5](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/e4ca8fb5a9fabad13bff4125714cf86ce71c26e7)

## [8.0.0] - 2026-08-28

### Removed

- Simplified the fake_summarize function in a test by removing an unused content parameter, clarifying the test's intent without affecting test behavior or coverage. [8e17676c](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/8e17676ca92bbead0181c9827e1dbdc7d218e75c)

## [7.10.0] - 2026-08-28

### Added

- Expanded the changelog with detailed entries for all releases from 7.2.1 to 7.9.2, documenting added features, optimizations, and dependency updates, which improves traceability and helps users understand the project's evolution. [6446470e](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/6446470efbfffc03c6ca26cb371efdfa312f36d7)

## [7.9.2] - 2026-08-28

### Changed

- Clarified and streamlined the documentation to improve user discoverability and experience by providing more comprehensive guides and explanations on advanced features, removal steps, and configuration options. [78152d64](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/78152d6462d00fa23e66bbf9f789ea9e18459391)

## [7.9.1] - 2026-08-28

### Changed

- Optimized the pre-commit hook to execute in a consistent and isolated Python environment, reducing dependency conflicts and improving reproducibility across different developer setups. [e11c1fae](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/e11c1faef258695d3530bd274cd424d5a8536c1a)

## [7.9.0] - 2026-08-28

### Added

- Improved diff summarization preserves actionable context for human reviewers by labeling summaries by file path and skipping low-signal files, reducing hallucinated or omitted changes. [211c0af4](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/211c0af443982c1eedbd62b6e389354408dcb7ee)

## [7.8.0] - 2026-08-27

### Added

- Automated release management has been enabled, streamlining the release process with consistent changelog formatting and generating GitHub releases with the latest changelog section as release notes. [8c2cfee1](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/8c2cfee177b637c9483d9ce691648872a04dccbb)

## [7.7.1] - 2026-08-27

### Changed

- Upgraded several pre-commit hooks and Python dependencies to their latest compatible versions, ensuring continued support for new Python versions and features. [e08d4d89](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/e08d4d89be00fdbde8167b1e8eeb854783bc950f)

## [7.7.0] - 2026-08-27

### Added

- Enabled a map-reduce summarization chain for oversized diffs to automatically shrink them before falling back to the oversized diff warning, improving usability for large diffs and reducing manual intervention. [3ba8c5f6](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/3ba8c5f6c60f18601a5e674bb73b776f2b4bb375)

## [7.6.1] - 2026-08-21

### Changed

- Simplified the ignore array in the .jscpd.json file to a single line, improving readability and consistency with the rest of the file. [d6648537](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/d6648537015d1aa8e1e87c919646fd8f7132bfcf)

## [7.6.0] - 2026-08-21

### Added

- Optimized code duplication checks by excluding Markdown files, reducing noise in reports and focusing analysis on source code without impacting build or runtime behavior. [06e7574d](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/06e7574d5e403e90db7b89b77dec02eee68ae6b7)

## [7.5.0] - 2026-08-21

### Added

- Optimized textlint checks to exclude irrelevant files, improving the signal-to-noise ratio in linting results by focusing on relevant documentation and source files. [b82e1c59](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/b82e1c59226893b0d1de9adffc59e2bda83331a2)

## [7.4.1] - 2026-08-21

### Changed

- Dependencies were updated to their latest versions, including uv and aiohttp, to improve performance and compatibility. [71334585](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/71334585f40f1b5931e21ffe574ebbb0730f0e5a)

## [7.4.0] - 2026-08-21

### Added

- Enabled project sponsorship links, allowing users to support ongoing development via GitHub Sponsors and Buy Me a Coffee, with no functional changes to the codebase. [12d32ad0](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/12d32ad028cef66d695bc6f702e62168edd19e57)

## [7.3.0] - 2026-08-18

### Added

- Optimized LLM prompts by applying Headroom prompt compression, reducing token usage and improving efficiency, and introduced metrics to track token savings and requests. [f8446a60](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/f8446a60634d0f159f05f5af45f9e43bff403c3d)

## [7.2.5] - 2026-08-18

### Changed

- Optimized documentation for advanced usage, provider switching, and large-diff handling by adding a new explanation for Headroom prompt compression, updating the "How it works" article, clarifying installation instructions, and expanding configuration options. [cf0a7a13](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/cf0a7a13903f0305bee2913834f1c0cfe27344bf)

## [7.2.4] - 2026-08-15

### Changed

- Enhanced the readme to provide a clear and compelling rationale for using AI Prepare Commit Message, highlighting its benefits of saving time, improving consistency, and streamlining integration with Git workflows. [125a6ebb](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/125a6ebb328cf117601d2f692ed352e4824045a5)

## [7.2.3] - 2026-08-15

### Changed

- Modernized versions files to reflect the latest dependencies, including aiohttp, aiosignal, and uv, requiring users to update their versions accordingly. [052c79b9](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/052c79b99ee8cca6e841e0e610d6bf9500a9f2de)

## [7.2.2] - 2026-08-12

### Changed

- Expanded the custom dictionary to improve spell checking accuracy and support for project-specific terminology, introducing new terms and updating capitalization for several entries without introducing breaking behavior or requiring migration steps. [c81f7449](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/c81f7449d4298dd496197334c8d956302be2d3ea)

## [7.2.1] - 2026-08-12

### Changed

- Expanded the changelog to provide detailed release history, reorganizing sections for clarity and completeness, and restoring missing entries for patch versions. [3e89d8f9](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/3e89d8f93eb0f2373e846306865011f63a765755)

## [7.2.0] - 2026-08-12

### Added

- Enabled automatic textlint integration with the terminology rule for consistent terminology across documentation and code comments, eliminating the need for sudo in node_modules cleanup and streamlining formatting steps. [49fc4ffb](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/49fc4ffb239c7380f7d89f3a73ca80bba61fd95c)

## [7.1.0] - 2026-08-06

### Added

- Enabled detailed changelog entries for versions 7.0.1, 7.0.0, 6.6.0, 6.5.2, 6.5.1, 6.5.0, and 6.4.1, documenting improvements in spell checking accuracy, codespell configuration, linter integration, navigation fixes, dependency upgrades, and wordlist expansion. [11de1dd4](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/11de1dd4511da304d20183972335710324c18bf7)

## [7.0.1] - 2026-08-06

### Changed

- Optimized spell checking accuracy by refining the custom wordlist to exclude common false positives and ensuring relevant files are scanned without introducing any breaking behavior or API changes. [c33cc8ce](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/c33cc8ce500b619b15f396359efa27e4436ecc50)

## [7.0.0] - 2026-08-06

### Removed

- Simplified configuration management by removing redundant custom codespell settings and aligning spell checking with project conventions, allowing for future adjustments via command-line options or a new configuration file if needed. [0475cb08](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/0475cb086cda5f9c4f934770f8c94392df9357c8)

## [6.6.0] - 2026-08-06

### Added

- Enabled more accurate and consistent spell checking during linting by introducing the project's customized codespell configuration to the linter workflow and Makefile. [e259f6af](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/e259f6afd31c7949f66b72fd972e5c75a175663b)

## [6.5.2] - 2026-08-06

### Changed

- Corrected the configuration reference link in tutorials to ensure navigation accuracy for users following the documentation without requiring any migration steps or changes to API or CLI contracts. [c154f82a](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/c154f82a3163425dbd5567848e1c60aeb0339128)

## [6.5.1] - 2026-08-06

### Changed

- Upgraded several GitHub Actions and pre-commit hooks to their latest versions addressing security advisories and benefiting from upstream bugfixes resulting in improved performance and compatibility with recent language and formatting standards without introducing any breaking changes. [f7184842](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/f7184842d0116f441e9033501f3861c4bc6ceb52)

## [6.5.0] - 2026-08-06

### Added

- Expanded the wordlist for validation and testing scenarios by introducing new entries including acb, bafc, beh, dca, Dockerfile, and fbb without modifying existing ones. [5d398bfa](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/5d398bfafee427bdeef33946b3a254e135836f97)

## [6.4.1] - 2026-08-06

### Changed

- Optimized spell checking by expanding the codespell skip list to exclude irrelevant files and updating the changelog with new release entries for versions 6.4.0, 6.3.2, 6.3.1, and 6.3.0 to reflect recent improvements to spell checking, branding consistency, and workflow automation. [40fe6237](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/40fe62379c17e47c19e0805b5c471d02875d20aa)

## [6.4.0] - 2026-08-06

### Added

- Enabled exclusion of CHANGELOG.md from spell checks to prevent false positives and reduce noise in CI results due to intentional spelling variations or external content. [8d439379](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/8d4393794546e55d24e7afe87dca5f2f34919506)

## [6.3.2] - 2026-08-06

### Fixed

- Stabilized the changelog's branding and documentation standards by standardizing the capitalization of tool names throughout the document. [7828ba55](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/7828ba55399f5c67e212bafc28d9bb13fd45423b)

## [6.3.1] - 2026-08-06

### Changed

- Automated pull request creation and Dockerfile updates now successfully complete due to resolving permission issues caused by insufficient permissions with the switch to WORKFLOW_TOKEN as an environment variable. [f3acb649](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/f3acb649be0034114108459727e3b47061388ea1)

## [6.3.0] - 2026-08-06

### Added

- Enabled more accurate spell checking and linter results by expanding the wordlist to include project-specific terms, library names, configuration file extensions, and common abbreviations. [856b2a82](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/856b2a821786804fbb3009dd272960019a85e92b)

## [6.2.0] - 2026-08-06

### Added

- Introduced a comprehensive CHANGELOG.md file that tracks all notable changes, additions, removals, and fixes throughout the project's lifetime following the Keep a Changelog format and adhering to Semantic Versioning. [733c2f9f](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/733c2f9f8deee495520539b681adf6812daf066a)

## [6.1.3] - 2026-08-05

### Changed

- Stabilized GitHub Action workflow updates by introducing a dedicated function for resolving commit hashes and explicitly handling exceptions and pinned actions. [71ed1bdb](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/71ed1bdb34a6184e23a0f1749f42d1d05b691e36)

## [6.1.2] - 2026-08-05

### Changed

- Streamlined scheduled dependency updates by enabling concurrent runs and utilizing latest major action versions to ensure fresh environments and improved reliability. [48baa307](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/48baa30765b8ecf6cebe5bc7d6974c7d0bfd1f60)

## [6.1.1] - 2026-08-04

### Changed

- Upgraded multiple dependencies to their latest versions, addressing bugfixes, security patches, and new features while ensuring compatibility with upstream improvements and maintaining project stability without introducing breaking changes. [5da4f2a8](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/5da4f2a8922f53ff090e81f06f1dc22bfc9e35db)

## [6.1.0] - 2026-08-04

### Added

- Warns developers of oversized diffs that exceed LLM provider limits, skipping unnecessary API calls and providing clear feedback instead of unclear errors or empty messages. [89dd13f9](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/89dd13f9fd30910403b478521074767673a19bee)

## [6.0.1] - 2026-07-28

### Changed

- Simplified workflow files for GitHub Actions to suppress line-length warnings from yamllint on long lines and removed outdated guides in the `docs/guides/` directory, suggesting a documentation restructuring or migration. [8adbb901](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/8adbb9015eacfbb165d41a51c88ee897230fffb8)

## [6.0.0] - 2026-07-24

### Removed

- The conditional check for an empty commit_hash variable now correctly handles whitespace and unset values without potential misbehavior due to double quotes. [a1f542af](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/a1f542afe2270a2225147651f01e15fe916b56b8)

## [5.4.3] - 2026-07-24

### Changed

- Simplified internal test structure and callback configuration to improve maintainability without altering functional behavior. [21a72d69](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/21a72d69d09b010e524eff68b54295a379523ff8)

## [5.4.2] - 2026-07-24

### Changed

- Dependencies were updated to include aiohttp version 3.14.3 and other dependencies like annotated-types and anyio, requiring no breaking behavior or API changes but possibly necessitating migration steps for users. [d36dbc3b](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/d36dbc3bafadd8d89522b3f6cb5bc26277a5687a)

## [5.4.1] - 2026-06-18

### Changed

- Updated Python dependencies to versions 3.14.1 for aiohttp and 4.14.0 for anyio, requiring potential migration steps from users relying on prior package versions. [36b90605](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/36b906055bc054b4f0e7e7488781fcd786ca37aa)

## [5.4.0] - 2026-06-18

### Added

- Enabled better spell checking in documentation and code comments by incorporating 'nav', 'walkthrough', and 'walkthroughs' into the project's wordlist without introducing any breaking behavior or migration requirements. [d24b7bed](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/d24b7bed8136a6695ba20c3a1297b039038562b4)

## [5.3.1] - 2026-06-18

### Changed

- Modernized documentation structure for improved user experience by replacing outdated sections and categories with more descriptive and navigable ones. [543c78b1](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/543c78b1c5339e9c591eea6a8b78a1e611e6297f)

## [5.3.0] - 2026-06-18

### Added

- Optimized the CLI to include retry logic for generating commit messages and enabled Headroom prompt compression with LiteLLM when available. [52e93b8e](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/52e93b8ece6f917eca6e84080aa86dccb55a3a8f)

## [5.2.0] - 2026-06-05

### Added

- Improved the AI assistant's commit message prompt to provide explicit guidance on using semantic line breaks, ensuring each sentence appears on its own line and long sentences are split at natural clause boundaries, thereby enhancing readability and consistency of generated commit messages. [2f9edb3f](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/2f9edb3fdb1163c036f0e100e4f136fcc4071a44)

## [5.1.0] - 2026-06-05

### Added

- BREAKING: Modernized the commit message prompt to include "revert" and "style" types and refined guidelines for better clarity and consistency, requiring updates to existing commit message validation logic due to a breaking change that may affect users' commit message validation processes. [53b94c6f](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/53b94c6f6578c4b4eae4ec685922c671381d639d)

## [5.0.4] - 2026-06-05

### Fixed

- Resolved transient network errors in production by increasing the default maximum attempts for retries from 3 to 5, aligning with observed failure rates and reducing false-positive alerts. [6017f17b](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/6017f17bdf75bda958ea9ad99dec12f866a211e1)

## [5.0.3] - 2026-06-04

### Changed

- Updated aiohttp to 3.14.0 to remediate Trivy-reported CVEs in CI builds without introducing any breaking behavior or API changes. [9eaf6485](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/9eaf64854f25b130d5cbf261e9b3d52b5603fd92)

## [5.0.2] - 2026-05-22

### Changed

- Enabled mypy lint runs to successfully complete even in cases where PyYAML type stubs are missing by allowing the import of YAML with a specific ignore comment. [63044b79](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/63044b7965322724c291fa7f24fea3c18bd44499)

## [5.0.1] - 2026-05-17

### Changed

- Updated dependencies to latest versions including aiohttp 3.13.5 without introducing any breaking behavior or requiring migration actions. [d284aab0](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/d284aab0b452c7f83ca64601f90ba8357f572f76)

## [5.0.0] - 2026-05-17

### Removed

- Simplified the readme by removing redundant documentation about project documentation location to avoid duplication of information and improve clarity. [164e9f32](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/164e9f32c65e3dddc5f2c6ce4e52f19f251574f3)

## [4.1.0] - 2026-05-17

### Added

- Enabled interactive confirmation for generated commit messages by prompting users to accept the message before writing it unless the --auto-approve flag is set or the AI_PREPARE_COMMIT_AUTO_APPROVE environment variable is present. [f233a154](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/f233a1542afcfe05e9a8b64fcdde4b532485607b)

## [4.0.2] - 2026-05-17

### Changed

- Updated the wordlist used for spelling and linting checks to include new terms such as "chmod", "cp", "symlink", and "Lifecycle" which were reordered for consistency with existing entries like "OpenStack". [6f54e1a8](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/6f54e1a8fb4f697524aa6c02118ed9bfe687b600)

## [4.0.1] - 2026-05-17

### Changed

- Modernized type hints and path management by adopting pathlib.Path and built-in generics for improved readability and consistency, without introducing breaking changes that require migration steps. [7a0757ec](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/7a0757ec42395f654c812258a7d942367ed7eb32)

## [4.0.0] - 2026-05-17

### Removed

- Simplified the formatting process by removing pyink and relying on black, isort, and ruff to eliminate redundancy and potential conflicts between formatters. [ec089db4](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/ec089db412e5acd360a2da0c6246755d1023a618)

## [3.0.1] - 2026-05-17

### Changed

- Stabilized comprehensive Python coding standards by introducing a new instructions document that outlines style guidelines, formatting conventions, type annotations, docstrings, testing practices, and idiomatic usage, referencing Raymond Hettinger's best practices. [6ad20eab](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/6ad20eab4265722b3db9eab0d584d084d1c008be)

## [3.0.0] - 2026-05-17

### Removed

- Simplified repository configuration and documentation by eliminating obsolete instructions for GitHub Copilot and SemBr prompts from repository-specific Markdown files, reducing maintenance overhead and avoiding confusion about current project workflows and requirements. [762f9b47](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/762f9b47fa6d007e387078504152ec24adda7ada)

## [2.15.0] - 2026-05-17

### Added

- Enforced project quality gates for contributors by introducing required linting and formatting checks via make lint and make fmt commands that must be addressed before finalizing changes. [77063f6d](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/77063f6d1bf9753cf3a4d1eb2ee4bb4cf3f940cf)

## [2.14.0] - 2026-05-17

### Added

- Enabled mandatory testing for Python changes by formalizing test requirements in documentation to ensure high standards of code integrity through rigorous testing. [4967f5f0](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/4967f5f032fcc18032e8537e5eb41ebc8d23b4db)

## [2.13.0] - 2026-05-17

### Added

- Enabled semantic line breaks in Markdown files to improve editability and consistency by specifying safety constraints and output style expectations while preserving rendered output and meaning. [84a88415](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/84a88415530917de490617896ffd15b3b4f3845d)

## [2.12.3] - 2026-05-17

### Changed

- Simplified and modernized documentation structure to improve discoverability and maintainability, providing clear entry points for learning, doing, and reference through the reorganized docs/ directory on GitHub Pages. [57091f79](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/57091f7969ffd27d5260ee3524391a52322af940)

## [2.12.2] - 2026-05-17

### Changed

- Updated pre-commit configuration to leverage the maintained markdownlint-cli for better compatibility and ongoing support by switching from the deprecated Ruby gem and adopting a more flexible configuration approach via markdownlint config files or CLI options. [18996f52](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/18996f52f55a352b9d3344d4f1dedb6966e65483)

## [2.12.1] - 2026-05-17

### Changed

- Refined the AI-powered Git hook's commit message generation prompt to align with OpenStack best practices, requiring users to write commit messages that follow Conventional Commits and OpenStack guidelines by focusing on primary behavior changes and providing clear explanations. [ff92e528](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/ff92e52823533d4f5b61f5fb8b935b66c32666fa)

## [2.12.0] - 2026-05-17

### Added

- Enforced strict adherence to Conventional Commits syntax for user-generated commit messages by updating the commit message prompts and validation checklist. [be13b69b](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/be13b69be39dac83d2b1849ff98612fa222fcddf)

## [2.11.6] - 2026-05-08

### Fixed

- Resolved sensitive WORKFLOW_TOKEN exposure by securely passing it through environment variables in GitHub Actions workflows. [57ffd140](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/57ffd1405924df2aa264e5930881c26a87461be7)

## [2.11.5] - 2026-05-08

### Fixed

- Resolved zizmor secrets-outside-env warnings and CVEs in GitPython by upgrading it to version 3.1.50 and adding the versions-update environment variable to the check-versions job. [1b2c93a9](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/1b2c93a903e64c73485486b0abf51144f6aff2bd)

## [2.11.4] - 2026-05-01

### Changed

- Resolved CVE-2026-28684 by upgrading python-dotenv to its latest version, ensuring the project's dependencies are secure and up-to-date with no breaking changes required for users. [0dd22039](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/0dd22039e00b2d626d73a752f5aad511e38b4ed2)

## [2.11.3] - 2026-04-24

### Changed

- Standardized GitHub Actions workflows to ensure consistent pinned versions across lint, spell check, and update tasks while preserving repository-specific behavior. [de95b380](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/de95b380b86dba1b926b301b44782e44acca126f)

## [2.11.2] - 2026-04-11

### Fixed

- Resolved formatting issues in copilot-instructions.md to improve readability and maintainability for users following these instructions. [86f73a73](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/86f73a73593d9dae19d23c37cb4d7bf8210d44c0)

## [2.11.1] - 2026-04-02

### Changed

- Updated dependencies to version 3.13.5 for aiohttp, 4.13.0 for anyio, 26.1.0 for attrs, and left beautifulsoup4 at 4.14.3 unchanged. [8427073b](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/8427073bce746c63560ead82a1cd27a0d34b420e)

## [2.11.0] - 2026-04-02

### Added

- BREAKING: Enabled finer-grained control over logging verbosity by introducing a --log-level option that replaces the --verbose flag and accepts DEBUG, INFO, WARNING, ERROR, and CRITICAL levels, requiring users to update their pre-commit configs and documentation. [b39ae713](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/b39ae7133afd8011f2568a0192c47246d6f67458)

## [2.10.0] - 2026-04-02

### Added

- Introduced support for GitHub models by allowing users to configure the LITELLM_PROXY_MODEL environment variable for models like GitHub Copilot or GPT-4 without breaking any existing behavior. [b02506a2](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/b02506a2c57e723eb7123f295eaea2cfa9e5356f)

## [2.9.0] - 2026-04-02

### Added

- Enabled repository maintainers to guide developers in generating high-quality code through the introduction of copilot instructions that outline Pythonic best practices and pre-commit requirements. [05076ec3](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/05076ec3b7f3a7cc030b1bb589f313fa3c8871f7)

## [2.8.0] - 2026-04-02

### Added

- Enabled a timeout for LLM calls in the commit message generation process to prevent model timeouts and allow fallbacks when necessary. [ad1b281c](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/ad1b281cdcffc15c960669a6c5f1c5d5cd4e47e9)

## [2.7.6] - 2026-03-30

### Changed

- Updated super-linter to v8.5.0 and replaced archived action technote-space/get-diff-action with a native Git diff step to resolve template injection issues and hardened CI workflows against vulnerabilities in Python packages. [d0137355](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/d0137355f835bb4a1fd1d18a77106c97e93e2a09)

## [2.7.5] - 2025-12-11

### Changed

- Updated dependencies for uv, aiohttp, and other packages to their latest versions available on PyPI, providing users with access to the newest features and bugfixes in these libraries. [3daa7bfd](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/3daa7bfddb8023c82528bb786ee2be3b6d34cef3)

## [2.7.4] - 2025-12-12

### Changed

- Upgraded versions of several dependencies to their latest available releases, including ruff 0.14.9, openai 2.11.0, huggingface-hub 1.2.2, litellm 1.80.9, and urllib3 2.6.2. [57fd05f5](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/57fd05f556172ea9e380e404c3fa76ce5f492f0a)

## [2.7.3] - 2025-12-08

### Changed

- Updated versions files to reflect the latest available dependencies on PyPI, including added constraints for Python 3.12 and earlier, requiring potential migration steps from users with customized dependencies. [a734128e](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/a734128efe0cda973fdfe1c689cf3872ec666702)

## [2.7.2] - 2025-12-07

### Changed

- Updated actions/checkout to version 6.0.1 in GitHub workflows, allowing existing configurations to remain compatible without requiring manual intervention for the minor version bump. [b290ac40](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/b290ac40527a04280263d8967c36743a290a1010)

## [2.7.1] - 2025-12-05

### Changed

- Enabled GitHub Actions for the project's CI workflow to utilize latest versions of several actions including Markdown link check, super-linter validation, and AI analysis thereby resolving linter failures and providing improved log analysis capabilities. [4b0f4dc0](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/4b0f4dc00f617e84300a173c5f31a258d151950f)

## [2.7.0] - 2025-12-05

### Added

- BREAKING: Enabled explicit control over pre-commit validation by adding `VALIDATE_PRE_COMMIT` to the list of environment variables set to `"false"`, making it clear that this step is disabled in the build process with no migration steps required and no change to the API or CLI contract. [88bc3cb5](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/88bc3cb5dbcdf6431558341626181f983e68ed49)

## [2.6.0] - 2025-12-05

### Added

- Enabled developers to generate completions compatible with LLaMA API by introducing the necessary parameters for temperature, max tokens, and num context. [a77787c4](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/a77787c481f8e1416ebc0c3e10861428ada0052f)

## [2.5.2] - 2025-12-05

### Changed

- BREAKING: Optimized commit message generation for diffs by leveraging large language models to produce more accurate and context-specific messages. [64238dbd](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/64238dbd83a575e5af22eb75bd7e6a6d05b0c8d0)

## [2.5.1] - 2025-12-01

### Changed

- Updated dependencies to versions 6.0.0 for actions/checkout, 6.1.0 for both actions/setup-go and actions/setup-python, 8.3.0 for super-linter/super-linter, 7.1.4 for astral-sh/setup-uv, and 0.14.7 for ruff. [dddad42f](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/dddad42f8ac875ea4ca4aa2bb19521f7121ded54)

## [2.5.0] - 2025-11-28

### Added

- Introduced six new AI-related terms to the wordlist for improved filtering and matching capabilities in the application, without introducing any breaking behavior, API changes, or security concerns. [cd01dd06](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/cd01dd067c5cfb0fd9fc21a5df1855b18e7bf266)

## [2.4.0] - 2025-11-28

### Added

- Enforced project-wide coding style consistency by introducing an .editorconfig file that standardizes indentation to 4 spaces and ignores style rules within the .tox directory. [21ceed33](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/21ceed330843536c93e83160adfe1daaf3485bc0)

## [2.3.2] - 2025-11-28

### Changed

- Clarified installation instructions for the AI-powered Git hook to simplify integration into users' workflows by specifying configuration options via environment variables and .pre-commit-config.yaml file. [41697fe2](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/41697fe21da0aa4f0181a42b0a6b40636f2903c5)

## [2.3.1] - 2025-11-28

### Changed

- Modernized pre-commit configuration to utilize latest versions of hooks including Pre-Commit, YAML formatter, Black, Isort, Pyupgrade, and Ruff which may require users to adapt to new configurations. [5dcbb58b](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/5dcbb58bd172cf516da62f59b287d6df4be4d2dc)

## [2.3.0] - 2025-11-28

### Added

- Enabled automatic version updates for GitHub Actions by synchronizing commit hashes used in workflows with their respective upstream repositories. [a94b61ef](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/a94b61efd2b28612ce5f31e8f14f1a64ebc95b98)

## [2.2.1] - 2025-11-28

### Fixed

- clarified commit message templates to emphasize clear explanations, single logical changes per commit, and proper use of breaking change indicators and semantic line breaks for improved readability and consistency in generated messages. [1ed1e449](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/1ed1e4499de29adf7feeb3256fc3b62339b61312)

## [2.2.0] - 2025-11-28

### Added

- Enabled high-quality Git commit messages that follow Conventional Commits specification, Google-style, and OpenStack best practices by default for newly generated commits, ensuring clarity, maintainability, and compliance with SemBr rules without modifying existing commit history. [b90eb9d8](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/b90eb9d83ef52ef36866f400e72ba1340f3aa6cb)

## [2.1.2] - 2025-11-28

### Fixed

- BREAKING: Stabilized error handling for invalid flags to provide a single user-friendly error message, requiring updates to existing usage due to the changed error message format. [490d3131](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/490d31316956a82d1465d74859953e7b0ec23c1b)

## [2.1.1] - 2025-11-28

### Changed

- Simplified client interactions by replacing the outdated /v1/legacy endpoint with the modern and consistent /v2/current endpoint throughout the system. [98263a8f](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/98263a8fd26d5399ce3424369547345d4086126b)

## [2.1.0] - 2025-11-27

### Added

- Enabled explicit listing of repositories in the .wordlist.txt file structure, requiring no breaking changes or API updates but potentially affecting workflows reliant on the previous organization. [c0ba432d](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/c0ba432d36a1a3cddeb56237267d061742b472ca)

## [2.0.6] - 2025-11-27

### Changed

- Improved package discovery for `setuptools` and optimized prompt file path resolution to enhance compatibility and flexibility in various project structures. [507c9dc0](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/507c9dc0a2bb2b99a823f697040bec1e30f20b18)

## [2.0.5] - 2025-11-27

### Changed

- Enabled automated preparation of commit messages using an AI model through the addition of a new pre-commit hook to the repository's configuration. [4bae3077](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/4bae3077c6b49d4ab7355db4a614c18aa4b959de)

## [2.0.4] - 2025-11-27

### Changed

- The prepare-commit hook in the .pre-commit-hooks.yaml file now uses the prepare-commit entry instead of ai-prepare-commit. [e1fda3d3](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/e1fda3d307234dd12d0eb9161007ab6bd89fba37)

## [2.0.3] - 2025-11-27

### Fixed

- The pylint issues were resolved by simplifying and optimizing the codebase, resulting in no breaking behavior, API changes, or security impacts. [710e1be1](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/710e1be1b2f9f995284092a9df19c097d87a99bb)

## [2.0.2] - 2025-11-27

### Fixed

- The test suite was stabilized by skipping an unused issue from test_git.py to prevent unnecessary testing, which simplifies the test environment without affecting API or CLI contracts. [f60f276c](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/f60f276c90177cf3949aa3f857b5ea8829e82e4d)

## [2.0.1] - 2025-11-27

### Fixed

- Resolved compatibility issues with the latest library version by updating the test suite to ensure correct operation across versions. [fde4d3f2](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/fde4d3f25364aaf24098ba1d15b9d5974caf57ea)

## [2.0.0] - 2025-11-27

### Removed

- The wordlist used for GitHub repository checks has been simplified by removing the term YAML. [8b6d0f44](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/8b6d0f4474989bb64efb32b2fe7ddc939acc7171)

## [1.3.8] - 2025-11-27

### Changed

- Test coverage has been significantly enhanced by introducing comprehensive test cases for various edge conditions and system behaviors in the GitRepository and LanguageModel classes. [6cbd32e4](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/6cbd32e4cec2ded6e3675b53c5d6a62fb71055f6)

## [1.3.7] - 2025-11-27

### Changed

- Enhanced the project's readme file with additional metrics and badges to improve its appearance and informational value for users. [d9addc43](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/d9addc430247f24ff0465e681122471d994e0d56)

## [1.3.6] - 2025-11-27

### Changed

- Enabled strict enforcement of consistent coding standards across the project by introducing a linter workflow that checks lines of code, external links, and syntax using super-linter, Isort, Black, and RUFF tools. [7fe98a92](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/7fe98a920af32c069592e1936b679a85d030c4a8)

## [1.3.5] - 2025-11-27

### Changed

- Simplified generation of commit messages by integrating LiteLLM-style API functionality into a single file, eliminating the need for separate modules and enabling more streamlined interaction with models. [fb1ecda1](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/fb1ecda171e4ae0dbe7b0e66f4817c2741b4ffc8)

## [1.3.4] - 2025-11-27

### Changed

- Optimized the AI prepare commit message module to improve its usability by enabling debug logging through an optional CLI flag and simplifying prompt message management via YAML files. [610618d4](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/610618d451f0c0d7e1563a5b027285ad8bbe6dbd)

## [1.3.3] - 2025-11-27

### Changed

- Enabled spell checking for contributors by configuring GitHub Actions and updating project dependencies to enforce accurate documentation and code submissions. [294784a6](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/294784a6ae3be40394a3e6b5a8643cd5b453b504)

## [1.3.2] - 2025-11-26

### Changed

- Enabled formatting and linting tools through a new Makefile command and pyproject.toml dependency group, simplifying codebase maintenance by introducing automated checks for consistency and style. [738d0c59](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/738d0c5999d472231c3adbfd48f3cbdeef64b901)

## [1.3.1] - 2025-11-26

### Changed

- Optimized the project's readme to provide improved readability and structure through semantic line breaks according to the SemBr specification without altering rendered appearance or interpretation. [c79b4864](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/c79b4864ce80855cffbf9bb1fa53185230eabf33)

## [1.3.0] - 2025-11-26

### Added

- Enabled automated formatting checks for readme files during pre-commit processing, excluding line length restrictions to improve readability without requiring any migration steps or breaking changes. [6737e7a2](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/6737e7a2a9d2cff85614bab52d0de52a6e02ba4d)

## [1.2.0] - 2025-11-26

### Added

- Enabled multi-language development environments for Node, Python, Ruby, and UV projects through the introduction of .devcontainer.json configuration files, which require increased host machine CPU and memory resources to support efficient development workflows. [eda7d6cb](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/eda7d6cbb66560e65a18eec15534402395f83e7f)

## [1.1.0] - 2025-11-26

### Added

- Enabled automatic formatting of Python files using Black, Isort, Pyupgrade, Ruff, and Ruff-Format tools before each commit, ensuring consistent and readable code across the project. [068eb68f](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/068eb68f7eda4e6fa704d13c414fa2556667f925)

## [1.0.0] - 2025-11-26

### Added

- Enabled AI-based generation of Git commit messages through the introduction of custom hooks and configuration files to manage environment variables and cache directories. [842d6be8](https://github.com/electrocucaracha/ai-prepare-commit-msg/commit/842d6be81901b7df7c53ed030f87e60e1141508e)
