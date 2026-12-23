# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Updated `@electerious/eslint-config` to 7.0.0, `@electerious/prettier-config` to 6.0.0, ESLint to 10.17.0, and Prettier to 3.10.3

## [5.0.0] - 2026-10-04

### Changed

- Default AI model changed to `openai/gpt-6-luna`
- Require Node.js >=24.15.0, dropping support for older Node.js versions

## [4.0.0] - 2026-08-16

### Changed

- Default AI model changed from `openai/gpt-4o-mini` to `openai/gpt-5.6-luna`

## [3.1.3] - 2026-07-11

### Changed

- Reduced amount of dependencies by getting rid of `dotenv` in favor of native Node.js functionality

## [3.1.2] - 2026-05-08

### Changed

- Updated dependencies

## [3.1.1] - 2026-03-30

### Changed

- Updated dependencies

## [3.1.0] - 2026-02-14

### Added

- Interactive prompting for undefined variables - the CLI now prompts users to enter values for variables that aren't provided via `--var` flag
- Support for variable descriptions using `{{variable description="Description"}}` syntax - descriptions are displayed when prompting users for input

### Changed

- Chrome crawler now uses more robust error handling for page navigation and content retrieval

## [3.0.0] - 2026-01-23

### Changed

- Environment variables are now prefixed with `HEYI_`
- Chrome crawler timeout reduced from 30 seconds to 8 seconds for faster responses
- Chrome crawler now gracefully handles timeouts by continuing with loaded content instead of failing

## [2.1.0] - 2026-01-15

### Added

- Crawler option (`--crawler`, `-c`) to choose between `fetch` (default) and `chrome` crawlers for fetching URL content
- Support for `CRAWLER` environment variable to set the default crawler
- Chrome crawler using Puppeteer to fetch content from JavaScript-heavy and dynamically rendered pages
- Crawler option support in preset files

## [2.0.0] - 2026-01-13

### Added

- Variable replacement support via `--var` option to replace placeholders in prompts using `{{variable}}` syntax
- Support for multiple variables in a single prompt
- Variable replacement works with both regular prompts and stdin input
- Support for preset files to define reusable configurations with prompts, models, format, schema, files, and URLs

### Changed

- CLI now requires explicit commands - use `heyi prompt "text"` instead of `heyi "text"` and `heyi preset file.json` for preset files

## [1.1.0] - 2025-12-20

### Added

- Support for handling multiple files via the `--file` option in the CLI

## [1.0.0] - 2025-12-18

### Added

- Initial release
