# Repository Guidelines

## Project Structure & Module Organization
`cmd/motadata-host-agent/main.go` is the executable entrypoint. Runtime orchestration lives under `internal/agent/`, environment loading under `internal/config/`, and host process scanning plus language detection under `internal/host/`. Keep related tests beside the code they cover using the `_test.go` suffix.

## Build, Test, and Development Commands
Use standard Go tooling from the project root:

- `go run ./cmd/motadata-host-agent` runs a single host scan and prints JSON to stdout.
- `go test ./...` runs the full unit test suite.
- `go build ./...` verifies the module compiles.
- `OUTPUT_FILE=/tmp/motadata-host-scan.json go run ./cmd/motadata-host-agent` writes the scan result to a file.

If the local Go toolchain needs an explicit `GOROOT`, prefer setting it only for the command being run rather than changing project files.

## Coding Style & Naming Conventions
Follow standard Go conventions. Format code with `gofmt` and keep imports sorted. Exported identifiers use PascalCase, internal helpers use camelCase, and test functions use `TestXxx`. Prefer small, focused helpers over large monolithic functions. Keep heuristics deterministic and easy to read.

## Detection Rules
This project is a host-based process scanner, not a Kubernetes agent. Discovery should read from `/proc` or a configured proc root only. Language detection should prefer higher-confidence signals first:

- command-line interpreter names and script extensions
- environment variable hints
- working directory and executable-path file markers
- executable basename fallbacks

Do not add Kubernetes-specific dependencies or assumptions back into the codebase.

## Testing Guidelines
Use table-driven tests for detection logic and scan behavior. Favor fake proc fixtures and temporary directories over system-dependent tests. Verify:

- multiple processes are detected in one run
- language inference returns the expected runtime for common stacks
- unknown processes stay `unknown`

Run `go test ./...` before shipping any change that touches scanning or detection logic.

## Security & Runtime Notes
Avoid reading or logging sensitive environment values beyond what is required for detection. Do not assume root privileges; the scanner should tolerate unreadable process metadata and continue. Treat `/proc` parsing carefully because process state can change while scanning.

## Commit & Review Guidance
Keep changes focused and use short imperative commit subjects such as `Add proc-based language detection`. When reviewing, prioritize correctness of heuristics, failure handling, and test coverage over style-only changes.
