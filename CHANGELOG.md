# Changelog

[![SemVer 2.0.0][📌semver-img]][📌semver] [![Keep-A-Changelog 1.0.0][📗keep-changelog-img]][📗keep-changelog]

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog][📗keep-changelog],
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html),
and [yes][📌major-versions-not-sacred], platform and engine support are part of the [public API][📌semver-breaking].
Please file a bug if you notice a violation of semantic versioning.

[📌semver]: https://semver.org/spec/v2.0.0.html
[📌semver-img]: https://img.shields.io/badge/semver-2.0.0-FFDD67.svg?style=flat
[📌semver-breaking]: https://github.com/semver/semver/issues/716#issuecomment-869336139
[📌major-versions-not-sacred]: https://tom.preston-werner.com/2022/05/23/major-version-numbers-are-not-sacred.html
[📗keep-changelog]: https://keepachangelog.com/en/1.0.0/
[📗keep-changelog-img]: https://img.shields.io/badge/keep--a--changelog-1.0.0-FFDD67.svg?style=flat

## [Unreleased]

### Added

### Changed

- [kc] kettle-jem/prepare: updated 22 project files since the last release:
  - configuration (1)
  - dependencies (21)

- [kc] kettle-jem/template: updated 38 project files since the last release:
  - code and tests (1)
  - dependencies (9)
  - documentation (1)
  - other (6)
  - workflows (21)

### Deprecated

### Removed

### Fixed

### Security

## [1.0.8] - 2026-10-21

- TAG: [v1.0.8][1.0.8t]
- COVERAGE: 100.00% -- 16/16 lines in 3 files
- BRANCH COVERAGE: 0.00% -- 0/0 branches in 3 files
- 85.71% documented

### Changed

- [kc] kettle-jem/template: updated 42 project files:
  - dependencies (11)
  - documentation (2)
  - other (3)
  - workflows (26)
- [kc] kettle-jem/prepare: updated 17 project files:
  - configuration (1)
  - dependencies (16)

### Fixed

- license-eye workflow: make the `standard` gem license override versionless, so dependency bumps no longer break the license check with "standard | Unknown"

## [1.0.7] - 2026-10-01

- TAG: [v1.0.7][1.0.7t]
- COVERAGE: 100.00% -- 16/16 lines in 3 files
- BRANCH COVERAGE: 0.00% -- 0/0 branches in 3 files
- 85.71% documented

### Added

- kettle-jem-template-20260913-001 - Templating now also surfaces a review
  entry in `dependency_conflicts.resolve` when a direct development
  dependency doesn't support one or more of this project's declared
  `engines:` and has no template-managed modular home (e.g. `sqlite3` on
  `jruby`). Review each entry and pick a resolution per the project's own
  engine support needs.

### Changed

- [kc] kettle-jem/prepare: updated 12 project files:
  - dependencies (12)

- [kc] kettle-jem/template: updated 26 project files:
  - code and tests (1)
  - dependencies (4)
  - other (2)
  - workflows (19)

## [1.0.6] - 2026-09-09

- TAG: [v1.0.6][1.0.6t]
- COVERAGE: 100.00% -- 16/16 lines in 3 files
- BRANCH COVERAGE: 0.00% -- 0/0 branches in 3 files
- 85.71% documented

### Added

- kettle-jem-template-20260720-005 - README Support & Community links now
  include RubyForum.
- kettle-jem-template-20260726-001 - Projects now include YARD lint
  configuration and documentation dependencies so documentation issues fail
  before generated docs are refreshed.
- kettle-jem-template-20260727-001 - Spec harness documentation now lists the
  RSpec helpers provided by `kettle-test`.

### Changed

- kettle-jem-template-20260716-002 - Gemspecs now ship fewer repository-only
  files, reducing package noise for downstream packagers.
- kettle-jem-template-20260720-002 - Development Gemfiles now use the released
  `tree_sitter_language_pack` gem 1.13.3 or newer by default.
- kettle-jem-template-20260725-002 - Version specs now use `anonymous_loader` to
  cover `version.rb` without redefining constants, or are removed when version
  specs are not managed for the project.
- kettle-jem-template-20260728-001 - Generated Ruby workflows now use clearer
  setup-ruby-flash planning and can prepare appraisal-only jobs without
  installing the main Gemfile bundle.

- kettle-jem-template-20260801-001 - Generated README gem dashboard links now
  use ClickGems instead of BestGems.

- [kc] kettle-jem/prepare: updated 59 project files:
  - configuration (1)
  - dependencies (57)
  - other (1)

- [kc] kettle-jem/template: updated 81 project files:
  - code and tests (6)
  - configuration (1)
  - dependencies (40)
  - documentation (2)
  - other (13)
  - workflows (19)

### Fixed

- kettle-jem-template-20260720-003 - StructuredMerge Git diff driver config now
  uses the installed `smorg-rb` driver command.
- kettle-jem-template-20260725-001 - Release pull request branches beginning
  with `feature/release` now run JRuby and TruffleRuby workflows.
- kettle-jem-template-20260726-002 - Generated version files now document their
  version namespace and constants, reducing warning-only YARD lint output.
- kettle-jem-template-20260726-003 - Coverage upload steps now treat Coveralls,
  QLTY, and Codecov as optional, so provider outages do not fail CI when local
  coverage thresholds still pass.
- kettle-jem-template-20260728-002 - Generated RuboCop configs now ignore the
  same `gemfiles/vendor/bundle` tree as `.gitignore`, so vendored dependency
  installs are not reported as project lint debt.
- kettle-jem-template-20260728-003 - Generated dep-heads workflows now run
  TruffleRuby jobs with current RubyGems and Bundler, avoiding setup failures
  before the test suite starts.
- kettle-jem-template-20260728-004 - Generated dep-heads workflows now use the
  setup-ruby Bundler install path for direct appraisal Gemfiles, avoiding rv
  lockfile parser failures on Git and path dependencies.
- kettle-jem-template-20260728-005 - VersionGem bootstrap now creates the
  missing canonical version spec when a project only has shim namespace version
  specs.
- kettle-jem-template-20260730-001 - Gemspec package file enumeration now runs
  relative to the gemspec directory, so release package contents stay correct
  even when the gemspec is loaded from another working directory.

- kettle-jem-template-20260801-002 - Generated RSpec helpers now normalize
  managed configuration block bindings structurally, preventing mixed block
  parameter names from producing invalid configuration after a merge.
- kettle-jem-template-20260801-003 - Generated project metadata and
  documentation now normalize configured underscore hostnames to valid
  hyphenated hostnames.
- kettle-jem-template-20260801-004 - Generated organization README logos now
  use GitHub's stable organization avatar endpoint instead of assuming a
  matching Galtzo-hosted asset exists.

- kettle-jem-template-20260802-001 - Devcontainer JSON files now merge as JSONC,
  preserving comments and trailing commas during template updates.

- Exempt behavior-level RSpec suites from unit-spec description and filename conventions by path.

## [1.0.5] - 2026-07-03

- TAG: [v1.0.5][1.0.5t]
- COVERAGE: 100.00% -- 16/16 lines in 3 files
- BRANCH COVERAGE: 0.00% -- 0/0 branches in 3 files
- 57.14% documented

### Fixed

- Package configured license files in gem release file lists.

- Fixed CI bootstrap for non-coverage appraisal bundles and restored the
  Dogfood RuboCop Gradual task/config.

## [1.0.4] - 2026-06-28

- TAG: [v1.0.4][1.0.4t]
- COVERAGE: 100.00% -- 16/16 lines in 3 files
- BRANCH COVERAGE: 0.00% -- 0/0 branches in 3 files
- 57.14% documented

### Added

- Added support for JRuby 10.1 and TruffleRuby 34.0.

### Changed

- Retemplated project metadata and CI/development automation with `kettle-jem` v7.0.0.

### Fixed

- Restored the destination `spec.files` package declaration so the built gem
  includes its `config/**/*.yml` RuboCop configuration files.
- Restored `docs/CNAME` so the generated documentation site keeps its custom domain.
- Corrected misspelled contact metadata to use `galtzo.com`.

## [1.0.3] 2026-06-01

### Added

### Changed

- Updated dependency floors:
  - `rubocop` to `~> 1.84`, `>= 1.84.2`.
  - `rubocop-factory_bot` to `~> 2.28`, `>= 2.28.0`.
  - `rubocop-rspec` to `~> 3.9`, `>= 3.9.0`.
  - `rubocop-rspec-extra` to `~> 0.3`, `>= 0.3.0`.
  - `standard` to `~> 1.54`, `>= 1.54.0`.
  - `standard-rspec` to `~> 0.5`, `>= 0.5.0`.
  - Release and test dependencies to their latest compatible floors.
- Corrected gem metadata to declare the Ruby 3.2 runtime floor that has been implicit since the last major release.

### Fixed

### Removed

## [1.0.2] 2026-06-01

### Added

### Changed

- Load RSpec-family RuboCop extensions through RuboCop's plugin API.

### Fixed

### Removed

## [1.0.1] 2026-05-30

### Added

- Coverage dependency for release specs.

### Changed

- Updated release and documentation dependencies.

### Fixed

### Removed

- rubocop-shopify as a transitive dependency (via rubocop-lts)

## [1.0.0] 2023-04-16

- Initial release

[Unreleased]: https://github.com/rubocop-lts/rubocop-lts-rspec/compare/v1.0.8...HEAD
[1.0.8]: https://github.com/rubocop-lts/rubocop-lts-rspec/compare/v1.0.7...v1.0.8
[1.0.8t]: https://github.com/rubocop-lts/rubocop-lts-rspec/releases/tag/v1.0.8
[1.0.7]: https://github.com/rubocop-lts/rubocop-lts-rspec/compare/v1.0.6...v1.0.7
[1.0.7t]: https://github.com/rubocop-lts/rubocop-lts-rspec/releases/tag/v1.0.7
[1.0.6]: https://github.com/rubocop-lts/rubocop-lts-rspec/compare/v1.0.5...v1.0.6
[1.0.6t]: https://github.com/rubocop-lts/rubocop-lts-rspec/releases/tag/v1.0.6
[1.0.5]: https://github.com/rubocop-lts/rubocop-lts-rspec/compare/v1.0.3...v1.0.5
[1.0.5t]: https://github.com/rubocop-lts/rubocop-lts-rspec/releases/tag/v1.0.5
[1.0.4]: https://github.com/rubocop-lts/rubocop-lts-rspec/compare/v1.0.3...v1.0.4
[1.0.4t]: https://github.com/rubocop-lts/rubocop-lts-rspec/releases/tag/v1.0.4
[1.0.3]: https://gitlab.com/rubocop-lts/rubocop-lts-rspec/-/compare/v1.0.2...v1.0.3
[1.0.2]: https://gitlab.com/rubocop-lts/rubocop-lts-rspec/-/compare/v1.0.1...v1.0.2
[1.0.1]: https://gitlab.com/rubocop-lts/rubocop-lts-rspec/-/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/rubocop-lts/rubocop-lts-rspec/compare/436f8d55bd1f60cf4be17f5cd57021cd3c49a4da...v1.0.0
