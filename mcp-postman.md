# MCP — Postman

> **What does Postman MCP give Claude?**
> Once connected, Claude can read your Postman workspaces, collections, and environments directly. It can run API tests, generate client code, debug failing requests, and build new collections — all without you opening the Postman app.

**Official repo:** https://github.com/postmanlabs/postman-mcp-server

---

## What Claude Can Do Once Connected

| Capability | Example |
|------------|---------|
| Read collections | "List all API endpoints in my Bookings collection" |
| Run API tests | "Run the auth test suite and tell me what failed" |
| Generate client code | "Generate an Axios client from my Users API collection" |
| Build collections | "Create a Postman collection for my new Express routes" |
| Manage environments | "Show me what variables are set in my staging environment" |
| Debug requests | "Find all requests in my collection that return 4xx errors" |
| Automate workflows | "Run all tests in the Orders collection and summarize results" |

---

## Step-by-Step Setup (Novice Friendly)

### Step 1 — Create a Postman account (if you don't have one)

Go to [postman.com](https://postman.com) and sign up for free.

---

### Step 2 — Get your Postman API Key

You need this so Claude can authenticate with your Postman account.

1. Open the Postman app
2. Click the **Settings icon** (top-right corner, looks like a gear ⚙️)
3. Select **Account Settings**
4. A new page opens in your browser — click **API Keys** in the left sidebar
5. Click **Generate API Key**
6. Give it a name like `claude-mcp`
7. Copy the key and save it somewhere safe — **you won't see it again**

```
Your API key will look like this:
PMAK-6507f1c4a1234567890abcdef-xxxxxxxxxxxxxxxxxxxxxxxxxx
```

> **Where to find it:** `postman.postman.co/settings/me/api-keys`

---

### Step 3 — Open your project in VS Code

```bash
cd your-mern-project
code .
```

---

### Step 4 — Open Claude terminal

Open the Claude sidebar in VS Code or open a terminal and run:

```bash
claude
```

---

### Step 5 — Add the Postman MCP server

**Option A — OAuth (Recommended, US accounts):**
No API key needed. Claude handles authentication via browser login.

```bash
claude mcp add --transport http postman https://mcp.postman.com/minimal
```

**Option B — API Key (Required for EU accounts or if OAuth fails):**

```bash
claude mcp add --transport http postman https://mcp.postman.com/minimal \
  --header "Authorization: Bearer YOUR_POSTMAN_API_KEY"
```

Replace `YOUR_POSTMAN_API_KEY` with the key you copied in Step 2.

> You only need to run this once per machine.

---

### Step 6 — Restart Claude

Close and reopen Claude Code so it picks up the new MCP server.

```bash
exit
claude
```

---

### Step 7 — Verify the connection

Inside Claude, run:

```
/mcp
```

You will see a list of all registered MCP servers. Find **postman** in the list.

- If you used **OAuth** → follow the browser prompt to log in to Postman
- If you used **API Key** → it should show as **connected** immediately

Once connected, the status next to postman will show **connected**.

---

### Step 8 — Start using it

You're ready. Paste prompts like the ones below into Claude.

---

## Use Cases with Copy-Paste Prompts

### Testing your Express API

```
Use the Postman MCP to open my "Users API" collection.
Run all the requests and tell me which ones are failing and why.
```

```
Use the Postman MCP to find all requests in the Bookings collection
that don't have test scripts written.
List them so I can add tests.
```

---

### Generate client code from your collection

```
Use the Postman MCP to read my "Orders API" collection.
Generate an Axios client in JavaScript for all the endpoints.
Use async/await and include error handling.
This will be used in a React app.
```

```
Use the Postman MCP to read my "Auth API" collection.
Generate a React Native API service file using fetch.
Include the base URL from the staging environment variables.
```

---

### Build a new collection from your Express routes

```
I have these Express routes in my Node.js app:
POST /api/auth/register
POST /api/auth/login
GET  /api/users/:id
PUT  /api/users/:id
DELETE /api/users/:id

Use the Postman MCP to create a new Postman collection called "User Auth API"
with a request for each route. Add example request bodies and headers.
Save it to my default workspace.
```

---

### Debug failing API tests

```
Use the Postman MCP to run the "Payment Flow" collection
against the staging environment.
Tell me which tests failed, what the actual vs expected response was,
and suggest what might be wrong in my Express route.
```

---

### Inspect and clean up environments

```
Use the Postman MCP to list all environments in my workspace.
Show me what variables are set in each one.
Tell me if any variables exist in staging but are missing from production.
```

---

### Sync your API documentation

```
Use the Postman MCP to read my "Products API" collection.
Generate API documentation in Markdown format
with endpoint descriptions, request/response examples,
and a table of all available routes.
```

---

## Three MCP Modes (Choose Based on Need)

The Postman MCP server has three modes. You can change the URL when adding the server:

| Mode | URL | Best for |
|------|-----|----------|
| Minimal | `https://mcp.postman.com/minimal` | Most tasks — lightweight, fast |
| Code | `https://mcp.postman.com/code` | Generating client code from collections |
| Full | `https://mcp.postman.com/mcp` | Everything — all Postman features exposed |

To switch mode, re-run the `claude mcp add` command with the new URL.

---

## Quick Reference

| Step | Action | When |
|------|--------|------|
| Get API key | Postman → Settings → Account Settings → API Keys | Once |
| Add server (OAuth) | `claude mcp add --transport http postman https://mcp.postman.com/minimal` | Once per machine |
| Add server (API key) | Same command + `--header "Authorization: Bearer KEY"` | Once per machine |
| Restart Claude | `exit` then `claude` | After adding server |
| Verify | `/mcp` inside Claude | When unsure if connected |
| Use it | Natural language prompt mentioning "Postman MCP" | Every time |

---

*Next: MongoDB MCP, AWS MCP*
