# Parlando feature providers

Each `feature/*` package owns provider contracts, manager registration,
capability options, result validation and typed errors. Managers validate every
result against the immutable request snapshot before the server encodes it.
Register a feature manager once; registering the same method through another
manager or handler is a duplicate registration error wrapping
`server.ErrDuplicateMethod`.

## Diagnostics

`feature/diagnostics` supports pull diagnostics and push publishing.

```go
type Provider interface {
	Diagnostics(ctx context.Context, snapshot *document.Snapshot) ([]lsp318.Diagnostic, error)
}
```

Manager:

```go
manager, err := diagnostics.NewManager(provider, diagnostics.Options{
	InterFileDependencies: true,
	WorkspaceDiagnostics:  true,
	Identifier:            new("tiny"),
	WorkDoneProgress:      new(true),
})
if err != nil {
	return err
}
if err := manager.Register(srv); err != nil {
	return err
}
```

- `Register` installs `textDocument/diagnostic` and, when
  `WorkspaceDiagnostics` is true, `workspace/diagnostic`.
- `PreserveOrder` keeps provider order instead of deterministic range,
  severity and message ordering.
- Document pull returns stable `resultId` values. An equal
  `previousResultId` returns an unchanged report.
- Workspace pull iterates open snapshots in normalized URI order.
- `manager.Refresh(ctx, session)` sends `workspace/diagnostic/refresh` only when
  the client advertises `workspace.diagnostics.refreshSupport`; otherwise it
  returns `diagnostics.ErrRefreshUnsupported`.
- Every diagnostic range and related-information location must be inside the
  snapshot. Invalid results return `*diagnostics.DiagnosticError` wrapping
  `diagnostics.ErrInvalidDiagnostic` and become an internal error on the wire.
- A nil diagnostic slice is treated as an empty list.

Push publishing uses a publisher bound to the session:

```go
publisher, err := diagnostics.NewPublisher(session)
if err != nil {
	return err
}
snapshot, ok := session.Snapshot(uri)
if !ok {
	return nil
}
return publisher.Publish(ctx, snapshot, items)
```

`Publish` and `Clear` reject a snapshot older than the open document version
with `diagnostics.ErrStaleVersion` and send nothing. `Clear` publishes an empty
list. To publish after `didOpen` or `didChange`, use middleware because the
runtime owns those notification registrations. Clear diagnostics in middleware
after `didClose` using the snapshot captured before `next`.

## Completion

```go
type Provider interface {
	Complete(ctx context.Context, snapshot *document.Snapshot, params lsp318.CompletionParams) (lsp318.TextDocumentCompletionResult, error)
}

type Resolver interface {
	Resolve(ctx context.Context, item lsp318.CompletionItem) (lsp318.CompletionItem, error)
}
```

Options: `TriggerCharacters`, `AllCommitCharacters`, `ResolveProvider`,
`WorkDoneProgress` and `ItemDefaults`. `ResolveProvider` registers
`completionItem/resolve` and requires the provider to implement `Resolver`;
otherwise `NewManager` returns `completion.ErrInvalidResolver`.

Return the array variant with
`lsp318.NewTextDocumentCompletionResultFromSliceCompletionItem` or the list
variant with `lsp318.NewTextDocumentCompletionResultFromCompletionList`.

Validation rules:

- `textEdit` and `itemDefaults.editRange` must be valid, single-line and
  contain the completion position. An `InsertReplaceEdit` needs both ranges
  valid and the insert range must be a prefix of the replace range.
- `additionalTextEdits` ranges must be valid in the snapshot.
- Enum fields such as `kind`, `tags`, `insertTextFormat` and `insertTextMode`
  must use generated constants. Do not set `InsertTextFormat` to zero or invent
  integer enum values.
- Markup documentation is shaped to the client's `documentationFormat`.
- A nil item slice encodes as an empty array.
- If the client lacks `insertReplaceSupport`, an `InsertReplaceEdit` is
  downgraded to a plain `TextEdit` using its replace range.
- `ItemDefaults` apply only to `CompletionList` results and only for fields the
  client advertises in `completionList.itemDefaults`. Provider-supplied defaults
  take precedence.

## Hover

```go
type Provider interface {
	Hover(ctx context.Context, snapshot *document.Snapshot, params lsp318.HoverParams) (protocol.Nullable[lsp318.Hover], error)
}
```

Option: `WorkDoneProgress`. Without options the capability is `hoverProvider:
true`; with work-done progress it advertises `HoverOptions`.

Return `protocol.NullOf[lsp318.Hover]()` when no hover applies. Do not return an
empty `Hover` value; `contents` is required and an empty or unsupported variant
is rejected with `*hover.ValidationError` wrapping `hover.ErrInvalidHover`.

Hover markup is shaped from `textDocument.hover.contentFormat`: Markdown is
used when advertised, plaintext otherwise. A provider can use
`hover.MarkupContent(capabilities, value)` or
`hover.PreferredMarkupKind(capabilities)` for the same rule. An optional hover
`range` must be valid in the snapshot.

## Navigation

`feature/navigation` has optional per-method interfaces. A provider may
implement any subset, and `Register` installs only the methods it implements:

```go
type DefinitionProvider interface {
	Definition(ctx context.Context, snapshot *document.Snapshot, params lsp318.DefinitionParams) (protocol.Nullable[navigation.Result], error)
}

type ReferencesProvider interface {
	References(ctx context.Context, snapshot *document.Snapshot, params lsp318.ReferenceParams) (protocol.Nullable[[]lsp318.Location], error)
}
```

The other optional interfaces are `DeclarationProvider`,
`TypeDefinitionProvider` and `ImplementationProvider` with the matching
generated params and result shapes. Option: `WorkDoneProgress`.

- `navigation.Result` carries either `Locations` or `Links`, never both. Both
  nil or both non-nil is invalid; return `protocol.NullOf[navigation.Result]()`
  for no answer.
- Return `protocol.NullOf[[]lsp318.Location]()` from references when there is
  no answer.
- Link results are emitted as `LocationLink` only when the client advertises
  link support for that method; otherwise they downgrade to `Location` using
  `targetSelectionRange` as the range.
- Every returned URI is validated. Locations targeting open snapshots have
  their ranges validated against those snapshots.
- A references provider must inspect `params.Context.IncludeDeclaration` and
  omit the declaration when it is false. The manager does not filter it for
  you.

## Symbols

```go
type Provider interface {
	DocumentSymbols(ctx context.Context, snapshot *document.Snapshot, params lsp318.DocumentSymbolParams) (lsp318.TextDocumentDocumentSymbolResult, error)
}

type WorkspaceProvider interface {
	WorkspaceSymbols(ctx context.Context, snapshots []*document.Snapshot, params lsp318.WorkspaceSymbolParams) (lsp318.WorkspaceSymbolResult, error)
}
```

Options: `Label`, `WorkDoneProgress` and `WorkspaceSymbols`. Enabling
`WorkspaceSymbols` also registers `workspace/symbol` and requires the provider
to implement `WorkspaceProvider`; otherwise `NewManager` returns
`symbols.ErrInvalidWorkspaceProvider`.

Return hierarchical `[]lsp318.DocumentSymbol` with
`NewTextDocumentDocumentSymbolResultFromSliceDocumentSymbol` or flat
`[]lsp318.SymbolInformation` with the `SliceSymbolInformation` constructor.
Without client hierarchical support, the manager flattens document symbols into
`SymbolInformation` entries.

- Every symbol `range` and `selectionRange` must be valid, with the selection
  range inside the symbol range and every child range inside its parent range.
- Use generated `SymbolKind` and `SymbolTag` constants.
- Workspace providers receive open snapshots in normalized URI order.
- `WorkspaceSymbol` locations with only a URI require the client capability
  `workspace.symbol.resolveSupport`; otherwise return full locations.

## Formatting

```go
type Provider interface {
	Format(ctx context.Context, snapshot *document.Snapshot, params lsp318.DocumentFormattingParams) (protocol.Nullable[[]lsp318.TextEdit], error)
}

type RangeProvider interface {
	FormatRange(ctx context.Context, snapshot *document.Snapshot, params lsp318.DocumentRangeFormattingParams) (protocol.Nullable[[]lsp318.TextEdit], error)
}

type OnTypeProvider interface {
	FormatOnType(ctx context.Context, snapshot *document.Snapshot, params lsp318.DocumentOnTypeFormattingParams) (protocol.Nullable[[]lsp318.TextEdit], error)
}
```

Options: `WorkDoneProgress`, `RangeWorkDoneProgress`, `RangesSupport` and
`OnTypeFormatting`.

- `RangeProvider` registers `textDocument/rangeFormatting` automatically.
- On-type formatting registers only when `Options.OnTypeFormatting` has a
  non-empty `FirstTriggerCharacter` and the provider implements
  `OnTypeProvider`. Otherwise `NewManager` returns
  `formatting.ErrInvalidOnTypeProvider` or
  `formatting.ErrInvalidOnTypeOptions`.
- Returned edits must have valid, non-overlapping ranges in the original
  snapshot. The manager validates them with `document.ApplyTextEdits` rules.
- Return `protocol.NullOf[[]lsp318.TextEdit]()` for no result; a present empty
  or nil slice emits `[]`.
- Formatting runs only when a request arrives; opening or changing a document
  never invokes formatting implicitly.

## Rename

```go
type Result struct {
	Changes map[string][]lsp318.TextEdit
}

type Provider interface {
	Rename(ctx context.Context, snapshot *document.Snapshot, params lsp318.RenameParams) (protocol.Nullable[rename.Result], error)
}

type PrepareProvider interface {
	PrepareRename(ctx context.Context, snapshot *document.Snapshot, params lsp318.PrepareRenameParams) (protocol.Nullable[lsp318.PrepareRenameResult], error)
}
```

Option: `WorkDoneProgress`. `PrepareProvider` registers
`textDocument/prepareRename` and advertises `prepareProvider` only when the
provider implements it.

- Reject an invalid new name with an error wrapping `rename.ErrInvalidNewName`,
  for example `fmt.Errorf("%w: %q is not an identifier", rename.ErrInvalidNewName, params.NewName)`.
  The manager surfaces it as a user-facing `server.RequestError` with
  `RequestFailed` (-32803).
- Edits are validated for valid ranges and overlap against open snapshots and
  syntactically for closed URIs.
- When the client advertises `workspace.workspaceEdit.documentChanges`, the
  manager emits versioned `TextDocumentEdit` entries; otherwise it emits plain
  `changes`.
- Prepare rename results and their ranges are validated against the snapshot.

## Code actions

```go
type Provider interface {
	CodeActions(ctx context.Context, snapshot *document.Snapshot, params lsp318.CodeActionParams) ([]lsp318.TextDocumentCodeActionResult, error)
}

type Resolver interface {
	Resolve(ctx context.Context, action lsp318.CodeAction) (lsp318.CodeAction, error)
}
```

Options: `CodeActionKinds`, `Documentation`, `WorkDoneProgress` and
`ResolveProvider`. `ResolveProvider` registers `codeAction/resolve` and
requires `Resolver`; otherwise `NewManager` returns
`codeaction.ErrInvalidResolver`.

- `textDocument/codeAction` always returns a list. A nil or empty result encodes
  as `[]`.
- Fields are gated by client capabilities: `disabled`, `isPreferred`, `data`
  and `tags` are emitted only when the matching client support is advertised.
  Tags must be valid generated `CodeActionTag` values and in the client's
  value set.
- Workspace edits carried by an action or its resolve result are validated for
  range and overlap correctness.
- Titles and command identifiers must be non-empty. Command entries are returned
  unchanged; the client executes them through `workspace/executeCommand`, which
  dispatches to `srv.HandleCommand`.

## Common provider errors

Managers reject a nil provider or server with feature-specific sentinels such as
`ErrInvalidProvider`, `ErrInvalidServer`, `ErrInvalidSession` and
`ErrDocumentNotOpen`. Result validation failures carry a package-specific
`ValidationError` and sentinel such as `ErrInvalidCompletion`,
`ErrInvalidHover`, `ErrInvalidLocation`, `ErrInvalidSymbolResult`,
`ErrInvalidFormatting`, `ErrInvalidRename` or `ErrInvalidCodeAction`.
Through the server these validation failures become internal errors instead of
sending invalid protocol values.
