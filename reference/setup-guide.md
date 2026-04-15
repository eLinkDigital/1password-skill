# One-Time Setup: 1Password CLI for AI Coding Tools

Complete this once. After that, use the `/1password` skill to add new credentials as needed.

## What This Solves

AI coding tools (Claude Code, Cursor, Windsurf, etc.) run shell commands in a sandboxed environment. When they need API keys, the temptation is to hardcode them in config files or `.env` files. This is a security problem:

- Your AI assistant can read those files and accidentally display your secrets in the chat
- Secrets sit on disk in plaintext
- If you share configs, you risk leaking credentials

This setup uses 1Password CLI so secrets are resolved at runtime and never exist on disk.

## Disclaimer

This is my personal setup, not security advice. Your threat model may differ. If you're handling payment processor keys, HIPAA data, or anything where a compromise would be catastrophic, consult someone who specializes in application security. This guide is aimed at solo developers and small teams trying to stop leaking API keys to AI coding tools.

## Prerequisites

- A 1Password account
  - **Tier 1 (biometric):** Any plan works, including Individual/Family
  - **Tiers 2 & 3 (service account):** Requires Teams, Business, or Enterprise (service accounts are paid-plan only)
- macOS, Linux, or Windows with 1Password CLI support

---

## Choose Your Approach

Three auth tiers. Pick based on your threat model and how often you run AI coding tools. All three use `op run` and `op://` references the same way -- the only thing that changes is how your shell gets permission to resolve them.

### Tier 1: Biometric Only (Highest Security, Most Friction)

- Touch ID (or Windows Hello) required every time a process needs secrets
- No service account token stored anywhere
- Best for: highly sensitive production keys, infrequent AI tool usage, or if you just want maximum certainty

**To use this tier:** Install the 1Password **desktop app** and enable **"Integrate with 1Password CLI"** in Developer settings. Skip Steps 2, 3, and 4 below. Jump to Step 5.

### Tier 2: Service Account, Manual Per-Session (Balanced)

- Service account token stored in OS Keychain
- You manually export it at the start of each terminal session (one command)
- Zero prompts within a session, but new terminals start locked
- Best for: most people who want a thoughtful middle ground

**To use this tier:** Follow all steps, but in Step 4 **do NOT add the export to your `.zshrc`**. Instead, paste the export command into your terminal manually when you start working. Close the terminal and your session is locked again.

### Tier 3: Service Account, Auto-Loaded (Frictionless)

- Service account token stored in OS Keychain
- Auto-loaded into every shell via `.zshrc`
- Zero prompts, ever. Any terminal, any tool, always unlocked.
- Best for: heavy AI tool users, multiple MCP servers, agentic workflows

**To use this tier:** Follow all steps as written. This is the default path in this guide.

**Tradeoff summary:** If your laptop is compromised at the user level, Tier 3 is already unlocked. Tier 2 requires the attacker to also get at the Keychain (or wait for you to export). Tier 1 requires a biometric spoof. In all three cases, a truly compromised machine is a much bigger problem than 1Password can solve.

---

## Step 1: Install 1Password CLI

**macOS:**
```bash
brew install 1password-cli
```

**Linux:**
See https://developer.1password.com/docs/cli/get-started/

Verify it's installed:
```bash
op --version
```

## Step 2: Create a Service Account

A service account authenticates without biometric prompts (Touch ID, Windows Hello). This means your AI tool can resolve secrets silently.

1. Sign in at **1password.com**
2. Go to **Developer** (sidebar) > **Service Accounts**
3. Click **Create Service Account**
4. Name it something descriptive (e.g., "Claude Code Automation")
5. Grant **read-only** access to the vault(s) containing your API credentials
6. Save the token (starts with `ops_`) -- it only displays once

## Step 3: Store the Token Securely

**macOS (Keychain):**
```bash
security add-generic-password -a "$(whoami)" -s "op-service-account-token" -w "YOUR_OPS_TOKEN_HERE" -U
```

**Linux (secret-tool or encrypted file):**
```bash
secret-tool store --label="1Password Service Account" service op-service-account-token
```

Do NOT put the token in a plaintext file, `.bashrc`, or `.env`.

## Step 4: Load the Token in Your Shell

**Tier 3 (Auto-loaded) -- add to your shell profile:**

macOS (`~/.zshrc`):
```bash
export OP_SERVICE_ACCOUNT_TOKEN="$(security find-generic-password -s 'op-service-account-token' -w 2>/dev/null)"
```

Linux (`~/.bashrc` or `~/.zshrc`):
```bash
export OP_SERVICE_ACCOUNT_TOKEN="$(secret-tool lookup service op-service-account-token 2>/dev/null)"
```

This loads the token on every new shell session. Your AI tool inherits the environment, so it works automatically.

**Tier 2 (Manual per-session) -- run it by hand at the start of each session:**

Open a terminal, paste the same command above, hit enter. That shell now has access until you close it. Any new terminal starts locked.

**Tier 1 (Biometric) -- skip this step entirely.** Touch ID handles auth per-process.

## Step 5: Create Your .env File

Create `~/.env` with `op://` references instead of actual values:

```
OPENAI_API_KEY=op://YourVault/OpenAI/credential
STRIPE_SECRET_KEY=op://YourVault/Stripe/secret_key
DATABASE_URL=op://YourVault/PostgreSQL/connection_string
```

The format is:
```
op://vault-name/item-name/field-name
```

This file is safe to keep on disk -- it contains pointers, not secrets.

## Step 6: Configure MCP Servers (if applicable)

Wrap MCP server commands with `op run`:

```json
{
  "mcpServers": {
    "my-server": {
      "type": "stdio",
      "command": "op",
      "args": [
        "run",
        "--env-file",
        "/path/to/your/.env",
        "--",
        "npx",
        "my-mcp-server"
      ],
      "env": {}
    }
  }
}
```

`op run` resolves the `op://` references and injects real values as environment variables into the subprocess. The `--` separates `op run` arguments from the actual command.

## Step 7: Verify Everything Works

```bash
# Should resolve silently (no biometric prompt)
op run --env-file ~/.env -- printenv OPENAI_API_KEY
```

Expected output: `<concealed by 1Password>`

If you see the actual value, something is wrong. If you get an auth error, check that `OP_SERVICE_ACCOUNT_TOKEN` is set in your environment (`echo $OP_SERVICE_ACCOUNT_TOKEN`).

## Gotchas

- **Never use `op read`** -- it prints raw secrets to your terminal. Always use `op run` which conceals output.
- **Service account permissions are locked at creation.** If you need to add a new vault later, create a new service account.
- **Some MCP servers need CLI flags, not env vars.** If the server doesn't read your env var, use a `sh -c` wrapper to pass it as a flag: `sh -c 'command --token $ENV_VAR'`
- **Field names are exact matches.** If your 1Password field is called `secret_key` and your reference says `secret-key`, it won't resolve. Verify field names with: `op item get "Item" --vault "Vault" --format json | jq '.fields[] | {label, id}'`
- **The token must be in the environment.** If you open a terminal that didn't source your shell profile, `op run` will fail.

## References

- [1Password CLI: Getting Started](https://developer.1password.com/docs/cli/get-started/)
- [1Password Service Accounts](https://developer.1password.com/docs/service-accounts/)
- [1Password CLI: Secret References](https://developer.1password.com/docs/cli/secret-references/)
- [1Password Blog: Securing MCP Servers](https://1password.com/blog/securing-mcp-servers-with-1password-stop-credential-exposure-in-your-agent)
