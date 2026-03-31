# MCP — MongoDB

> **What does MongoDB MCP give Claude?**
> Once connected, Claude can talk directly to your running MongoDB database — query collections, run aggregations, inspect schemas, check indexes, and manage your Atlas cluster — all using plain English. No copy-pasting documents, no Compass, no Mongo shell.

**Official repo:** https://github.com/mongodb-js/mongodb-mcp-server

---

## What Claude Can Do Once Connected

| Capability | Example |
|------------|---------|
| Query collections | "Find all users who signed up in the last 7 days" |
| Run aggregations | "Group orders by userId and sum totalAmount" |
| Inspect schemas | "Show me the shape of 5 sample documents in bookings" |
| Check indexes | "Are there indexes on the email and status fields?" |
| Detect data issues | "Find all bookings where userId is missing or null" |
| Manage collections | "List all collections and their document counts" |
| Atlas management | "Show me cluster performance stats" |
| Migration support | "Verify all users now have the new address array field" |

---

## Prerequisites

Before setup, make sure you have:

- **Node.js v20.19.0 or higher** installed
  ```bash
  node --version   # should show v20.19+
  ```
- A **MongoDB connection string** — either local or Atlas

---

## Step-by-Step Setup (Novice Friendly)

### Step 1 — Get your MongoDB connection string

**Local MongoDB:**
```
mongodb://localhost:27017/yourdbname
```

**MongoDB Atlas:**
1. Go to [cloud.mongodb.com](https://cloud.mongodb.com)
2. Click your cluster → **Connect**
3. Choose **Connect your application**
4. Copy the connection string
5. Replace `<password>` with your actual password

```
mongodb+srv://youruser:yourpassword@cluster0.abc123.mongodb.net/yourdbname
```

---

### Step 2 — Set your connection string as an environment variable

This keeps your credentials out of commands and logs.

```bash
# Mac/Linux — add this to your ~/.zshrc or ~/.bashrc:
export MDB_MCP_CONNECTION_STRING="mongodb://localhost:27017/yourdbname"

# Then reload:
source ~/.zshrc
```

Or if you prefer to set it temporarily for the session:
```bash
export MDB_MCP_CONNECTION_STRING="your-connection-string"
```

---

### Step 3 — Open your project in VS Code

```bash
cd your-mern-project
code .
```

---

### Step 4 — Open Claude terminal

Open the Claude sidebar in VS Code or run in terminal:

```bash
claude
```

---

### Step 5 — Add the MongoDB MCP server

```bash
claude mcp add --transport stdio mongodb-server -- npx -y mongodb-mcp-server@latest --readOnly
```

> `--readOnly` is recommended — it means Claude can only read your database, not delete or modify anything accidentally.
> Remove `--readOnly` only when you specifically need Claude to write to the database.

If you haven't set the environment variable in Step 2, you can pass it inline:

```bash
claude mcp add --transport stdio mongodb-server \
  --env MDB_MCP_CONNECTION_STRING="your-connection-string" \
  -- npx -y mongodb-mcp-server@latest --readOnly
```

> You only need to run this once per machine.

---

### Step 6 — Restart Claude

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

Find **mongodb-server** in the list. It should show **connected**.

If it shows disconnected, check:
- Is MongoDB running? (`mongosh` to test locally)
- Is the connection string correct?
- Did you set the environment variable?

---

### Step 8 — Start using it

You're ready. Use prompts like the ones below.

---

## Use Cases with Copy-Paste Prompts

### Inspect your database structure

```
Use the MongoDB MCP to list all collections in the database.
For each collection, show me a sample document
and tell me how many total documents it has.
```

---

### Schema review before building a feature

```
Use the MongoDB MCP to read 10 documents from the users collection.
Tell me:
1. What fields currently exist
2. Which fields have inconsistent types across documents
3. What indexes exist
4. What you would recommend changing for a production MERN app
```

---

### Find data problems

```
# Missing fields:
Use the MongoDB MCP to find all documents in the bookings collection
where userId is missing, null, or not an ObjectId.

# Duplicates:
Use the MongoDB MCP to find duplicate emails in the users collection.
Group them and list each email with how many times it appears.

# Broken references:
Use the MongoDB MCP to check every booking document
and verify the userId exists in the users collection.
List any orphaned bookings.
```

---

### Write and test aggregation pipelines

```
Use the MongoDB MCP to run an aggregation on the orders collection:
- Group by userId
- Sum the totalAmount per user
- Sort by total descending
- Return the top 10 users
Show me the result.
```

```
Use the MongoDB MCP to run this aggregation on the products collection
and tell me if it's efficient or if I need better indexes:
[paste your aggregation pipeline]
```

---

### Index audit

```
Use the MongoDB MCP to check all indexes on the bookings collection.
Then tell me — if I run a query filtering by userId and status together,
will it use an index or do a full collection scan?
Suggest what compound index I should add.
```

---

### Support schema migration

```
I'm adding a new "preferences" field to all user documents.
Use the MongoDB MCP to:
1. Check how many users don't have this field yet
2. Show me a sample of those documents
Then write a migration script using bulkWrite to add the default value.
```

After running the migration script:

```
Use the MongoDB MCP to verify the migration worked.
Fetch 5 user documents and confirm the preferences field now exists on all of them.
```

---

### React Native app — offline sync debugging

```
Use the MongoDB MCP to check the sync_log collection.
Find all documents where status is "failed" in the last 24 hours.
Group them by deviceId and tell me which devices are having the most sync failures.
```

---

## Read-Only vs Full Access

| Mode | Command flag | Use when |
|------|-------------|----------|
| Read-only (safe) | `--readOnly` | Querying, inspecting, debugging — 90% of the time |
| Full access | Remove `--readOnly` | Running migrations, writing data, creating indexes |

> Always start with `--readOnly`. Only remove it when you have a specific write task.

---

## Quick Reference

| Step | Action | When |
|------|--------|------|
| Set connection string | `export MDB_MCP_CONNECTION_STRING="..."` | Once (add to ~/.zshrc) |
| Add server | `claude mcp add --transport stdio mongodb-server -- npx -y mongodb-mcp-server@latest --readOnly` | Once per machine |
| Restart Claude | `exit` then `claude` | After adding server |
| Verify | `/mcp` inside Claude | When unsure if connected |
| Use it | Natural language prompt mentioning "MongoDB MCP" | Every time |
