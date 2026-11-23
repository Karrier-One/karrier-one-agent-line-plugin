---
name: status
description: Show your Agent Line numbers, balances and recent outbound calls
---

Use the agent-line skill to give me a short status report. Change nothing.

1. `list_numbers`: each line, whether it is usable for AI calls, and whether an inbound AI answers it.
2. `get_communications_usage`: voice seconds and SMS remaining per line, and this month's usage. Warn me if a line
   has less than about 30 voice seconds left.
3. `list_calls` with a limit of 5: the latest outbound calls with status and outcome. Point out any preview still
   waiting for approval (`approval_required`) and any call stuck in `created`.

Remind me that inbound calls are not listed.
