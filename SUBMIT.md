# Zed extension — submission instructions

Unlike the rest of Tier 5, this genuinely needed compiled code — Zed's
context-server discovery only works through a real extension, no config
snippet exists. Built and verified against the actual current
`zed_extension_api` (0.7.0, confirmed the latest published version), not
guessed: pulled the real, live `zed-extensions/postgres-context-server`
source via `gh api` as a reference implementation (Max Brunsfeld / Zed's own
team, the closest thing to an authoritative example) and adapted it.

## What's here

```
Cargo.toml                              zed_extension_api = "0.7.0"
extension.toml                          id = "anakin", schema_version = 1
src/anakin_context_server.rs            the Extension impl
configuration/installation_instructions.md
configuration/default_settings.jsonc
```

**Verified, not assumed:**
- `cargo check` passes against the real crate (native target).
- `cargo build --release --target wasm32-wasip1` produces a real 371KB
  `.wasm` binary — the actual artifact Zed would load.

**One deliberate deviation from the reference implementation**: the
Postgres example always installs the npm package's `latest` version
(`zed::npm_package_latest_version`). This extension pins to `0.2.1` instead
(`PINNED_VERSION` constant in `anakin_context_server.rs`) — same reasoning
as `agent-skills`' plugin manifests (see that repo's README § Versioning):
a reviewed extension version shouldn't be able to pull in an unreviewed npm
release out from under it. Bump the constant deliberately, alongside a
version bump of this extension, when `@anakin-io/mcp` ships something new
worth picking up.

## Steps (needs the account owner)

1. Push this directory as its own repo, e.g.
   `Anakin-Inc/zed-anakin-context-server` (matches `extension.toml`'s
   `repository` field — update it if the actual repo name differs).
2. Test locally first: Zed → Extensions → Install Dev Extension → point at
   this directory. Zed handles the actual wasm build/load — the manual
   `cargo build --target wasm32-wasip1` above was just to prove the code is
   real and compiles, not a substitute for testing inside Zed itself, which
   hasn't been done.
3. Fork `zed-industries/extensions`, add this repo as a git submodule
   (their standard extension submission mechanism), open a PR.

## Not done

Compiles and produces a real wasm binary, but has never been loaded inside
an actual Zed instance — needs the account owner to do the "Install Dev
Extension" test (step 2) before this is genuinely verified working, not
just verified compiling.
