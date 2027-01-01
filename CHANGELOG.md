# Changelog

All notable changes to this project will be documented in this file.

## [1.0.2] - 2027-01-01

### 🐛 Bug Fixes

- Correctly format :empty errors from custom casters

## [1.0.1] - 2026-12-16

### 🐛 Bug Fixes

- Normalize CRLF to LF before tokenizing dotenv files (#112) – by M4aXim
- Treat bare CR as a line ending and strip a leading UTF-8 BOM in dotenv files

## [1.0.0] - 2026-12-13

**First stable version.** The public API is now stable: breaking changes will only come with a new major version. This release removes the deprecated casters and functions, so upgrading from 0.16 takes the migration steps below.

**Default values for empty variables.** With a `?` caster like `:integer?`, `env!/3` now returns the default value when the variable is defined but empty. Before, it returned `nil`. With `PORT=""` in the environment, `env!("PORT", :integer?, 4000)` now returns `4000`. A function given as the default is now also called in that case. Empty variables are common with tools that pass variables through, like Docker Compose with `PORT: ${PORT}` when `PORT` is not set on the host. `env!/2` without a default still returns `nil`. To keep getting `nil` for an empty variable while having a default for an undefined one, use a custom caster:

```elixir
env!("SENTRY_DSN", fn "" -> {:ok, nil}; dsn -> {:ok, dsn} end, "https://…")
```

**Removed casters.** The deprecated casters are removed:

- `:boolean?` → `:boolean`
- `:integer` → `:integer!`
- `:float` → `:float!`

**Removed functions.** The deprecated functions are removed:

- `Nvir.enable_sources/3` → `Nvir.dotenv_enable_sources/3`
- `Nvir.enable_sources/2` → `Nvir.dotenv_enable_sources/2`
- `Nvir.default_enabled_sources/0` → `Nvir.default_dotenv_sources/0`

**Parse error positions.** When an unexpected word follows a value, as in `KEY="hello"world`, the parse error now reports the column where the word starts, not the column where it ends.

### 🚀 Features

- [**breaking**] Use default values for empty variables with ? casters
- [**breaking**] Remove deprecated :boolean? :integer and :float casters
- [**breaking**] Remove deprecated enable_sources/2,3 and default_enabled_sources/0

### 🚜 Refactor

- Remove hidden Nvir.interpolate_var/2 and undeprecate Nvir.cast/2

### 📚 Documentation

- Remove deprecated casters from the guide

### ⚙️ Miscellaneous Tasks

- Limit justfile verbosity on mix.deps
- Setup test excuses

## [0.16.5] - 2026-07-17

### 🐛 Bug Fixes

- Support named pipes as .env files (#87)

## [0.16.4] - 2026-07-06

### 🐛 Bug Fixes

- Reject invalid UTF-8 and NUL bytes in dotenv files and keep file contents out of parse errors

## [0.16.3] - 2026-06-02

### 🐛 Bug Fixes

- Catch parse error on non-assignment lines

## [0.16.2] - 2026-05-10

### 🐛 Bug Fixes

- Catch parse error for unexpected lines starting with non-key characters

## [0.16.1] - 2026-05-03

### 🐛 Bug Fixes

- Fixed conditional loading of files on darwin platforms

### ⚙️ Miscellaneous Tasks

- Remove unused credo skip

## [0.16.0] - 2026-01-21

### 🚀 Features

- Added before_env_set_all hook and support MFA tuples for hooks

### 🐛 Bug Fixes

- Fix error display config reader

## [0.15.0] - 2025-12-11

### 🚀 Features

- New dotenv file parser implementation with 10x speed and error reporting

### 📚 Documentation

- Fix deprecated functions in documentation

### ⚙️ Miscellaneous Tasks

- Fix bad formatting

## [0.14.0] - 2025-11-20

### 🚀 Features

- [**breaking**] Function given as default values to env! now act as lazy defaults

### 📚 Documentation

- Clarify Nvir philosophy about production environment

## [0.13.4] - 2025-10-11

### ⚙️ Miscellaneous Tasks

- Remove runtime false from install instructions for fly.io

## [0.13.3] - 2025-07-03

### ⚙️ Miscellaneous Tasks

- Update Elixir Github workflow (#21)
- CI cache setup (#24)
- Added deps submission

## [0.13.2] - 2025-03-31

### 🐛 Bug Fixes

- Removed usage of readmix in prod environment

## [0.13.1] - 2025-03-28

### 📚 Documentation

- Fixed documentation errors

## [0.13.0] - 2025-03-28

### 🚀 Features

- Only define functions with 'env' in their name for 'import Nvir'

## [0.12.0] - 2025-03-19

### 🚀 Features

- [**breaking**] Removed the :* tag as it was confusing

### 📚 Documentation

- Document dotenv!/env! independence (#16)

## [0.11.0] - 2025-03-14

### 🚀 Features

- Added a hook to change variables before they are set

### ⚙️ Miscellaneous Tasks

- Fix exemples with custom MIX_ENV
- Remove unknown function in docs
- Update dependabot config (#10)
- Refactor collecting sources

## [0.10.2] - 2025-01-31

### 🐛 Bug Fixes

- Fixed parsed when ending with comment without final newline
- Fixed parsed when ending with comment without final newline

## [0.10.1] - 2025-01-17

### 🐛 Bug Fixes

- Trim trailing whitespace on unquoted strings

## [0.10.0] - 2025-01-16

### 🚀 Features

- [**breaking**] Replace override with overwrite and support custom loaders

### ⚙️ Miscellaneous Tasks

- Update dependabot config (#2)
- Basic CI
- Dummy CI change

## [0.9.4] - 2024-11-25

### 🐛 Bug Fixes

- Support old Elixir versions

## [0.9.3] - 2024-11-18

### 🚀 Features

- Default caster is :string

## [0.9.2] - 2024-11-17

### 📚 Documentation

- Document parsed templates

## [0.9.1] - 2024-11-17

### 📚 Documentation

- Added documentation to all functions

### ⚙️ Miscellaneous Tasks

- Added changelog
- README ordering
- Versionning with mix version

## [0.9.0] - 2024-11-17

### ⚙️ Miscellaneous Tasks

- Initialization of the repository
- Added license

