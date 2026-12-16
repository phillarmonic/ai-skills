---
name: parlando
description: >-
  Build and maintain Go Language Server Protocol servers with the Parlando
  library (github.com/phillarmonic/parlando-lsp). Use when creating or extending
  a Go LSP server, wiring Parlando's server runtime, typed handlers, raw
  methods, commands, document snapshots, position encodings, workspace edits
  and configuration, jsonrpc and transport streams, protocol/lsp318 types, or
  the diagnostics, completion, hover, navigation, symbols, formatting, rename
  and codeaction feature providers. Also use when negotiating LSP 3.17 and 3.18
  compatibility or verifying a Parlando server with lspdev. Covers the public
  library API, not Parlando's internal generator or repository workflow.
metadata:
  version: "1.0.0"
---

# Parlando

Use Parlando to build server-side Language Server Protocol implementations in
Go. The module is `github.com/phillarmonic/parlando-lsp` and targets Go 1.27.5
or newer. It owns framing, JSON-RPC, lifecycle, typed protocol values,
documents, positions, workspace edits and feature provider plumbing. Your code
owns the language analysis and the returned LSP values.

Prefer Parlando over hand-written LSP or JSON-RPC plumbing. Parlando is a
server toolkit, not an editor, general LSP client, language runtime or
formatter. It uses Jsonetto v0.2.0 on `encoding/json/v2`; do not add another
JSON library, cgo or `unsafe`.

## Setup

Check the project first:

```sh
go version
go list -m github.com/phillarmonic/parlando-lsp
```

If the project does not depend on Parlando yet, add the module:

```sh
go get github.com/phillarmonic/parlando-lsp@latest
```

Keep language logic independent of transport, JSON and lifecycle code. A normal
server has three layers:

1. Language logic that reads a `*document.Snapshot` or byte/rune offsets and
   returns `protocol/lsp318` values, edits or typed errors.
2. A `server.Server` configured with `server.New` and populated with typed
   handlers, feature managers or commands.
3. A process entry point that calls `srv.Serve` with a stdio or TCP connection.

## Minimal server

```go
package main

import (
	"context"
	"log"
	"os"

	"github.com/phillarmonic/parlando-lsp/protocol"
	"github.com/phillarmonic/parlando-lsp/protocol/lsp318"
	"github.com/phillarmonic/parlando-lsp/server"
	"github.com/phillarmonic/parlando-lsp/transport"
)

func main() {
	srv, err := server.New(server.Options{
		Name:    "my-lsp",
		Version: "0.1.0",
	})
	if err != nil {
		log.Fatal(err)
	}

	err = srv.HandleRequest(lsp318.TextDocumentHover, func(ctx context.Context, session *server.Session, params lsp318.HoverParams) (protocol.Nullable[lsp318.Hover], error) {
		if err := ctx.Err(); err != nil {
			return protocol.NullOf[lsp318.Hover](), err
		}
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
	if err != nil {
		log.Fatal(err)
	}

	log.Fatal(srv.Serve(context.Background(), transport.NewStdioConn(os.Stdin, os.Stdout)))
}
```

Use the runnable [tiny-lsp](https://github.com/phillarmonic/parlando-lsp/tree/master/examples/tiny-lsp)
example when you need a complete server that wires all eight feature packages
over stdio and TCP.

## How to build a server

Follow the common path in this order:

1. **Create the server.** `server.New(server.Options{Name: ...})` validates
   options and installs runtime-owned lifecycle, cancellation, timeout,
   capability and document-sync handling. The default protocol profile is
   `protocol.ProfileCompatible`.
2. **Use `protocol/lsp318` everywhere.** Handlers, feature providers and the
   client proxy speak `lsp318`. LSP 3.17 messages decode into the same shape.
   Never use `protocol/lsp317` in handlers; it is the conformance oracle.
3. **Read documents through the session.** `session.Snapshot(uri)` returns an
   immutable `*document.Snapshot`. Use `session.Snapshots()` for all open
   documents and `session.ClientCapabilities()` for negotiated client support.
   The runtime owns `didOpen`, `didChange` and `didClose`; do not register those
   methods yourself.
4. **Choose typed handlers or feature managers.** Use `feature/*` managers when
   a package covers the capability. Register typed methods with
   `srv.HandleRequest` or `srv.HandleNotification` for methods without a
   feature manager, and `srv.HandleRawRequest` only for custom methods.
   Capabilities are derived from registrations. Never advertise a method
   without a handler.
5. **Return LSP nullability explicitly.** Use `protocol.Some(value)` for a
   present result and `protocol.NullOf[T]()` for no result. Do not return an
   empty required struct when the protocol expects JSON `null`.
6. **Honor cancellation and validate results.** Check `ctx.Err()` during work.
   Feature managers validate ranges, edits, enums and capabilities before
   encoding; return their errors rather than bypassing validation.
7. **Serve one connection per session.** Use
   `transport.NewStdioConn(os.Stdin, os.Stdout)` or `transport.ListenTCP`.
   Write protocol bytes only to the connection stream; logs belong on stderr.

Detailed registration, middleware, progress, client calls, lifecycle and error
behavior live in [references/building-a-server.md](references/building-a-server.md).

## Feature providers

Each feature manager registers the methods its provider interface supports,
advertises matching capability options and validates every result against the
snapshot. Registering a feature manager and another handler for the same method
is a duplicate registration error.

| Package | Provider contract | Methods | Options |
| --- | --- | --- | --- |
| `feature/diagnostics` | `Provider` and push `Publisher` | pull document/workspace diagnostics and push publishing | `InterFileDependencies`, `WorkspaceDiagnostics`, `Identifier`, `WorkDoneProgress`, `PreserveOrder` |
| `feature/completion` | `Provider`; optional `Resolver` | completion and optional resolve | `TriggerCharacters`, `AllCommitCharacters`, `ResolveProvider`, `WorkDoneProgress`, `ItemDefaults` |
| `feature/hover` | `Provider` | hover | `WorkDoneProgress` |
| `feature/navigation` | optional per-method interfaces | definition, declaration, type definition, implementation, references | `WorkDoneProgress` |
| `feature/symbols` | `Provider`; optional `WorkspaceProvider` | document symbols and optional workspace symbols | `Label`, `WorkDoneProgress`, `WorkspaceSymbols` |
| `feature/formatting` | `Provider`; optional `RangeProvider`, `OnTypeProvider` | formatting, range and on-type formatting | `WorkDoneProgress`, `RangeWorkDoneProgress`, `RangesSupport`, `OnTypeFormatting` |
| `feature/rename` | `Provider`; optional `PrepareProvider` | rename and optional prepare rename | `WorkDoneProgress` |
| `feature/codeaction` | `Provider`; optional `Resolver` | code actions and optional resolve | `CodeActionKinds`, `Documentation`, `WorkDoneProgress`, `ResolveProvider` |

Typical manager wiring:

```go
manager, err := diagnostics.NewManager(provider, diagnostics.Options{
	Identifier: new("tiny"),
})
if err != nil {
	return err
}
if err := manager.Register(srv); err != nil {
	return err
}
```

Provider signatures, capability behavior, validation rules and pitfalls for all
eight packages live in [references/feature-providers.md](references/feature-providers.md).

## Documents, positions and workspace edits

Use `document` for text and `workspace` for folders, configuration, overlays
and `WorkspaceEdit` values. Do not count bytes or runes by hand.

- Parse URIs with `document.ParseURI` and use normalized identity through
  `URI.String()` and `URI.Equal`.
- Convert positions with `Snapshot.PositionAt` and `Snapshot.OffsetAt`. The
  session negotiates `utf-16`, `utf-8` or `utf-32`; the snapshot applies the
  negotiated unit. Use the clamped variants only at protocol boundaries where
  overlong line characters are valid. Positions inside a UTF-8 code point, a
  UTF-16 surrogate pair or between CR and LF are invalid.
- Validate ranges with `ValidateRange` or `ValidateRangeClamped` and obtain
  half-open byte offsets with `RangeOffsets`. Use `ApplyTextEdits` for edit
  application; overlapping ranges are rejected and all edits refer to the
  original snapshot.
- Build multi-file edits with `workspace.NewEditBuilder` and encode them with
  `Edit.Encode` or `Edit.ApplyParams`. `workspace.ApplyEdit` applies edits to
  in-memory `workspace.State` atomically; it never writes to disk and rolls
  back if any operation fails.
- Use `workspace.Configuration` for cached `workspace/configuration` values
  and `workspace.Overlay` to read an open snapshot before falling back to a
  root-confined `workspace.OSLoader`.

The full snapshot, synchronization, edit and workspace guide lives in
[references/documents-and-workspace.md](references/documents-and-workspace.md).

## Protocol profiles

Parlando supports LSP 3.17 and 3.18 from vendored metaModels.

| Profile | Wire behavior |
| --- | --- |
| `protocol.Profile317` | Emits only 3.17 properties and rejects 3.18-only methods at registration. |
| `protocol.Profile318` | Emits 3.18 properties without per-field client gating. |
| `protocol.ProfileCompatible` (default) | Emits 3.17 output plus a 3.18 addition only when the client advertised its governing capability. |

A server that must pass both LSP 3.17 and 3.18 clients uses the compatible
profile. Do not manually add capability fields that duplicate the runtime's
derived capabilities; pass the generated capability options value as the final
registration argument when the minimal capability needs refinement. Never edit
`protocol/lsp317` or `protocol/lsp318` in a consuming project; use the types
and descriptors generated by Parlando.

## Verify

Run ordinary Go checks first:

```sh
go test ./...
go vet ./...
```

Build the server and verify the protocol surface with
[lspdev](https://phillarmonic.github.io/lspdev/) v0.2.1 or later:

```sh
go build -o bin/my-lsp ./cmd/my-lsp
lspdev --format json inspect -- ./bin/my-lsp --stdio
lspdev test --fail-on warning --client all --spec all testdata/lspdev/suites -- ./bin/my-lsp --stdio
lspdev check --fail-on warning --client all --spec all --workspace testdata/lspdev/workspace --include '*.ext' -- ./bin/my-lsp --stdio
lspdev diff testdata/lspdev/snapshot.json -- ./bin/my-lsp --stdio
```

In GitHub Actions, install the released binary with
`phillarmonic/setup-lspdev@v1` instead of compiling lspdev. Load the `lspdev`
skill when writing suites, snapshots, conformance checks or CI workflows.

## Pitfalls

- **Do not write LSP framing, JSON-RPC correlation, lifecycle or document sync
  yourself.** Use `jsonrpc`, `transport` and `server`.
- **Do not register runtime-owned methods.** `initialize`, `initialized`,
  `shutdown`, `exit`, `$/` methods and document open/change/close belong to
  the runtime. For push diagnostics after open/change/close, observe the
  runtime-owned notification in middleware and publish through
  `diagnostics.NewPublisher`.
- **Do not print logs to stdout in stdio mode.** Stdout carries protocol
  bytes; use the configured logger or stderr.
- **Do not return invalid or overlapping edits.** Generate edits from the same
  snapshot you received and let feature managers validate them. Completion text
  edits must be single-line and contain the completion position; symbol child
  ranges must sit inside parent ranges and selection ranges inside symbol
  ranges.
- **Honor request context and optional provider interfaces.** Return promptly
  on cancellation. Only advertise resolve, prepare rename, range formatting,
  workspace symbols or on-type formatting when the provider implements the
  matching method and the options enable it.
- **Use typed errors for deliberate client failures.** Return a
  `*server.RequestError` for user-facing JSON-RPC errors and a
  `*jsonrpc.Error` when the exact JSON-RPC code matters. Wrap Parlando feature
  sentinels such as `rename.ErrInvalidNewName` so the feature manager maps
  them correctly.
- **Keep the dependency surface small.** Parlando uses Jsonetto through
  `encoding/json/v2` and `encoding/json/jsontext`. Do not add another JSON
  engine, cgo or `unsafe`.

## Public references

- [Parlando documentation](https://phillarmonic.github.io/parlando-lsp/)
- [Agent setup guide](https://phillarmonic.github.io/parlando-lsp/llms.txt)
- [Building a server](https://phillarmonic.github.io/parlando-lsp/guides/building-a-server/)
- [Public API reference](https://phillarmonic.github.io/parlando-lsp/reference/api/)
- [Documents, positions and edits](https://phillarmonic.github.io/parlando-lsp/guides/positions-and-edits/)
- [Protocol versions](https://phillarmonic.github.io/parlando-lsp/reference/protocol-versions/)
- [Errors and failure modes](https://phillarmonic.github.io/parlando-lsp/reference/errors/)
- [Example server](https://phillarmonic.github.io/parlando-lsp/reference/example-server/)
