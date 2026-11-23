---
name: pay
description: Request a USDC payment for you to approve in Karrier One (Testnet test funds unless you say mainnet)
argument-hint: <user:name | phone:+number | 0x address> <amount in USDC> [testnet|mainnet] [what it is for]
---

Use the agent-line skill to request this payment: $ARGUMENTS

1. Take the recipient, amount and network from my arguments, and only from me. The network is `testnet` (test funds)
   unless I wrote `mainnet`. Ask me for a missing recipient or amount.
2. Convert the amount to `amount_raw` in USDC's 6 decimals (0.01 USDC is `10000`). Refuse an amount with more than 6
   decimals.
3. Show me the recipient, amount, network (say "real funds" for mainnet), description and an expiry one hour from
   now, and ask whether to create the request. Do not call `request_payment` until I approve this preview.
4. Call `request_payment` with `kind` `staff_transfer`, the expiry you showed, and a `quote_reference` and stable
   `idempotency_key` built from this request using only letters, digits and `. _ : / -`.
5. Report the request id, the recipient wallet and label it returned, and the `approval_url`. Tell me nothing is paid
   until I approve and sign it there. On Testnet I sign with an external wallet such as Slush set to Testnet, holding
   Testnet USDC and SUI; the K1 wallet signs Mainnet only.
6. When I ask, check it with `get_payment_status` on the same network. Never create a second request to retry one.
