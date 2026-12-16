# Building and running a Parlando server

This reference covers `server` registration and runtime behavior. Read it when
you need more than the quick start in `SKILL.md`.

## Construct the server

```go
srv, err := server.New(server.Options{
	Name:    "tiny-lsp",
	Version: "0.1.0",
	Logger:  logger,
	Timeout: 5 * time.Second,
	MethodTimeouts: map[string]time.Duration{
		"textDocument/hover": 500 * time.Millisecond,
	},
})
```

- `Name` is required. `Version` defaults to Parlando's build version; set the
  application version explicitly.
- The profile defaults to `protocol.ProfileCompatible`.
- `Timeout` is the server-wide request timeout and is disabled at zero.
  `MethodTimeouts` overrides it per LSP method, including zero to disable one
  method. Negative timeouts and malformed method keys return
  `server.ErrInvalidOptions`.
- `WatchProcess` polls the client `processId` and cancels session work when the
  parent exits. `ProcessPollInterval` defaults to one second and
  `ProcessAlive` injects a custom liveness check for hosts or tests.
- `Middleware` wraps request and notification handlers in registration order.

## Register typed handlers

`HandleRequest` and `HandleNotification` are Go 1.27 generic methods. The
generated `lsp318` descriptor supplies the method name, params type and result
type, so handler type parameters are inferred.

```go
err := srv.HandleRequest(lsp318.TextDocumentHover, func(ctx context.Context, session *server.Session, params lsp318.HoverParams) (protocol.Nullable[lsp318.Hover], error) {
	snapshot, ok := session.Snapshot(params.TextDocument.URI)
	if !ok {
		return protocol.NullOf[lsp318.Hover](), nil
	}
	return protocol.Some(lsp318.Hover{
		Contents: lsp318.NewHoverContentsFromMarkupContent(lsp318.MarkupContent{
			Kind:  lsp318.MarkupKindPlainText,
			Value: snapshot.Text(),
		}),
	}), nil
})
```

Notifications use the same pattern and return only an error:

```go
err = srv.HandleNotification(lsp318.WorkspaceDidChangeConfiguration, func(ctx context.Context, session *server.Session, params lsp318.DidChangeConfigurationParams) error {
	return reloadConfiguration(ctx, params.Settings)
})
```

A failed notification handler is logged with the method and session id and
never produces a response.

Registration rules:

- Registering a method twice, including once typed and once raw, returns
  `server.ErrDuplicateMethod`.
- Lifecycle methods (`initialize`, `initialized`, `shutdown`, `exit`) and `$/`
  methods return `server.ErrRuntimeMethod`.
- Registrations after `Serve` starts return `server.ErrServerStarted`.
- Handlers whose capability cannot be expressed in the active profile return
  `server.ErrCapabilityUnsupported`.

## Capabilities and profiles

Capabilities are derived from typed registrations. Each descriptor carries its
server capability path, so registering a typed handler advertises the minimal
capability. Registering a raw handler never advertises a capability, and there
is no API that sets a capability without a handler.

Pass a generated capability options value as the final registration argument to
refine the capability:

```go
err := srv.HandleRequest(lsp318.TextDocumentCompletion, completionHandler, lsp318.CompletionOptions{
	TriggerCharacters: []string{"."},
	ResolveProvider:   new(true),
})
```

Mismatched or incomplete options return `server.ErrInvalidCapability` without
registering the method. The runtime adds negotiated `positionEncoding` and
`textDocumentSync` options. Outbound results are encoded with the profile
marshalers for the session. Under `ProfileCompatible`, a gated 3.18 addition is
emitted and its method is dispatched only when the client advertised the
governing capability.

## Register commands

`HandleCommand` registers a typed `workspace/executeCommand` command. The first
command installs the dispatcher and all commands are advertised in sorted
order through `executeCommandProvider`. Arguments are decoded from the JSON
`arguments` array into the handler's typed slice element:

```go
err := srv.HandleCommand("tiny-lsp.add", func(ctx context.Context, session *server.Session, arguments []int) (int, error) {
	total := 0
	for _, value := range arguments {
		total += value
	}
	return total, nil
})
```

Unknown commands and plain handler errors become `RequestFailed` (-32803). A
handler returning a `*jsonrpc.Error` keeps that error. Malformed argument arrays
become `InvalidParams` (-32602). Duplicate commands return
`server.ErrDuplicateCommand`; malformed names return `server.ErrInvalidCommand`.

## Feature providers

Each `feature/*` manager owns one provider contract, registers the handlers that
contract supports, contributes its capability options and validates every result
against the immutable snapshot. Managers can be combined with typed handlers for
uncovered methods.

```go
manager, err := completion.NewManager(provider, completion.Options{
	ResolveProvider: true,
})
if err != nil {
	return err
}
if err := manager.Register(srv); err != nil {
	return err
}
```

Registration failures return a `*RegistrationError` naming the feature and
method and wrapping the server error. A duplicate registration wraps
`server.ErrDuplicateMethod`. See [feature-providers.md](feature-providers.md)
for each package.

## Register raw methods

Use `HandleRawRequest` for application-specific methods with raw
`jsontext.Value` params and results:

```go
err = srv.HandleRawRequest("parlando/status", func(ctx context.Context, session *server.Session, params jsontext.Value) (jsontext.Value, error) {
	return jsontext.Value(`{"ready":true}`), nil
})
```

Unknown requests receive `MethodNotFound`. Unknown notifications are ignored;
unknown non-`$/` notifications are logged at debug level.

## Middleware

Middleware wraps requests and notifications in registration order, so the first
middleware is outermost. It may replace the context or params before calling
`next`:

```go
srv, err := server.New(server.Options{
	Name: "tiny-lsp",
	Middleware: []server.Middleware{
		func(ctx context.Context, session *server.Session, method string, params jsontext.Value, next server.Next) (jsontext.Value, error) {
			started := time.Now()
			result, err := next(ctx, params)
			logger.Debug("request completed", "method", method, "duration", time.Since(started))
			return result, err
		},
	},
})
```

Built-in middleware enforces lifecycle state, cancellation, timeouts and panic
recovery. Handler goroutines run under `pprof.Do` with the `lsp.method` label.

The runtime owns document open/change/close registration. To publish push
diagnostics after those notifications update the store, observe them in
middleware: call `next` first, then read `session.Snapshot` and use
`diagnostics.NewPublisher`. This is the pattern used by `tiny-lsp`.

## Cancellation and timeouts

An inbound `$/cancelRequest` cancels the matching handler context. Return
promptly and propagate `context.Canceled` or another cancellation error; the
runtime answers with `RequestCancelled` (-32800). A timed-out handler receives
the message `request timed out`. Every request produces exactly one response
even when cancellation and completion race, and a late return is discarded.

## Report progress

Use `session.StartWorkDoneProgress` with the client's `workDoneToken` or a zero
token to let the server create one:

```go
progress, err := session.StartWorkDoneProgress(ctx, token, lsp318.WorkDoneProgressBegin{
	Title: "Indexing",
})
if err != nil {
	return err
}
defer func() { _ = progress.End(ctx, lsp318.WorkDoneProgressEnd{}) }()
return progress.Report(ctx, lsp318.WorkDoneProgressReport{
	Message:    new("50%"),
	Percentage: new(uint32(50)),
})
```

Partial results use `StartPartialResultProgress` and `Report`; `End` releases
the token without sending a terminal notification. Only one active stream may
use a token at a time, otherwise `server.ErrProgressTokenInUse` is returned.
If the client lacks `window.workDoneProgress`, `Supported` is false and methods
are no-ops. Progress is terminated when a request is cancelled.

## Call the client

`session.Client()` is the server-to-client proxy. `Call` takes a typed `lsp318`
descriptor, encodes params in the session profile and decodes the result:

```go
result, err := session.Client().Call(ctx, lsp318.WindowShowMessageRequest, lsp318.ShowMessageRequestParams{
	Type:    lsp318.MessageTypeInfo,
	Message: "Reload the workspace?",
	Actions: []lsp318.MessageActionItem{{Title: "Reload"}},
})
if err != nil {
	if clientErr, ok := errors.AsType[*server.ClientError](err); ok {
		logger.Debug("client request failed", "method", clientErr.Method, "error", clientErr)
	}
	return protocol.NullOf[lsp318.MessageActionItem](), err
}
```

- Failures are returned as `*server.ClientError` naming the method and wrapping
  the cause. A JSON-RPC error is retrievable with `errors.As` for
  `*jsonrpc.Error`.
- Cancelling the call context sends `$/cancelRequest`. Closing the session or
  connection cancels pending calls and matches `server.ErrClientClosed` and,
  when the connection closed, `jsonrpc.ErrConnClosed`.
- The proxy implements `workspace.ConfigurationSource`, so construct
  `workspace.Configuration` with `Source: session.Client()`.
- `Notify` sends typed server-to-client notifications and returns
  `*server.ClientError` on failure.

## Serve and shut down

`Serve` accepts a `transport.Conn`, an `io.ReadWriteCloser` or an existing
`*jsonrpc.Conn`. It dispatches requests concurrently and sequences
notifications in receipt order so a request sees earlier document mutations.
Closing the context cancels in-flight handlers and pending client calls and
closes the connection.

Lifecycle behavior:

- Before `initialize`, requests other than `initialize` receive
  `ServerNotInitialized`.
- A second `initialize` or a request after `shutdown` receives `InvalidRequest`.
- `exit` after `shutdown` makes `Serve` return nil.
- `exit` without `shutdown`, or a stream that closes first, returns
  `server.ErrExitWithoutShutdown`.
- `initialize` selects the first advertised supported position encoding
  (`utf-16`, `utf-8` or `utf-32`, defaulting to `utf-16`) and returns
  `ServerInfo`, derived capabilities and the runtime-owned `positionEncoding`
  and `textDocumentSync` entries.

A handler panic is recovered and returned as `InternalError` with a generic
message carrying no stack trace or source path. Return a deliberate user-facing
error with `*server.RequestError`; its `Cause` stays available to logs and
`errors.Is`/`errors.As` but is not sent to the client.

## Verify with lspdev

Build once, then run the layers directly:

```sh
go build -o bin/my-lsp ./cmd/my-lsp
lspdev check --fail-on warning --client all --spec all --workspace testdata/lspdev/workspace --include '*.ext' -- ./bin/my-lsp --stdio
lspdev test --fail-on warning --client all --spec all testdata/lspdev/suites -- ./bin/my-lsp --stdio
lspdev snapshot --out testdata/lspdev/snapshot.json -- ./bin/my-lsp --stdio
lspdev diff testdata/lspdev/snapshot.json -- ./bin/my-lsp --stdio
```

Keep conformance allow-lists empty unless a written decision explains the
exception. Refresh and review the interface snapshot whenever advertised
capabilities change.
