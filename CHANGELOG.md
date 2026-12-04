# Changelog

All notable changes to [anacrolix/log](https://github.com/anacrolix/log) are documented in this file.

## [v0.18.0] - 2026-12-02

Errors can carry a `log/slog` level, and the slog handler adapter respects the wrapped handler's
level filtering.

**Behaviour changes:**

- `NewLogger` no longer inherits `Default`'s filter level; it copies only `Default`'s handlers
  (`9c54801`)
- Messages from a zero `Logger` are no longer rejected with a panic (`b1e7984`)

Changes:

- Add `WithSlogLevel` to attach a `slog.Level` to an error, and `SlogErrorLevel` to read it back
  (falling back to a level set with `WithLevel`). `ErrorLevel` also understands slog levels
  (`3641ce2`)
- `SlogHandlerAsHandler` checks the wrapped `slog.Handler`'s `Enabled` before handling a record, so
  slog-side level filtering applies (`1a5d14d`)
- `Level` implements `fmt.Stringer` (`918f115`)
- Tests use go-quicktest/qt (#5, `d6eab6b`)
