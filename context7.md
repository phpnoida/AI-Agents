# Context7 — Live Documentation for Claude

> **What is Context7?**
> Context7 is an MCP server that pulls the latest official documentation directly into Claude's context. Instead of Claude guessing from its training data (which may be outdated), it fetches real, version-specific docs from the source — so the code it writes actually matches the current API.

**Official site:** https://context7.com
**GitHub:** https://github.com/upstash/context7

---

## The Problem It Solves

Claude's training data has a cutoff date. When you ask it to write code using a library, it might use:
- An API that no longer exists
- A method that was renamed in a newer version
- A deprecated pattern that the docs now warn against
- Wrong import paths after a package restructure

Context7 fixes this by reading the actual current docs before answering.

---

## Token Warning — Read This First

> **This is the most important thing to understand about Context7.**

Adding `use context7` to your prompt tells Claude to fetch the entire documentation for that library. For large libraries (React Native, Node.js, Express), that can eat thousands of tokens in a single prompt.

**Bad (pulls entire docs, wastes tokens):**
```
use context7 to refer to the React Native docs
```

**Good (pulls only the specific section you need):**
```
use context7 to check how the Camera API works in React Native 0.73
```

**Rule: Always tell Context7 *exactly* what topic and version you need.**

---

## Step-by-Step Setup

### Step 1 — Get a free Context7 API key

1. Go to [context7.com/dashboard](https://context7.com/dashboard)
2. Sign in with GitHub or Google
3. Click **Create API Key**
4. Copy the key — save it somewhere safe

> A free API key gives you higher rate limits than using it without one.

---

### Step 2 — Open your project in VS Code

```bash
cd your-mern-project
code .
```

---

### Step 3 — Open Claude terminal

```bash
claude
```

---

### Step 4 — Install and set up Context7 (one command)

```bash
npx ctx7 setup
```

This will:
- Authenticate via OAuth
- Generate your API key automatically
- Configure Context7 for Claude Code

**Or manually add the MCP server:**

```bash
claude mcp add --transport http context7 https://mcp.context7.com/mcp \
  --header "Authorization: Bearer YOUR_CONTEXT7_API_KEY"
```

Replace `YOUR_CONTEXT7_API_KEY` with the key from Step 1.

> Only needs to be done once per machine.

---

### Step 5 — Restart Claude

```bash
exit
claude
```

---

### Step 6 — Verify the connection

```
/mcp
```

Find **context7** in the list. It should show **connected**.

---

### Step 7 — Use it in your prompts

Add `use context7` to any prompt and be specific about what you need.

---

## How to Write Good Context7 Prompts

### The Formula

```
[Your task] — use context7 to check [specific topic] in [library] [version]
```

### Good vs Bad Examples

| Bad (too broad, wastes tokens) | Good (targeted, saves tokens) |
|-------------------------------|-------------------------------|
| `use context7 for React Native docs` | `use context7 to check how FlatList virtualization works in React Native 0.73` |
| `use context7 for Node.js` | `use context7 to check how streams work in Node.js 20` |
| `use context7 for MongoDB docs` | `use context7 to check aggregation pipeline syntax in MongoDB 7` |
| `use context7 for Express` | `use context7 to check how error middleware signature changed in Express 5` |

---

## Use Cases with Copy-Paste Prompts

### React Native — Version Migration

```
I am migrating my React Native app from 0.71 to 0.73.
Use context7 to check what breaking changes exist in the navigation API
between these two versions.
List only what would affect my existing React Navigation setup.
```

```
Use context7 to check how the Metro bundler config changed in React Native 0.73.
My current metro.config.js is:
[paste your config]
Tell me what needs to update.
```

---

### React Native — Device Hardware APIs

```
Use context7 to check how the Camera API works in React Native 0.73
using react-native-vision-camera.
I want to capture a photo and upload it to S3.
Write the component with the correct current API.
```

```
Use context7 to check how to access GPS location in React Native
using expo-location version 16.
I need foreground and background location with permission handling.
Write the hook.
```

```
Use context7 to check how push notifications work in React Native
using Expo Notifications SDK 50.
I need to register a device token and handle foreground notifications.
```

---

### Express & Node.js — Backend APIs

```
Use context7 to check how error handling middleware works in Express 5.
My current error handler was written for Express 4.
Show me what changed and update my handler.
```

```
Use context7 to check how to use Node.js streams in Node 20
for processing large file uploads in Express without loading the entire file into memory.
Write the route handler.
```

```
Use context7 to check how cluster mode works in Node.js 20.
I want to run my Express API across all CPU cores.
Write the cluster setup for a production MERN app.
```

---

### MongoDB & Mongoose

```
Use context7 to check how transactions work in Mongoose 8.
I need to create a booking and deduct from inventory in one atomic operation.
Write the service function.
```

```
Use context7 to check what changed in Mongoose 8 aggregation pipeline syntax
compared to Mongoose 6.
I have this existing pipeline:
[paste your pipeline]
Update it for Mongoose 8.
```

---

### React — Frontend

```
Use context7 to check how the useTransition hook works in React 18.
I want to keep the booking form responsive while a slow search runs.
Show me the pattern.
```

```
Use context7 to check how React 18 handles concurrent rendering
and what it means for my existing useEffect calls.
Audit this component and flag anything that might behave differently:
[paste component]
```

---

### Specifying Libraries Exactly (Most Token-Efficient)

If you know the exact library, use the `/organization/library` format.
This skips the matching step and uses fewer tokens:

```
use library /facebook/react-native to check how Animated API works in 0.73
```

```
use library /expressjs/express to check middleware execution order in v5
```

```
use library /mongoosejs/mongoose to check schema validation in v8
```

---

## When to Use Context7 vs Not

| Situation | Use Context7? | Why |
|-----------|--------------|-----|
| Writing code for a library that changes often (RN, Next.js) | Yes | Claude's training data may be stale |
| Migrating between major versions | Yes | Breaking changes need official source |
| Asking about a specific API method you're not sure about | Yes | Confirm it exists in current version |
| General programming logic (loops, functions, patterns) | No | These don't change, no docs needed |
| Writing CSS or basic HTML | No | Wastes tokens on stable content |
| Asking Claude to explain your own code | No | No external docs needed |

---

## Quick Reference

| Step | Action | When |
|------|--------|------|
| Get API key | [context7.com/dashboard](https://context7.com/dashboard) | Once |
| Setup | `npx ctx7 setup` | Once per machine |
| Verify | `/mcp` inside Claude | When unsure if connected |
| Use it | Add `use context7 to check [specific topic] in [library] [version]` | When docs might be outdated |
| Save tokens | Specify exact topic + version, not the whole library | Every time |
