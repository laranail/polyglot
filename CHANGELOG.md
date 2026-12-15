# Changelog

All notable changes to `laranail/polyglot` are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- The `laranail.polyglot` container alias for `PolyglotManager`, and a live-registry naming test
  over the container's aliases built on package-tools' `AssertsRegisteredNames`.

### Changed

- **Test credentials are generated at run time.** Secrets and tokens in the tests come from
  `TestCredentials` instead of literals, which secret scanning reported as leaks. A guard test
  fails on any literal left behind. The `laranail/package-tools` floor is now `^0.1.10`, which
  adds a second check: every purpose passed to `TestCredentials` must be a single plain lowercase
  word, because secret scanning reads a compound purpose as the password itself.
- `illuminate/filesystem` is now declared in `require` at `^13.0`. `src/` imports it, and it was only arriving transitively.
- Requires `laranail/package-tools ^0.1.3` (for the naming assertions).
- `laranail::polyglot.install` now extends laranail/package-tools' `InstallCommand` and takes
  laranail/console's display API and run lifecycle from its `InteractsWithConsoleServices` and
  `InteractsWithConsoleWriter` traits instead of its `Command` base. Name, description, listing
  visibility, output and exit code are unchanged and pinned by a new contract test. The command is
  bound in the container because the new base takes the `Package` in its constructor.

### Deprecated

- The bare `polyglot` container alias. It still resolves the same `PolyglotManager`; use
  `laranail.polyglot`. Removed no earlier than the next minor after 0.1.

### Fixed

- The README sent vulnerability reports to `opensource@simtabi.com`, the community inbox. It now names
  `security@simtabi.com`, the dedicated disclosure address.
- **The process-transport CI job still found no tests, and the dist check still named the old
  config path.** Two leftovers from the rename, pulling in opposite directions:
  `RealInterpreterTest` carried `#[Group('polyglot')]` while `phpunit.xml`, the workflow,
  `CONTRIBUTING.md` and `docs/release.md` all name the `python` group — so `--group=python`
  matched nothing (Pest exits 1 on "no tests found") *and* the test leaked into the default
  suite it is meant to be excluded from. Separately the export-ignore assertion looked for
  `config/python.php`, which is `config/polyglot.php`. The dedicated job now runs 7 tests and
  the default suite runs 95 without them.

## [0.1.0] - 2026-08-14

The first release under this name. `laranail/polyglot` supersedes
`laranail/python`, and this tag contains everything below — the rename, the
fixes that followed it, and what had shipped as `laranail/python 0.1.0`. It is
one section because it is one tag; splitting it would imply releases that do
not exist.

See [UPGRADING.md](UPGRADING.md) for the migration.

### Changed — renamed from `laranail/python`

The package always talked to a subprocess or an HTTP service; nothing in the transport, the
allow-list, the HMAC callbacks or the replay guard was Python-specific. The name was.

- **Namespace** `Simtabi\\Laranail\\Python` → `Simtabi\\Laranail\\Polyglot`; facade `Python` →
  `Polyglot`; config `laranail.python.*` → `laranail.polyglot.*`; env `PYTHON_*` → `POLYGLOT_*`.

- **`ResolvedScript::$interpreter` (a `string`) became `ResolvedCommand::$prefix` (a
  `list<string>`).** The resolver insisted the value be an absolute path that `is_file()` and
  `is_executable()` — right for `/usr/bin/python3`, and incapable of expressing
  `['docker','run','--rm',$image]` or `[]` for a compiled binary that runs itself. A single path
  keeps every old check; a longer list is not path-checked, because `docker` is meant to come from
  `$PATH` and the words after it are arguments rather than files. The command is still built as an
  array and never passed through a shell.

- **`process.interpreters` → `process.runtimes`**, and a script entry's `interpreter` key is now
  `runtime`.

- **`fastapi()` and `flask()` are gone from `HttpClient`.** They were the only place the *interface*
  named a language, which made a package that talks to any runtime look like one that talks to
  Python and tolerates the rest. `service('fastapi')` says the same thing.

- **The short command aliases are gone**, with no replacement. `python:doctor`,
  `python:run`, `python:health`, `python:install` and `python:make-service` were
  the old name *and* a generic slug: a bare `polyglot:doctor` would claim a name
  any package or application could also want, and Artisan's registry is a flat
  map where the loser is replaced without a word. Use `laranail::polyglot.<command>`.

- **Two registry names that survived the first pass.** The callback route prefix
  still defaulted to `api/python`, and cache keys were still written under
  `laranail:python:`. Both are user-visible — the first is the URL an external
  caller posts to, the second strands in-flight task handles and replay claims.
  See [UPGRADING.md](UPGRADING.md); the replay-claim case reopens a
  one-deployment window in which a used delivery id becomes usable again.

- **`doctor`'s version probe is configurable and reads both streams.** `--version` is not universal:
  `go --version` is an error (the subcommand is `go version`) and `java -version` takes one dash and
  writes to **stderr**. A probe that only read stdout reported Java as "unknown" on a working
  installation.

### Fixed after the rename

- **A process timeout escaped as a vendor exception instead of arriving as a
  `CallResult`.** A hung script is the reason the clamp exists, so a timeout
  is an expected outcome rather than an exceptional one — but Symfony's
  `ProcessTimedOutException` propagated straight out of `run()`, making the
  timeout the single failure mode a caller could not handle the way it handles
  every other. Both Symfony's and Laravel's classes are caught: they are
  unrelated types (Laravel's extends `RuntimeException`), so catching either
  alone left the other escaping. The rebuilt message also drops the full
  command line the vendor exception embeds, which named the interpreter and
  script path verbatim.

- **The process-transport CI job ran nothing and reported success as failure.**
  It invoked `--group=python`, and no test carried that group — Pest exits 1 on
  "no tests found". The job that exists to assert the security clamp against a
  real interpreter had never asserted anything.

- **`LARANAIL_POLYGLOT_BIN` was always empty in CI.** The `actions/setup-python`
  step had no `id:`, so `steps.setup-python.outputs.python-path` resolved to an
  empty string and the suite would have fallen back to whatever `python3` was on
  `PATH` — not the matrix version the job named.

- **`composer audit` red-built on a Packagist outage.** The advisory endpoint
  502s often enough to matter; `--ignore-unreachable` keeps a fetch failure from
  being reported as a vulnerability while a real advisory still fails the job.

### Added after the rename

- **`Tests\Feature\Process\RealInterpreterTest`** — the process transport
  against a real Python interpreter, in the `python` group. Asserts the payload
  round trip, that a non-zero exit and a timeout both arrive as results, that
  stderr secrets stay out of the message, that the child does not inherit
  `APP_KEY`, and that the payload reaches stdin and never argv.

  `ProcessInjectionTest` proves the guards refuse what they should using PHP as
  the interpreter; this proves what they permit actually works. Neither
  substitutes for the other, and the timeout bug above is what the gap was
  hiding.

### What `laranail/python 0.1.0` had already shipped

A bidirectional bridge between Laravel and a subprocess or HTTP service.

The HTTP half is extracted from `laranail/toolkit`, where it lived as
`Toolkit\Services\PythonApiService`. See [UPGRADING.md](UPGRADING.md) for the
config-key move; env var names are unchanged, so an existing `.env` keeps
working.

#### Added

- **HTTP transport.** Named services resolved from config — base URL, timeout,
  retry, TLS, health contract. Adding a service is a config entry, not code.
  `Polyglot::service('name')` hands back a real `PendingRequest`, so `attach()`,
  `sink()` and streaming all still work.
- **Per-service authentication** — bearer, API-key header, or basic. The client
  this came from had no notion of credentials, so every consumer bolted its own
  header on at the call site, where the redactor could not see it.
- **`healthAll()`** and a `HealthReport` carrying base URL, TLS mode and round
  trip, for readiness endpoints and CI.
- **Process transport.** Runs a registered script in a virtualenv, JSON on
  stdin, JSON on stdout, with a timeout and an idle timeout. Off by default —
  it is arbitrary code execution reachable from configuration.
- **Inbound callbacks.** HMAC-SHA256 over the raw body, a timestamp window,
  **and** a delivery-id replay claim. The route is not registered at all unless
  enabled.
- **Async tasks.** Submit, then poll or be called back. Cache-backed handles.
- **`Polyglot::fake()`** with `assertSent()`, `assertSentTo()`,
  `assertSentTimes()`, `assertNothingSent()`. A fake reports itself as faked
  rather than healthy.
- **Commands** `laranail::polyglot.{doctor,health,run,install,make-service}`.
- **A FastAPI scaffold**, capped at three files, whose signing is asserted
  against the verifier in the test suite.

#### Fixed on the way over

- **A client error is no longer retried.** Laravel's `retry()` throws on every
  non-2xx once `tries > 1`, so the `retry(3, 100)` inherited from the seed hit a
  service three times with a request that could never succeed — a 422 is not
  going to become a 200 — and then raised it as an exception instead of
  returning the response. Retries are now limited to connection failures and
  5xx, and a non-2xx comes back as a `CallResult`.

[Unreleased]: https://github.com/laranail/polyglot/compare/v0.1.0...HEAD
