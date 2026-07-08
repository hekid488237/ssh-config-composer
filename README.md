# ssh-config-composer

Compose a single OpenSSH client configuration from ordered host fragments. The build is deterministic: the manifest fixes fragment order, the writer replaces the output only when bytes change, and `--check` reports drift without touching the target.

## Quick start

Run from the repository root:

```sh
bin/ssh-config-build --manifest config/compose.toml --output build/ssh_config
```

Sample output:

```text
wrote build/ssh_config (2 fragments, 27 lines)
```

Inspect the result before installing it:

```sh
sed -n '1,40p' build/ssh_config
```

## Manifest format

`config/compose.toml` is a small TOML document. Only two keys are read by the builder:

```toml
output = "build/ssh_config"
fragments = [
  "fragments/00-base.conf",
  "fragments/10-work.conf",
]
```

Fragment paths are resolved from the current working directory and appear in the output in exactly the order listed. Missing files are treated as build errors; the builder does not silently skip them.

## Composition rules

- A generated header is written once at the top.
- Each fragment is preceded by a comment naming its source path.
- Fragment contents are copied byte for byte.
- The temporary file is moved into place only after a complete write.
- An unchanged output is left untouched, so mtimes remain stable.

## Options

| Flag | Default | Purpose |
| --- | --- | --- |
| `--manifest PATH` | `config/compose.toml` | TOML manifest with `output` and `fragments`. |
| `--output PATH` | manifest value | Override the destination file. |
| `--check` | off | Compare the composed result with the current output; exit 1 on drift. |
| `--list` | off | Print fragment paths in manifest order. |
| `--help` | off | Show usage and exit 0. |

## Check mode

`--check` is intended for CI and pre-commit hooks:

```sh
bin/ssh-config-build --check
```

When the output is current, the command exits 0 and prints nothing. When it differs, the command prints a unified diff and exits 1. The target file is never modified in check mode.

## Project layout

```text
bin/ssh-config-build      command entry point
lib/compose.sh            manifest parsing and composition helpers
config/compose.toml       default manifest
fragments/                ordered host fragments
tests/test_build.sh       integration checks
```

## Development and tests

```sh
bash -n bin/ssh-config-build lib/compose.sh tests/test_build.sh
shellcheck -S error bin/ssh-config-build lib/compose.sh tests/test_build.sh
tests/test_build.sh
```

The tests use temporary directories and do not read the user's real SSH configuration.

## Limitations

The manifest reader supports the array-of-strings form shown above; nested TOML tables and inline fragment objects are not interpreted. The builder composes text only and does not validate OpenSSH directive semantics.

## License

MIT. See `LICENSE`.
