---
name: call
description: Preview an Agent Line AI phone call, then place it only after you approve
argument-hint: <phone number> <what the call should achieve>
---

Use the agent-line skill to prepare this phone call: $ARGUMENTS

1. Call `list_numbers` and pick the usable `voip_did` line (ask me if there is more than one).
2. Call `get_communications_usage` and warn me if the line is almost out of voice time.
3. Call `preview_call` with a clear goal, a realistic `maxDurationSeconds` (default to 180 unless I say otherwise) and
   `transcriptMode` `"none"` unless I asked for a transcript.
4. Show me the preview and ask whether to place the call. Do not call `confirm_call` until I approve this preview.
