# AGENTS.md

This file provides guidance to AI coding agents and reviewers working with code
in this repository.

## Project

`block-dn` is a single-binary Go HTTP server that fetches Bitcoin headers,
BIP-157/158 compact filters, and (optionally) BIP-352 silent-payment tweak data
from a `bitcoind` backend, batches them into fixed-size static files on disk,
and serves them over HTTP for CDN distribution. It also exposes proxied
endpoints for blocks, raw transactions, UTXOs, merkle proofs, and fee
estimates. See README.md for user-facing details.

## Common commands

- `make build` — compile binary into the working directory.
- `make install` — install to `$GOPATH/bin` (preferred way to get the CLI).
- `make unit` — run all unit tests. Tests use `-tags="bitcoind integration dev"`
  and spin up a real `bitcoind` via the lnd test harness, so a `bitcoind` binary
  must be on `PATH`. CI installs it via `scripts/install_bitcoind.sh <version>`.
- `make unit case=<RegexOrTestName>` — run a single test (passed as `-run=`).
- `make fmt` — run `gosimports`, `gofmt -s`, then `goformat --optimize`
  (config in `goformat.toml`) over all non-vendor `.go` files.
- `make fmt-check` — fails if `make fmt` would produce changes (CI gate).
- `make lint` — run `golangci-lint` via the version pinned in `go.mod` (`go tool
  golangci-lint`); config in `.golangci.yml`.

The CI workflow (`.github/workflows/main.yml`) runs `make fmt-check`,
`make lint`, and `make unit`. Match that locally before pushing.

## Architecture

All code lives in `package main` at the repo root — there are no subpackages.
The big picture:

- **`main.go`** parses cobra flags, selects chain params (mainnet / testnet /
  testnet4 / signet / regtest), sets up `btclog`-based logging, and starts the
  server. Regtest gets smaller per-file batch sizes
  (`DefaultRegtestHeadersPerFile`, etc.).
- **`server.go`** wires everything together. On `start()` it:
  1. Connects to bitcoind via `rpcclient`.
  2. Preloads the height→hash cache by re-reading every on-disk header file
     (`heightToHashCache.loadFromHeaders`).
  3. Verifies the cache's tip block matches the backend (mismatch ⇒ refuse to
     start; this catches reorgs that crossed the previous run).
  4. Launches the HTTP server, then background goroutines for each enabled file
     type (headers, filters, optional SP tweaks). Each goroutine catches up to
     the tip, sets `startupComplete`, then polls `GetBlockCount` every
     `blockPollInterval` (1s) for new blocks.
  Errors from any goroutine flow through `s.errs` (a `fn.ConcurrentQueue`) and
  trigger shutdown.
- **`heightToHashCache`** (`height-to-hash-cache.go`) is the single source of
  truth for height→hash lookups during indexing. It's seeded from disk so
  restarts don't re-hit bitcoind for every height.
- **File producers** — `headerFiles`, `cFilterFiles`, `spTweakFiles`. Each one
  follows the same pattern: hold an in-memory map of items for the current
  batch, write a file every `<N>PerFile` blocks (`block-NNNNNNN-NNNNNNN.<ext>`),
  then `clearData()`. The file naming convention is critical — `lastFile()`
  parses the trailing height out of the filename to resume after restart, and
  the request handlers reconstruct the filename deterministically from a
  requested start height.
- **`handlers.go`** registers all routes on a `gorilla/mux` router (see
  `createRouter`) and implements them. The generic `heightBasedRequestHandler`
  serves any static-file endpoint: if the file exists on disk, stream with a
  1-year cache header; if the requested range falls inside the current
  unflushed batch, serialize from memory with a 1s cache header; otherwise
  validate the start height aligns with `entriesPerFile` and 400. There's also
  an "import" variant that prepends a small metadata header (network ID,
  version, file type, start height) used by `neutrino`-style importers.
- **Light mode** (`--light-mode`) skips all file producers and the h2h cache
  preload. Only `/status`, block, tx, utxo, and fee endpoints work; the
  height-based file endpoints return 503 `errUnavailableInLightMode`.
- **SP tweak indexing** (`--index-sp-tweak-data`) is opt-in and expensive: it
  needs every block from Taproot activation onward, plus an LRU cache of
  previous output scripts (`--prev-out-cache-size-mib`, default 1024 MiB) to
  resolve Taproot inputs. Activation heights are hardcoded in
  `TaprootActivationHeights` (`silent-payments-files.go`).
- **`index.html`** is `//go:embed`-ed and served at `/` and `/index.html`. It
  can be overridden at runtime via `--index-page`.

### Reorg handling

The server is mostly append-only and assumes a `--reorg-safe-depth` worth of
confirmations before a block becomes part of a file (default 6 mainnet, 100
testnet — auto-bumped in `main.go`). The startup cache-vs-backend hash check
in `server.start()` is the main guard against reorgs that happened while the
server was down; deeper handling is intentionally minimal.

## Code style

### Formatting is automated

Run `make fmt` before committing; CI fails (`make fmt-check`) if it would
change anything. Besides `gosimports` and `gofmt`, it runs `goformat`, which
enforces the lnd-style layout rules: the 80-character line limit (tabs count as
8 spaces), wrapping of long function calls, function definitions and string
literals, the compact form of log and error formatting calls, structured log
layout, blank lines between `switch`/`select` cases and after multi-line
function signatures, and reflowing of overlong comments.

- Don't hand-tune any of the above, let `make fmt` do it.
- goformat reports lines it cannot shorten by itself (for example a single
  very long identifier); restructure those by hand.
- During code reviews, do not comment on formatting or line length; that is
  left to the tooling.

### Readability and comments

- Readable code is the most important requirement for any commit created.
- Comments must not explain the code 1:1 but instead explain the _why_ behind a
  certain block of code, in case it requires contextual knowledge.
- Every function must be commented with its purpose and assumptions.
- Function comments must begin with the function name.
- Function comments should be complete sentences.
- Exported functions require detailed comments for the caller.

**WRONG**
```go
// generates a revocation key
func DeriveRevocationPubkey(commitPubKey *btcec.PublicKey,
	revokePreimage []byte) *btcec.PublicKey {
```
**RIGHT**
```go
// DeriveRevocationPubkey derives the revocation public key given the
// counterparty's commitment key, and revocation preimage derived via a
// pseudo-random-function. In the event that we (for some reason) broadcast a
// revoked commitment transaction, then if the other party knows the revocation
// preimage, then they'll be able to derive the corresponding private key to
// this private key by exploiting the homomorphism in the elliptic curve group.
//
// The derivation is performed as follows:
//
//   revokeKey := commitKey + revokePoint
//             := G*k + G*h
//             := G * (k+h)
//
// Therefore, once we divulge the revocation preimage, the remote peer is able
// to compute the proper private key for the revokeKey by computing:
//   revokePriv := commitPriv + revokePreimge mod N
//
// Where N is the order of the sub-group.
func DeriveRevocationPubkey(commitPubKey *btcec.PublicKey,
	revokePreimage []byte) *btcec.PublicKey {
```
- In-body comments should explain the *intention* of the code.

**WRONG**
```go
// return err if amt is less than 546
if amt < 546 {
	return err
}
```
**RIGHT**
```go
// Treat transactions with amounts less than the amount which is considered dust
// as non-standard.
if amt < 546 {
	return err
}
```

### Logical stanzas

- Segment code into logical stanzas separated by newlines, each introduced by
  a comment where it isn't self-explanatory.

**WRONG**
```go
	witness := make([][]byte, 4)
	witness[0] = nil
	if bytes.Compare(pubA, pubB) == -1 {
		witness[1] = sigB
		witness[2] = sigA
	} else {
		witness[1] = sigA
		witness[2] = sigB
	}
	witness[3] = witnessScript
	return witness
```
**RIGHT**
```go
	witness := make([][]byte, 4)

	// When spending a p2wsh multi-sig script, rather than an OP_0, we add
	// a nil stack element to eat the extra pop.
	witness[0] = nil

	// When initially generating the witnessScript, we sorted the serialized
	// public keys in descending order. So we do a quick comparison in order
	// to ensure the signatures appear on the Script Virtual Machine stack in
	// the correct order.
	if bytes.Compare(pubA, pubB) == -1 {
		witness[1] = sigB
		witness[2] = sigA
	} else {
		witness[1] = sigA
		witness[2] = sigB
	}

	// Finally, add the preimage as the last witness element.
	witness[3] = witnessScript

	return witness
```

### Structured logging

- **Static messages:** Use key-value pairs instead of formatted strings for the
  `msg` parameter.
- **Key-value attributes:** Use `slog.Attr` helper functions.

**WRONG**
```go
log.DebugS(ctx, fmt.Sprintf("User %d just spent %.8f to open a channel",
	userID, 0.00154))
```

**RIGHT**
```go
log.InfoS(ctx, "Channel open performed",
	slog.Int("user_id", userID),
	btclog.Fmt("amount", "%.8f", 0.00154))
```

### Log levels

- Available levels: `trace`, `debug`, `info`, `warn`, `error`, `critical`.
- Only use `error` for internal errors not triggered by external sources.

## Testing

- Unit tests must always use the `require` library
  (`github.com/stretchr/testify/require`). Either table driven unit tests or
  tests using the `rapid` library (`pgregory.net/rapid`) are preferred.
- See [Common commands](#common-commands) for how to run all or a single test.

## Git commit messages

- **Subject line:**
    - Format: `subsystem: short description of changes`
    - All code is in `package main`, so `subsystem` is the file or area
      primarily affected (e.g. `handlers`, `verify`, `index.html`, `docker`).
    - For multiple areas, use `+` as a delimiter (e.g. `handlers+main_test`).
    - For widespread changes, use `multi:`.
    - Keep it under 50 characters.
    - Use the imperative, present tense (e.g. "Fix bug", not "Fixed bug").

- **Message body:**
    - Separate from the subject with a blank line.
    - Explain the "what" and "why" of the change.
    - Wrap text to 72 characters.
    - Use bullet points for lists.
