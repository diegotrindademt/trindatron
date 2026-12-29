# TRINITY MEMORY

This directory is a placeholder for the data persistence layer described in the
[architecture overview](../../TRINITY_ARCHITECTURE.md). The [project manifest](pyproject.toml)
sets `package = false`. There is no separate memory service to install or run here.

## User memories in `packages/core`

- [API routes](../core/src/api/routes/memories.py) handle requests under `/users/me/memories`.
- The [memory service](../core/src/services/memory_service.py) stores, lists and deletes
  [memory records](../core/src/models/memory.py).
- [Prompt selection](../core/src/prompting/memory_context.py) chooses memories relevant to a request.

## Integration tests

Run the API and prompt tests from the repository root.

```sh
cd packages/core
uv run pytest -q tests/integration/test_memories.py tests/integration/test_memory_context_injection.py
```
