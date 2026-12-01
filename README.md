# agy-quota

Ultra-low latency CLI monitor for Google Antigravity (`antigravity-tools` / Cloud Code PA) model quotas.

Queries `retrieveUserQuotaSummary` and `fetchAvailableModels` in parallel using Python stdlib (~400-500 ms live, ~1 ms cached), with zero third-party dependencies.

## Features

- **Group & Model Quotas:** Displays `Gemini Models` and `Claude and GPT models` (5-hour & weekly buckets) plus active per-model quotas.
- **Zero Dependencies:** Pure Python 3 stdlib.
- **Local Cache Mode (`-c`):** Instant offline read from `~/.antigravity_tools/accounts/*.json`.
- **Multi-Account (`-a` / `<query>`):** Query all accounts or filter by index, name, or email.
- **JSON (`-j`) & Watch (`-w`) Modes:** Scriptable output and live terminal refresh.

## Installation

```bash
git clone https://github.com/msncakma/agy-quota.git
cd agy-quota
chmod +x agy-quota
ln -sf "$(pwd)/agy-quota" ~/.local/bin/agy-quota
ln -sf ~/.local/bin/agy-quota ~/.local/bin/quota
```

## OAuth Configuration

`agy-quota` reads OAuth client credentials (used for automatic token refresh) from either:
1. Environment variables `AGY_OAUTH_CLIENT_ID` and `AGY_OAUTH_CLIENT_SECRET`, or
2. `~/.antigravity_tools/oauth.json`:
   ```json
   {
     "client_id": "...",
     "client_secret": "..."
   }
   ```

## Usage

```bash
quota            # Live quota for active account
quota -c         # Read from local cache (~1 ms)
quota -a         # Query all registered accounts
quota 2          # Query 2nd account
quota -j         # JSON output
quota -w 5       # Watch mode (refresh every 5s)
```
