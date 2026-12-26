# notion-sql

Level: Installed by others

Read [CONTRIBUTING.md](CONTRIBUTING.md) before changing this repository.

Use `KofTwentyTwo/standards` on `main` at `~/.local/share/standards`. For a fresh copy, run `git clone --depth 1 --branch main git@git.kof22.com:KofTwentyTwo/standards.git ../kof-standards` in bash.
Read `CORE.md`, `practice/agents.md`, `code/README.md` and `practice/changes.md`. For the files you change, see `code/rust.md`, `code/shell.md`.

## Commands

```bash
cargo fmt --check && cargo clippy --all-targets --all-features -- -D warnings && cargo test
```

## Map

`src/` contains the SQL parser and Notion client. `docs/` covers supported operations.

## Traps

Use fixture databases for parser and API tests. Never test mutations against a live workspace.

## Differences

None.
