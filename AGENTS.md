# plasmarec

Read `CLAUDE.md` first: it covers the recording method, the microphone rules and the packaging.

## Code Review Rules

### Recordings must be safe

- Treat anything that could lose or truncate a finished recording, record another monitor than the chosen one, or put microphone sound from outside a call into the file as P1.
- Capture goes through the desktop portal, never through KMS.

### Dependency updates

- For a major update, or a minor one below 1.0, read the release notes of every version in between and check each place the project uses it.
- For an update to a GitHub Action, compare the inputs and outputs the files in `.github/` use with the new version, and check whether it needs another runner, Node version or token permission. Actions stay pinned to a full commit hash with the version in a comment.
- There are no PyPI runtime dependencies on purpose. Treat a new one as P2.
- `uv.lock` must match `pyproject.toml`. For a new `ruff` or `mypy`, check that its new default rules pass on this code.
