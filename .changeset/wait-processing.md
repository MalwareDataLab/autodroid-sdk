---
'autodroid': minor
---

Add `processing wait` (`wait_processing`, SDK `processing.waitOne`): it waits for a processing run to finish and returns it as `processing show` does, as soon as the run is SUCCEEDED, FAILED or CANCELLED, or its current state after `timeoutSeconds` (default 25, at most 90). The descriptions of `processing show` and `processing run` point to it.

`autodroid mcp` sends a progress notification every 5 seconds while a tool runs, when the client asked for progress, so MCP clients no longer cut a tool call at 60 seconds.
