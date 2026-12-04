# Usage examples

Connect your MCP client using the [setup guide](../README.md). Each example uses your configured Angel One account.

| Task | Example prompt |
| --- | --- |
| Find an instrument | Search NSE for SBIN and show the matching symbol and token. |
| Check a quote | Get the last traded price for SBIN on NSE. |
| Read candles | Get 15-minute candles for SBIN on NSE for the previous trading session. |
| Check your portfolio | Show my holdings, open positions, and available margin. |
| Check recent orders | List today’s orders and trades. |
| Try a simulated order | With dry-run enabled, simulate a limit buy of one SBIN share on NSE at a price I specify. |

Keep `DRY_RUN_MODE=true` while trying order examples. The account and market-data tools continue to retrieve live data.
