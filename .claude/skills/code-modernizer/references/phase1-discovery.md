# Phase 1: Repository Discovery & Profiling

## Objective

Build a complete technology profile of the repository without making assumptions. Every claim
about the stack must be backed by a file or pattern found in the repo.

## Detection Procedure

### Step 1: Identify Languages

Scan the repo for file extensions and language markers. Use a combination of:

- File extension frequency (e.g., `.py`, `.js`, `.ts`, `.cs`, `.java`, `.rb`, `.go`, `.rs`, `.php`)
- Configuration files that imply a language (e.g., `Cargo.toml` → Rust, `go.mod` → Go)
- Shebang lines in scripts

Produce a ranked list of languages by file count. Distinguish between primary application
languages and auxiliary languages (e.g., shell scripts for CI, SQL for migrations).

### Step 2: Identify Frameworks & Runtimes

Look for framework-specific markers:

| Marker File / Pattern               | Implies                          |
|--------------------------------------|----------------------------------|
| `package.json` with `react`          | React (JS/TS)                    |
| `package.json` with `next`           | Next.js                          |
| `package.json` with `express`        | Express.js                       |
| `requirements.txt` or `pyproject.toml` with `django` | Django (Python)   |
| `requirements.txt` with `fastapi`    | FastAPI (Python)                 |
| `Gemfile` with `rails`               | Ruby on Rails                    |
| `*.csproj` with `Microsoft.NET.Sdk`  | .NET                             |
| `pom.xml` or `build.gradle`          | Java (Maven/Gradle)              |
| `Cargo.toml`                         | Rust                             |
| `go.mod`                             | Go                               |
| `composer.json`                      | PHP (Composer)                   |
| `mix.exs`                            | Elixir                           |
| `pubspec.yaml`                       | Dart/Flutter                     |

This table is illustrative, not exhaustive. Detect whatever is actually present.

### Step 3: Detect Current Versions

Extract version information from:

- Runtime version files: `.node-version`, `.python-version`, `.ruby-version`, `.tool-versions`, `.nvmrc`, `global.json`, `runtime.txt`
- Framework versions from package manifests (e.g., `"react": "^17.0.2"` in `package.json`)
- SDK versions from project files (e.g., `<TargetFramework>net6.0</TargetFramework>`)
- Docker base images (e.g., `FROM node:18-alpine`)
- CI/CD configuration (e.g., `setup-python@v4` with `python-version: '3.9'`)

When version is specified as a range (e.g., `^17.0.2`, `~3.1`), record the range and the
resolved version from the lock file. If no lock file exists, note this as a gap.

### Step 4: Identify Package Manager & Lock Files

Detect which package manager is in use:

| Package Manager | Manifest File        | Lock File                    |
|-----------------|----------------------|------------------------------|
| npm             | `package.json`       | `package-lock.json`          |
| yarn            | `package.json`       | `yarn.lock`                  |
| pnpm            | `package.json`       | `pnpm-lock.yaml`            |
| pip             | `requirements.txt`   | (none standard)              |
| poetry          | `pyproject.toml`     | `poetry.lock`                |
| pipenv          | `Pipfile`            | `Pipfile.lock`               |
| uv              | `pyproject.toml`     | `uv.lock`                    |
| bundler         | `Gemfile`            | `Gemfile.lock`               |
| composer        | `composer.json`      | `composer.lock`              |
| cargo           | `Cargo.toml`         | `Cargo.lock`                 |
| maven           | `pom.xml`            | (none standard)              |
| gradle          | `build.gradle`       | `gradle.lockfile`            |
| NuGet           | `*.csproj`           | `packages.lock.json`         |
| go modules      | `go.mod`             | `go.sum`                     |

Record: which manager, whether a lock file exists, and whether the lock file is committed
to version control (check `.gitignore`).

### Step 5: Identify Build System & CI/CD

Look for:

- Build scripts: `Makefile`, `Rakefile`, `Justfile`, `Taskfile.yml`, `build.sh`
- CI/CD configs: `.github/workflows/*.yml`, `.gitlab-ci.yml`, `Jenkinsfile`, `.circleci/config.yml`, `azure-pipelines.yml`, `bitbucket-pipelines.yml`, `.travis.yml`
- Container configs: `Dockerfile`, `docker-compose.yml`, `.dockerignore`
- Infrastructure-as-Code: `terraform/`, `pulumi/`, `cdk/`, `serverless.yml`

### Step 6: Identify Test Framework & Coverage

Look for:

- Test directories: `test/`, `tests/`, `spec/`, `__tests__/`, `*_test.go`
- Test config files: `jest.config.*`, `pytest.ini`, `setup.cfg` with `[tool:pytest]`, `.rspec`, `phpunit.xml`, `karma.conf.js`, `vitest.config.*`
- Coverage configs: `.coveragerc`, `jest` coverage config, `nyc` config, `codecov.yml`
- Test runner entries in `package.json` scripts, `Makefile` targets, or CI/CD steps

Estimate coverage level:
- **Has coverage tooling configured + CI enforcement** → Likely decent coverage
- **Has test files but no coverage config** → Coverage unknown, flag for assessment
- **No test files found** → No test suite — flag as Critical risk

### Step 7: Produce the Repo Profile

Compile all findings into a structured profile:

```
### Repo Profile

**Primary Language(s):** [detected]
**Framework(s):** [detected] — version [detected]
**Runtime/SDK:** [detected] — version [detected]
**Package Manager:** [detected]
**Lock File:** [present/absent] — [committed/not committed]
**Direct Dependencies:** [count]
**Build System:** [detected]
**CI/CD:** [detected platform]
**Test Framework:** [detected]
**Test Coverage:** [estimated level or "unknown"]
**Container:** [yes/no — base image if yes]
**Key Config Files:** [list of files that will be referenced in later phases]
```

If the repo is a monorepo, produce one profile per sub-project and note the shared root configuration.
