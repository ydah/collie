# Collie

A linter and formatter for Lrama Style BNF grammar files (`.y` files).

<p align="center">
  <a href="https://rubygems.org/gems/collie"><img src="https://img.shields.io/gem/v/collie?style=flat-square&amp;label=gem&amp;color=319e8c&amp;logo=rubygems&amp;logoColor=white" alt="RubyGems version"></a>
  <a href="https://rubygems.org/gems/collie"><img src="https://img.shields.io/gem/dt/collie?style=flat-square&amp;label=downloads&amp;color=4d69af" alt="Total RubyGems downloads"></a>
  <a href="collie.gemspec"><img src="https://img.shields.io/badge/Ruby-3.2%2B-cc342d?style=flat-square&amp;logo=ruby&amp;logoColor=white" alt="Ruby &gt;= 3.2.0"></a>
  <a href="https://github.com/ydah/collie/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/collie/ci.yml?style=flat-square&amp;branch=main&amp;label=CI" alt="CI status"></a>
  <a href="LICENSE.txt"><img src="https://img.shields.io/badge/license-MIT-356aa0?style=flat-square" alt="MIT license"></a>
</p>

<p align="center">
  <a href="https://github.com/ydah/collie/actions/workflows/codeql.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/collie/codeql.yml?style=flat-square&amp;branch=main&amp;label=CodeQL" alt="CodeQL status"></a>
  <a href="https://ydah.github.io/collie/"><img src="https://img.shields.io/badge/website-project-317a66?style=flat-square" alt="Website"></a>
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/changelog-history-626b80?style=flat-square" alt="Changelog"></a>
  <a href="https://github.com/ydah/collie/issues"><img src="https://img.shields.io/github/issues/ydah/collie?style=flat-square&amp;label=issues" alt="Open issues"></a>
  <a href="https://github.com/ydah/collie/actions"><img src="https://github.com/ydah/collie/workflows/CI/badge.svg" alt="CI"></a>
</p>

<p align="center">
  <a href="#installation">Installation</a> · <a href="#quick-start">Quick Start</a> · <a href="#configuration">Configuration</a> · <a href="#development">Development</a> · <a href="#documentation">Documentation</a>
</p>

Collie checks grammar files for common mistakes, formats them consistently, and supports Lrama-specific syntax such as parameterized rules, named references, and inline rules.

## Installation

```bash
gem install collie
```

Or add it to your Gemfile:

```ruby
gem "collie", require: false
```

Collie requires Ruby 3.2 or newer.

## Quick Start

```bash
# Lint files, globs, or directories
collie lint parse.y
collie lint "src/**/*.y"
collie lint grammars/

# Format
collie fmt parse.y
collie fmt --check parse.y
collie fmt --diff parse.y

# Auto-correct supported lint offenses
collie lint -a parse.y

# Inspect rules
collie rules
collie explain DuplicateToken
```

## Configuration

Generate a config file:

```bash
collie init
collie init --profile lrama
collie init --profile strict --path .collie.yml
```

Profiles: `default`, `lrama`, `bison`, `strict`, `minimal`.

Minimal `.collie.yml`:

```yaml
include:
  - "src/**/*.y"
exclude:
  - "vendor/**/*"

formatter:
  indent_size: 2
  max_line_length: 120

rules:
  TokenNaming:
    severity: convention
  LeftRecursion:
    enabled: false
```

## Commands

| Command | Purpose |
| --- | --- |
| `collie lint [OPTIONS] FILES` | Lint grammar files. Supports `--format text\|json\|github\|sarif`, `--fail-level`, `--only`, `--except`, `--stdin`, and `--autocorrect`. |
| `collie fmt [OPTIONS] FILES` | Format grammar files. Supports `--check`, `--diff`, `--config`, and `--stdin`. |
| `collie rules [--format text\|json]` | List available lint rules. |
| `collie explain RULE [--format text\|json]` | Show rule metadata. |
| `collie config-schema` | Print the JSON Schema for `.collie.yml`. |
| `collie tokens FILE` | Print lexer tokens as JSON. |
| `collie ast FILE` | Print the parsed AST as JSON. |
| `collie version` | Print the installed version. |

Run `collie help COMMAND` for all options.

## CI

Use the reusable GitHub Actions workflow:

```yaml
name: Lint Grammar Files

on: [push, pull_request]

jobs:
  lint:
    uses: ydah/collie/.github/workflows/lint.yml@main
    with:
      files: "src/**/*.y"
      config: ".collie.yml"
      fail-on-warnings: true
```

For code scanning integrations:

```bash
collie lint --format sarif parse.y
```

## Development

```bash
bundle install
bundle exec rspec
bundle exec rake
```

## Documentation

- [Tutorial](docs/TUTORIAL.md)
- [Changelog](CHANGELOG.md)

## License

MIT License. See [LICENSE.txt](LICENSE.txt).
