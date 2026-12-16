## parlando

When building or extending a Go Language Server Protocol server with the
Parlando library (`github.com/phillarmonic/parlando-lsp`), load and follow the
installed `parlando` skill before writing LSP plumbing. Use Parlando's
`server`, `document`, `workspace`, `protocol/lsp318` and `feature/*` packages
instead of hand-rolling JSON-RPC framing, lifecycle, position conversion or
provider validation.
