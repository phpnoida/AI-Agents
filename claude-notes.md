# Claude Code — Personal Notes

> My reference guide for working effectively with Claude Code.
> Stack focus: **MERN** (MongoDB, Express, React, Node.js) & **React Native**

---

## Chapter 1: Commands

These are the built-in slash commands available in Claude Code.

| Command | Description |
|---------|-------------|
| `/help` | List available commands and get usage help |
| `/model` | Choose the active model for the current session |
| `/clear` | Clear session context window (start a new session) |
| `/compact` | Summarize and compress current session context history |
| `/config` | Open interactive settings menu |
| `/context` | View statistics about current context window & usage |
| `/usage` | View current usage for your active plan and remaining quota |
| `/init` | Analyze project and create initial `CLAUDE.md` file |
| `/mcp` | View and manage installed MCP servers |
| `/permissions` | View and update/change permissions |
| `/rewind` | Undo to an earlier point in conversation (same as `ESC + ESC`) |
| `/statusline` | Configure the Claude Code status line |

---

### Practical Examples (MERN & React Native)

---

**`/help` — When you forget a command**

Run `/help` any time you can't remember a command or want to see what's available. No need to Google it.

```
# Example:
You're mid-session building a React Native screen and forget how to undo.
Run /help → see /rewind listed → use it immediately
```

---

**`/init` — Start here on every new project**

When you open a MERN or React Native project for the first time, run `/init`.
Claude will scan your codebase and generate a `CLAUDE.md` that tells it:
- Your folder structure (`/client`, `/server`, `/mobile`)
- Which package manager you use (`npm`, `yarn`, `pnpm`)
- Your environment setup (`.env` files, ports, scripts)

This saves you from re-explaining your stack every session.

---

**`/model` — Switch models based on task complexity**

| Task | Recommended Model |
|------|-------------------|
| Scaffold a new React Native screen | Sonnet (fast, cheap) |
| Debug a complex MongoDB aggregation pipeline | Opus (most capable) |
| Write a quick API endpoint in Express | Haiku (fastest) |
| Architect a full feature with multiple services | Opus |

> Switch mid-session without losing context. If you started with Haiku and hit a hard bug, run `/model` and switch to Opus on the spot.

---

**`/clear` — Fresh start, clean slate**

Wipes the entire context. Use this when you are switching to a completely different task and don't want the previous conversation affecting Claude's responses.

```
# Example:
You just finished building the Express auth routes.
Now you want to start a separate React Native task.
Run /clear → Claude forgets the server code entirely
→ no chance of it mixing up the two contexts
```

> Difference from `/compact`: `/clear` forgets everything. `/compact` summarizes and keeps going.

---

**`/compact` — Use this on long feature sessions**

When building a full feature (e.g., a React Native auth flow), your context fills up fast.
Instead of `/clear` (which loses everything), use `/compact` — Claude summarizes what it knows and continues with a fresh window.

```
# Example scenario:
You've been building a JWT auth system in Express for 2 hours.
Context is 80% full → run /compact
Claude retains: routes created, middleware added, what's pending
You continue without re-explaining anything
```

---

**`/config` — Adjust Claude's behaviour for your project**

Opens an interactive settings menu. Useful for things like enabling/disabling auto-approval of file edits, changing default behaviour, or tuning how Claude responds.

```
# Example:
You are tired of Claude asking permission before every file edit
during a big React Native refactor.
Open /config → enable auto-approve for file writes
→ Claude edits files without interrupting your flow
```

---

**`/context` — Know when to compact**

Before starting a big refactor (e.g., migrating your React app from Context API to Zustand), run `/context` first. If you are already at 40%+ usage, run `/compact` before starting — you'll avoid hitting the limit mid-task.

```
# Example:
About to refactor your entire MongoDB schema.
Run /context → see you are at 65% usage
→ run /compact first → then start the refactor safely
```

---

**`/usage` — Track your plan limits**

Shows how much of your monthly Claude usage is consumed and when it resets. Important if you are on a fixed plan and doing heavy work.

```
# Example:
End of the month, you have a deadline to ship a React Native feature.
Run /usage → see you have 20% left
→ switch to /model Haiku for routine tasks
→ save Opus quota for the hard debugging session
```

---

**`/mcp` — Connect external tools to Claude**

MCP (Model Context Protocol) servers extend Claude with real tools — browsers, databases, APIs, file systems, and more. Run `/mcp` to see what is installed and manage connections.

```
# Example MCPs useful for MERN / React Native:

1. Playwright MCP → Claude controls a real browser
   Use case: automated QA on your React admin panel

2. MongoDB MCP → Claude queries your database directly
   Use case: "show me all users who signed up this week"
   → Claude runs the query, returns results, no copy-pasting

3. Filesystem MCP → Claude reads/writes files outside the project
   Use case: pull in a shared config from another repo

4. GitHub MCP → Claude reads issues, PRs, comments
   Use case: "summarize all open bugs in this repo"
```

> Run `/mcp` to verify a server is connected before asking Claude to use it.

---

**`/permissions` — Control what Claude can touch**

Useful in MERN projects to prevent Claude from accidentally editing your `.env` or production config files.

```
# Example: Allow Claude to run npm scripts but not modify .env
Use /permissions to add:
- Allow: npm run dev, npm test
- Deny: write access to .env, .env.production
```

```
# React Native example:
Allow Claude to run: expo start, npx react-native run-android
Deny: modifying app.json (contains your app store keys and bundle ID)
```

---

**`/rewind` — Undo a bad response**

Goes back to an earlier point in the conversation, as if the last message never happened. Same as pressing `ESC + ESC`. Use this when Claude goes in the wrong direction and you want to steer it differently.

```
# Example:
You asked Claude to refactor your Express middleware.
It rewrote the entire file instead of making a small change.
Press ESC + ESC (or run /rewind) → conversation rolls back
→ rephrase your prompt to be more specific
→ "only modify the error handler, don't touch anything else"
```

```
# React Native example:
Claude started converting your class components to hooks
but also started renaming variables in a way you don't like.
/rewind → go back → ask it to only convert the lifecycle methods
```

> Think of it like Ctrl+Z for your conversation, not just for file edits.

---

**`/statusline` — See live session info while you work**

Configures the status line shown at the bottom of your terminal. Displays useful real-time info like current model, context usage, and session state.

```
# Example:
Configure the statusline to show:
- Current model (so you always know if you're on Haiku or Opus)
- Context usage % (so you know when to /compact)
- Current working directory
```

> Especially useful during long React Native or MERN sessions where you forget which model you switched to.

---

### Pro Tip: Playwright MCP for QA

**Install:** [playwright.dev](https://playwright.dev/)

Use the Playwright MCP server to let Claude control a real browser. This is powerful for testing your CMS, admin panel, or any running web app.

**Example prompt:**
```
Use the Playwright MCP to open my CMS running at http://localhost:3000.
Navigate through all the main pages and list every UI issue, broken layout,
missing data, or error you notice. I will fix them after.
```

**What Claude will do:**
- Launch a real browser session
- Click through your app like a QA tester
- Report issues: broken API calls, empty states, layout bugs, console errors

> Great for React admin dashboards built on top of your Express/MongoDB backend.
> Also works for React Native Web previews if you use Expo web.

---

*More chapters coming...*
