# Documents, positions, workspace and edits

This reference covers the `document` and `workspace` packages. Use these types
instead of manual byte, rune, range or line arithmetic.

## Contents

- [URIs](#uris)
- [Line index and snapshots](#line-index-and-snapshots)
- [Document synchronization](#document-synchronization)
- [Text edits](#text-edits)
- [Workspace folders and configuration](#workspace-folders-and-configuration)
- [File loading and overlay](#file-loading-and-overlay)
- [Workspace edits](#workspace-edits)
- [Applying edits to workspace state](#applying-edits-to-workspace-state)

## URIs

`document.ParseURI` validates and normalizes a `DocumentUri`. The scheme is
lowercased, percent escapes are canonical and paths keep decoded bytes. Use the
normalized URI as the document key:

```go
a, err := document.ParseURI("file:///a/b")
if err != nil {
	return err
}
b, err := document.ParseURI("file:///a/%62")
if err != nil {
	return err
}
a.Equal(b)            // true
a.String()            // "file:///a/b"
b.Path()              // "/a/b"
```

Accessors are `Scheme`, `IsFile`, `Path`, `Query` and `Fragment`. Invalid
input matches `document.ErrInvalidURI` and carries `*document.URIError`.

## Line index and snapshots

`document.NewLineIndex` indexes LF, CRLF and lone CR terminators. A trailing
terminator creates an empty final line; an empty document has one empty line;
there is no position between CR and LF.

```go
uri, err := document.ParseURI("file:///workspace/main.go")
if err != nil {
	return err
}
snap, err := document.NewSnapshot(uri, 1, "a\U0001F600\n", lsp318.PositionEncodingKindUTF16)
if err != nil {
	return err
}
pos, err := snap.PositionAt(1) // after "a"
```

The encoding is one of `utf-16` (default when empty), `utf-8` or `utf-32`:

| Encoding | One LSP character unit |
| --- | --- |
| `utf-16` | One UTF-16 code unit; supplementary characters use two units |
| `utf-8` | One UTF-8 byte |
| `utf-32` | One Unicode code point |

Snapshot accessors: `URI`, `Version`, `Text`, `Lines` and `Encoding`. Snapshots
have no mutating methods and remain valid after later document changes or a
close.

Conversions and validation:

- `PositionAt` and `OffsetAt` convert between positions and UTF-8 byte offsets
  in the negotiated encoding. `PositionAtRuneOffset` and `RuneOffsetAt` use
  Unicode code point offsets for the whole text.
- `OffsetAt` is strict and rejects characters past the line end.
  `OffsetAtClamped` clamps to the line end but still rejects missing lines and
  split code points. Use the clamped form only at protocol boundaries.
- An offset inside a UTF-8 code point, inside a UTF-16 surrogate pair or between
  CR and LF returns `*document.PositionError` matching `document.ErrInvalidPosition`.
- `ValidateRange` accepts a valid range whose end is not before its start;
  `ValidateRangeClamped` clamps first. Errors match `document.ErrInvalidRange`
  and carry `*document.RangeError`.
- `RangeOffsets` and `RangeOffsetsClamped` return half-open UTF-8 byte offsets.
  `NormalizeRange` clamps overlong characters and returns the equivalent range.
  `ContainsRange` and `ComparePositions` compare valid positions and ranges.

## Document synchronization

The server runtime owns per-session document synchronization. In handlers, use
`session.Snapshot(uri)`, `session.Snapshots()` and `session.Document(uri)`.
Do not register `textDocument/didOpen`, `didChange` or `didClose` yourself.

The underlying `document.Store` is available for lower-level use and testing:

```go
store, err := document.NewStore(document.StoreOptions{
	Encoding: lsp318.PositionEncodingKindUTF16,
	Logger:   logger,
})
if err != nil {
	return err
}
err = store.DidOpen(lsp318.DidOpenTextDocumentParams{
	TextDocument: lsp318.TextDocumentItem{
		URI:        "file:///workspace/main.go",
		LanguageID: lsp318.LanguageKindGo,
		Version:    1,
		Text:       "package main\n",
	},
})
```

Synchronization behavior:

- `DidOpen` adds a document. A duplicate open logs `ErrDuplicateOpen` and
  replaces the record with the new text and version.
- `DidChange` applies full and ranged changes in array order, each seeing the
  previous result. The version must be greater than the current version. An
  invalid range, stale version or unknown event logs the violation and returns a
  typed error such as `ErrStaleVersion` or `*document.ChangeError`; the old
  content and version stay in place. A successful array advances the version
  once.
- `DidSave` is accepted only when save notifications are enabled or a save
  handler is registered. Optional text replaces the snapshot text at the current
  version.
- `DidClose` removes the document; a reopened document may restart its version.
- `WillSave` and `WillSaveWaitUntil` dispatch only when their handlers are
  registered. `WillSaveWaitUntil` returns an empty slice when no handler exists
  or the handler returns nil.

## Text edits

`document.ApplyTextEdits` applies `lsp318.TextEdit` values to an immutable
snapshot and returns the resulting text:

```go
text, err := document.ApplyTextEdits(snap, []lsp318.TextEdit{{
	Range: lsp318.Range{
		Start: lsp318.Position{Line: 0, Character: 8},
		End:   lsp318.Position{Line: 0, Character: 12},
	},
	NewText: "world",
}})
```

- All ranges refer to the original snapshot before any edit.
- Overlapping ranges are rejected. Touching ranges are allowed. Multiple inserts
  at one position keep array order. An insert at a replacement start comes
  before the replacement text.
- Invalid ranges or overlaps abort the whole operation with
  `*document.EditError` naming the edit index and wrapping
  `document.ErrInvalidEdit` plus `document.ErrInvalidRange` or
  `document.ErrOverlappingEdits`.
- `document.FormattingEdits` converts `document.OffsetTextEdit` values in
  half-open UTF-8 byte offsets to client-ready `TextEdit` values.
- `document.RenameEdits` validates rename range edits for overlap.
- `document.ValidateSnippetEdits` applies range and overlap rules to snippet
  edits. Parlando represents snippets but does not expand them:
  `document.ApplySnippetEdits` returns `document.ErrUnsupportedSnippet`.

## Workspace folders and configuration

`workspace.Workspace` tracks workspace folders:

```go
folders := workspace.NewWorkspace()
if err := folders.Initialize(params); err != nil {
	return err
}
if err := folders.DidChangeWorkspaceFolders(foldersParams); err != nil {
	return err
}
current := folders.Folders()
```

`Initialize` uses `workspaceFolders` when the client advertises workspace
folder support and otherwise falls back to `rootUri` or `rootPath`. Duplicate
normalized folder URIs collapse in first-seen order. `Folders` returns a copy.

`workspace.Configuration` caches sections fetched through a
`workspace.ConfigurationSource`. The session client proxy implements that
interface:

```go
config := workspace.NewConfiguration(workspace.ConfigurationOptions{
	Source:    session.Client(),
	Supported: true,
})
config.SetClientCapabilities(params.Capabilities)
value, err := config.Get(ctx, "tiny")
if errors.Is(err, workspace.ErrConfigurationUnsupported) {
	// The client did not advertise workspace.configuration.
}
if err := config.DidChangeConfiguration(ctx, change); err != nil {
	return err
}
```

When the client does not support configuration, `Get`, `Refresh` and
`DidChangeConfiguration` return `*workspace.ConfigurationError` wrapping
`ErrConfigurationUnsupported` and never call the source. A source error or
wrong item count leaves the previous cache intact. A nil source returns
`ErrConfigurationSourceMissing` and a wrong-sized response returns
`ErrInvalidConfiguration`.

## File loading and overlay

`workspace.FileLoader` reads file URIs. `workspace.NewOSLoader` percent-decodes
paths, resolves them and rejects paths outside configured roots unless
`AllowOutsideRoot` is set. Failures are `*workspace.FileError` values wrapping
sentinels such as `ErrFileNotFound`, `ErrFilePermission`, `ErrOutsideRoot`,
`ErrUnsupportedScheme` and `ErrFileRead`.

`workspace.Overlay` prefers an open snapshot from a `DocumentSource` such as
`*document.Store` or `*workspace.State` and otherwise loads through the file
loader:

```go
loader, err := workspace.NewOSLoader(workspace.OSLoaderOptions{
	Roots: []string{workspaceRoot},
})
if err != nil {
	return err
}
overlay, err := workspace.NewOverlay(workspace.OverlayOptions{
	Documents: store,
	Loader:    loader,
})
if err != nil {
	return err
}
snapshot, err := overlay.Read(ctx, "file:///workspace/main.tiny")
```

An empty overlay encoding inherits the document source encoding and otherwise
defaults to `utf-16`. With no open document and no loader, `Read` returns a
`FileError` wrapping `ErrNoLoader`.

## Workspace edits

`workspace.Edit` is an immutable `WorkspaceEdit` description.
`workspace.NewEditBuilder` adds `changes` or ordered `documentChanges`
operations (`TextDocumentEdit`, `CreateFile`, `RenameFile`, `DeleteFile`),
annotations and optional 3.18 apply metadata:

```go
builder := workspace.NewEditBuilder()
if err := builder.AddAnnotation("rename", lsp318.ChangeAnnotation{
	Label:             "Rename symbol",
	NeedsConfirmation: new(true),
}); err != nil {
	return err
}
version := int32(1)
if err := builder.AddAnnotatedTextEdit(uri, &version, lsp318.AnnotatedTextEdit{
	Range:        editRange,
	NewText:      "newName",
	AnnotationID: "rename",
}); err != nil {
	return err
}
if err := builder.AddCreateFile("file:///workspace/new.tiny", nil, nil); err != nil {
	return err
}
edit, err := builder.Build()
```

`Build` validates URIs, operation kinds and annotation references. Accessors
return copies. `Edit.Encode(profile, caps)` serializes deterministically through
Jsonetto and the generated profile marshalers;
`Edit.EncodeApplyParams(profile, caps, label)` encodes the surrounding
`ApplyWorkspaceEditParams` with 3.18 metadata gated correctly. A snippet edit
under `Profile317` or a compatible session without snippet support returns
`*protocol.ProfileError`.

## Applying edits to workspace state

`workspace.State` is an in-memory workspace of open documents, virtual files
and folders. `workspace.ApplyEdit` applies an `Edit` atomically without disk
writes:

```go
state, err := workspace.NewState(workspace.StateOptions{
	Loader: loader,
})
if err != nil {
	return err
}
if err := state.DidOpen(lsp318.DidOpenTextDocumentParams{
	TextDocument: lsp318.TextDocumentItem{
		URI:        "file:///workspace/main.tiny",
		LanguageID: "tiny",
		Version:    1,
		Text:       "let name = value\n",
	},
}); err != nil {
	return err
}
result, err := workspace.ApplyEdit(state, edit)
```

- When `documentChanges` is present, operations run in order and `changes` is
  ignored. Otherwise `changes` applies each document in sorted URI order.
- A versioned `TextDocumentEdit` applies only to an open document at that exact
  version; a null version skips the check.
- Edits in one document follow `document.ApplyTextEdits` overlap and insert
  ordering rules.
- Create and rename honor `overwrite` and `ignoreIfExists` with overwrite
  winning when both are set. Delete honors `recursive` and
  `ignoreIfNotExists`.
- Snippet edits cannot be applied as plain text and return
  `document.ErrUnsupportedSnippet`.
- If any operation fails, no part of the edit takes effect, edited open
  documents keep their old versions and `*workspace.ApplyError` names the
  operation index and cause.
- After success, each edited open document advances its version once. The
  result lists structured operations, used annotations and whether any used
  annotation requires confirmation.
- `workspace.DryRunEdit` performs the same validation and returns operations
  without mutating state. Use it to check candidate rename or code-action edits
  against overlays before sending them to the client.
