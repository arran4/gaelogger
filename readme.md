# GAELogger (deprecated)

GAELogger was a convenience wrapper for Google App Engine's Go logging API. It
selects the Cloud Logging API when `GOOGLE_CLOUD_PROJECT` is set and otherwise
writes formatted messages to stderr. This package is superseded by Go's standard
library [`log/slog`](https://pkg.go.dev/log/slog) (Go 1.21 and later). Existing
releases remain available; new projects should not depend on GAELogger.

On App Engine, Cloud Run and Cloud Run functions, the platform ingests structured
JSON written to stdout or stderr. There is no need to create and close a Cloud
Logging API client for each request. For applications that run outside a managed
logging environment, `slog` alone does **not** send entries to Google Cloud; use a
configured log collector or the official Cloud Logging client instead.

## Migration to `log/slog`

Replace `gaelogger.NewLogger(request)` and `defer logger.Close()` with a shared
`slog.Logger`, configured once at startup. The example below emits Cloud Logging's
recognized severity, message and source fields, and supports the original extended
severity levels without importing any third-party module:

```go
package main

import (
    "encoding/hex"
    "fmt"
    "log/slog"
    "net/http"
    "os"
    "strings"
)

const (
    levelDefault   = slog.Level(-2)
    levelNotice    = slog.Level(2)
    levelCritical  = slog.Level(12)
    levelAlert     = slog.Level(16)
    levelEmergency = slog.Level(20)
)

func cloudLogger() *slog.Logger {
    return slog.New(slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{
        Level: slog.LevelDebug, // Use LevelInfo in production to suppress debug/default.
        AddSource: true,
        ReplaceAttr: func(groups []string, a slog.Attr) slog.Attr {
            if len(groups) != 0 {
                return a
            }
            switch a.Key {
            case slog.LevelKey:
                level := a.Value.Any().(slog.Level)
                names := map[slog.Level]string{
                    slog.LevelDebug: "DEBUG", levelDefault: "DEFAULT",
                    slog.LevelInfo: "INFO", levelNotice: "NOTICE",
                    slog.LevelWarn: "WARNING", slog.LevelError: "ERROR",
                    levelCritical: "CRITICAL", levelAlert: "ALERT",
                    levelEmergency: "EMERGENCY",
                }
                if name, ok := names[level]; ok {
                    return slog.String("severity", name)
                }
                return slog.String("severity", level.String())
            case slog.MessageKey:
                a.Key = "message"
            case slog.SourceKey:
                if source, ok := a.Value.Any().(*slog.Source); ok {
                    return slog.Group("logging.googleapis.com/sourceLocation",
                        slog.String("file", source.File),
                        slog.Int("line", source.Line),
                        slog.String("function", source.Function))
                }
            }
            return a
        },
    }))
}

func requestLogger(base *slog.Logger, r *http.Request, projectID string) *slog.Logger {
    logger := base.With(slog.Group("httpRequest",
        slog.String("requestMethod", r.Method),
        // Path only, intentionally omit potentially sensitive query parameters.
        slog.String("requestUrl", r.URL.EscapedPath())))
    // App Engine/Cloud Run can correlate app logs with request logs by trace ID.
    traceID, _, _ := strings.Cut(r.Header.Get("X-Cloud-Trace-Context"), "/")
    if b, err := hex.DecodeString(traceID); err == nil && len(b) == 16 && projectID != "" {
        logger = logger.With("logging.googleapis.com/trace",
            "projects/"+projectID+"/traces/"+traceID)
    }
    return logger
}

func main() {
    logger := cloudLogger()
    projectID := os.Getenv("GOOGLE_CLOUD_PROJECT") // Set explicitly if not provided.
    http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
        requestLogger(logger, r, projectID).InfoContext(r.Context(), "handling request")
        fmt.Fprintln(w, "OK")
    })
    // A managed runtime ordinarily supplies PORT; default for local development.
    port := os.Getenv("PORT")
    if port == "" {
        port = "8080"
    }
    if err := http.ListenAndServe(":"+port, nil); err != nil {
        logger.Error("HTTP server stopped", "error", err)
    }
}
```

The default `slog` threshold is INFO; use the DEBUG threshold above if matching
GAELogger's unfiltered severities matters. The old printf-style methods can be
converted as follows (where `logger` is the request logger and `ctx` is
`r.Context()` or `context.Background()`):

| Old GAELogger method | Equivalent with the handler above |
| --- | --- |
| `Defaultf(format, args...)` | `logger.Log(ctx, levelDefault, fmt.Sprintf(format, args...))` |
| `Debugf(format, args...)` | `logger.DebugContext(ctx, fmt.Sprintf(format, args...))` |
| `Infof(format, args...)` | `logger.InfoContext(ctx, fmt.Sprintf(format, args...))` |
| `Noticef(format, args...)` | `logger.Log(ctx, levelNotice, fmt.Sprintf(format, args...))` |
| `Warningf(format, args...)` | `logger.WarnContext(ctx, fmt.Sprintf(format, args...))` |
| `Errorf(format, args...)` | `logger.ErrorContext(ctx, fmt.Sprintf(format, args...))` |
| `Criticalf(format, args...)` | `logger.Log(ctx, levelCritical, fmt.Sprintf(format, args...))` |
| `Alertf(format, args...)` | `logger.Log(ctx, levelAlert, fmt.Sprintf(format, args...))` |
| `Emergencyf(format, args...)` | `logger.Log(ctx, levelEmergency, fmt.Sprintf(format, args...))` |

Prefer real structured attributes for new log statements, e.g.
`logger.InfoContext(ctx, "loaded invoice", "invoice_id", id)`, rather than
formatting them into a string. For local-only readable logs, use
`slog.NewTextHandler(os.Stderr, nil)` instead. Don't log authorization headers or
raw request query strings.

Once all imports have been migrated, run `go mod tidy`, `go test ./...` and
`go vet ./...`. The GAELogger module and its Cloud Logging dependency graph can
then disappear from the application if no other dependency uses them.

### Differences to check before switching

- GAELogger wrote to the explicit Cloud Logging logger named `request` and passed
  the `http.Request` to the API. Stdout/stderr ingestion uses platform-selected
  log names. Update any log filters, metrics or sinks that depend on `log_id` or
  the old text payload. The example includes method/path but does not reproduce
  every HTTP request field, response status or latency.
- To correlate structured app logs with request logs use the trace field above
  (where the runtime supplies the matching header/project). Verify it in Logs
  Explorer; simply passing a Go context to `slog` does not add trace data.
- `slog` does not buffer messages for delivery to the Cloud Logging API. If you
  need explicit API writes, custom log names, monitored resources, or an explicit
  flush at shutdown, use [`cloud.google.com/go/logging`](https://pkg.go.dev/cloud.google.com/go/logging)
  directly: create the `logging.Client` once, reuse its loggers, and close it at
  application shutdown. Check and handle initialization/close errors; don't call
  `log.Fatal` from a reusable library.
- Existing applications should validate severity, timestamp, source, trace
  correlation and any alert/metric filters in a staging deployment before
  removing the old logger. The standard-library example is not a drop-in
  replacement for the Cloud Logging API transport.

## References

- [Go structured logging guide](https://go.dev/blog/slog)
- [Go `slog` API](https://pkg.go.dev/log/slog)
- [Google Cloud structured logging and recognized fields](https://cloud.google.com/logging/docs/structured-logging)
- [App Engine writing application logs](https://cloud.google.com/appengine/docs/standard/writing-application-logs)
- [Cloud Run logging](https://cloud.google.com/run/docs/logging)

## Development and final releases

This is a Go library; releases consist of a semantic-version tag and a GitHub
Release, not a binary artifact. To publish a release, update `VERSION` and
`CHANGELOG.md` together in a pull request. After merging into `master`, CI
verifies the merge commit before publishing the corresponding `v`-prefixed
release. Regular commits that do not change `VERSION` do not create releases.
