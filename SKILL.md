---
name: 1password
description: Add a new API key or credential to 1Password and wire it up with op:// references. Use when you have a new token, API key, or secret to store securely.
---

# Secure Your API Keys with 1Password

Stop hardcoding API keys in config files and `.env` files. This skill uses 1Password CLI to inject secrets at runtime so they never exist on disk or appear in your terminal.

Works with Claude Code, Cursor, Windsurf, Antigravity, or any tool that runs shell commands.

---

## Prerequisites

Before using this skill, complete the one-time 1Password CLI setup (install CLI, create a service account if using one, configure your shell). If you installed this skill from a shared folder, the setup guide is included alongside `SKILL.md`. Once setup is done, this skill handles the day-to-day workflow of adding new credentials.

---

## CRITICAL RULES

- **NEVER use `op read`** -- it prints raw secret values to your terminal
- **NEVER paste secrets into the chat or terminal**
- **NEVER read .env files or config files that may contain secrets**
- The user adds the actual secret value directly in 1Password. The AI never touches it.

---

## Step-by-Step Process

### 1. Gather Info

Ask the user:
- What service is this credential for? (e.g., "OpenAI", "Stripe", "n8n")
- What type of credential? (API key, access token, OAuth secret, etc.)
- What env var name should it use? (e.g., `OPENAI_API_KEY`)
- Is this for an MCP server, a script, or both?

### 2. Check if the 1Password Item Exists

Look for the item in the user's vault:

```bash
op item list --vault "<Vault Name>" --format json | python3 -c "import sys,json; [print(i['title']) for i in json.load(sys.stdin)]" | grep -i "<service name>"
```

If it exists, verify the field names (without exposing values):

```bash
op item get "<Item Name>" --vault "<Vault Name>" --format json | jq '.fields[] | {label, id}'
```

If it doesn't exist, tell the user to create it in 1Password:
- Open the appropriate vault
- Create a new item (API Credential template works well)
- Add the secret value in a field (e.g., `credential`, `secret_key`, or whatever matches the service)
- Add any other fields needed (hostname, username, etc.)
- Let you know when it's done, then verify the field names

### 3. Add the op:// Reference to ~/.env

Construct the reference using the format:

```
op://vault-name/item-name/field-name
```

Vault, item, and field names must match exactly what is in 1Password.

Append it to `~/.env`. Do NOT read the existing file -- just append:

```bash
echo 'ENV_VAR_NAME=op://Vault/Item Name/field_name' >> ~/.env
```

### 4. Test the Reference Resolves

```bash
op run --env-file ~/.env -- printenv ENV_VAR_NAME
```

Output should show `<concealed by 1Password>`. If it fails, the field name doesn't match -- go back to step 2 and verify.

### 5. Wire Up MCP Server (if applicable)

If this credential is for an MCP server, update your MCP config using the `op run` wrapper pattern:

```json
"<server-name>": {
  "type": "stdio",
  "command": "op",
  "args": [
    "run",
    "--env-file",
    "<path-to-your-env-file>",
    "--",
    "<original-command>",
    "<original-args>"
  ],
  "env": {}
}
```

If the MCP server requires the credential as a CLI flag instead of an env var, use a shell wrapper:

```json
"args": [
  "run",
  "--env-file",
  "<path-to-your-env-file>",
  "--",
  "sh", "-c",
  "<command> --token $ENV_VAR_NAME"
]
```

### 6. Confirm

Tell the user:
- What was added to `~/.env` (the `op://` reference, not the value)
- What was updated in MCP config (if applicable)
- Remind them to restart their AI tool if MCP config changed

---

## How It Works

1. Your `.env` file contains only `op://` pointers, not real secrets
2. `op run` reads the `.env`, resolves the `op://` references through 1Password
3. Real values are injected as environment variables into the subprocess only
4. Secrets exist only in memory -- never written to disk, never printed
5. 1Password auto-conceals values in terminal output

---

## Quick Reference

| Task | Command |
|------|---------|
| List items in a vault | `op item list --vault "Vault" --format json` |
| Check field names (safe) | `op item get "Item" --vault "Vault" --format json \| jq '.fields[] \| {label, id}'` |
| Test a reference resolves | `op run --env-file ~/.env -- printenv VAR_NAME` |
| Run a script with secrets | `op run --env-file ~/.env -- python3 script.py` |
| NEVER do this | `op read "op://..."` (prints raw secret) |
