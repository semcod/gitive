# Error Catalog — semcod/gitive

Consumer error catalog required by `wellmanifest/logs` for `semcod/gitive`.

## Operational Error Surface (`src/gitive/`)

| Exception | Source | Summary |
| --- | --- | --- |
| `ValueError` | `src/gitive/cli.py`, `src/gitive/capacity.py`, `src/gitive/cleanup.py` | Validation failures for invalid byte sizes, missing data directory, unknown project/ticket, missing private copy, invalid `--env` pair, invalid menu selection, or non-TTY interactive prompt. |
| `RuntimeError` | `src/gitive/cli.py` | HTTP API failures returned by the Gitive backend (`urllib.error.HTTPError` unwrapped from JSON `error` field). |
| `SystemExit` | `src/gitive/cli.py`, `src/gitive/browser_shortcut.py` | CLI converts `(RuntimeError, ValueError, OSError)` into exit messages and propagates `exit_code` from `twin exec`/`test`. |

## Runbook Registration Rule

Whenever `semcod/gitive` introduces a custom structured error code `{CODE}`, register it in this catalog with a matching `errors/{CODE}.md` runbook.
