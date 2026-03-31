# Superpowers & GSD — Workflow Guide

> **One-line summary:** Design with Superpowers, Execute with GSD.
> Stack focus: **MERN** (MongoDB, Express, React, Node.js) & **React Native**

---

## The Core Analogy

| Role | Tool | Responsibility |
|------|------|----------------|
| Architect | **Superpowers** | Decides *what* to build and *how* to design it |
| Tech Lead | **GSD** | Executes tasks step-by-step, production-ready |

Think of it this way:
- **Superpowers** handles ambiguity — system design, planning, architecture decisions
- **GSD** handles execution — writes code, commits, verifies, moves phases forward

---

## When to Use What

### Use Superpowers when:
- You don't fully know the solution yet
- Designing a new feature or system from scratch
- Making architecture decisions (e.g. should auth be JWT or sessions?)
- Dealing with complex flows — scaling, concurrency, third-party APIs

### Use GSD when:
- The task is clear and defined
- Working inside an existing codebase
- Bug fixing
- Adding small or medium features
- Safe refactoring

> Rule of thumb: If you're still figuring out *what* to build → Superpowers. If you know *what* to build → GSD.

---

## Part 1: Superpowers (Architect Flow)

### Step 1 — Open your project
Open VS Code and your project folder.

### Step 2 — Start Claude
```bash
claude
```

### Step 3 — Activate Superpowers
```
Use superpowers.

Follow phases: brainstorming → planning → execution → testing → review.
Start with brainstorming only.
Do not jump ahead.
Wait for my approval before moving to the next phase.
```

### Step 4 — State your problem clearly

```
# MERN example:
Build a booking system with timezone-safe handling and concurrency control.
The backend is Express + MongoDB. Frontend is React.

# React Native example:
Design an offline-first sync system for a React Native app.
Data lives in SQLite locally and syncs to MongoDB when online.
```

### Step 5 — Control the phases yourself

| Phase | What happens | Your action |
|-------|-------------|-------------|
| Brainstorming | Claude asks questions | Answer them |
| Planning | Architecture + task breakdown created | Review and approve |
| Execution | Code can be written | Hand off to GSD instead (recommended) |

> **Important:** Don't let Superpowers do heavy coding. Use it for thinking and planning only. Once you have a plan, switch to GSD for implementation.

---

## Part 2: GSD (Tech Lead Flow)

### Step 1 — Install (one-time)
```bash
npx get-shit-done-cc@latest
```

### Step 2 — Open project and start Claude
```bash
cd your-project
claude --dangerously-skip-permissions
```
> `--dangerously-skip-permissions` lets Claude write files and run commands without asking for approval on every step. Use this when you trust the task scope.

---

### Step 3 — Map the codebase (existing projects only)
```
/gsd:map-codebase
```
Run this before anything else on an existing project. Claude will understand:
- Project structure and folder layout
- Architecture patterns already in use
- Existing APIs and data models

```
# MERN example:
Opens your Express + React project
→ Claude maps: /routes, /models, /controllers, /client/src
→ Knows your auth middleware, your Mongoose schemas, your React component structure
→ Won't suggest patterns that conflict with what's already there
```

```
# React Native example:
Opens your RN project
→ Claude maps: navigation structure, Redux/Zustand store, API layer
→ Understands your existing screen flow before touching anything
```

---

### Step 4 — Define the project
```
/gsd:new-project
```
Defines feature requirements, scope (v1, v2), and creates a roadmap broken into phases.

```
# Example input:
"Implement a booking system.
Phase 1: slot creation and availability API.
Phase 2: booking flow with concurrency lock.
Phase 3: cancellation and refund logic."
```

---

### Step 5 — Discuss the phase
```
/gsd:discuss-phase 1
```
Clarifies behavior, edge cases, and your preferences *before* any code is written.

```
# MERN example:
Phase 1 = Auth system
Claude asks:
- JWT or session-based?
- Where to store refresh tokens? (Redis vs DB)
- Should social login (Google) be in scope for v1?
You answer → Claude locks in the approach
```

```
# React Native example:
Phase 1 = Push notifications
Claude asks:
- Expo notifications or Firebase FCM directly?
- Should deep links open specific screens?
- iOS and Android both in scope?
```

---

### Step 6 — Plan the phase
```
/gsd:plan-phase 1
```
Creates small atomic tasks with a clear implementation strategy. You review before anything is built.

```
# Output example for an Express auth phase:
Task 1: Create User model with bcrypt password hashing
Task 2: POST /auth/register route with validation
Task 3: POST /auth/login route returning JWT
Task 4: Auth middleware for protected routes
Task 5: Write integration tests for all routes
```

---

### Step 7 — Execute the phase
```
/gsd:execute-phase 1
```
Claude writes code, runs tasks, and creates a commit per task. You watch it work.

```
# What Claude does:
- Creates files and writes code task by task
- Runs your test suite after each task
- Makes atomic git commits: "feat: add User model with bcrypt hashing"
- Stops and flags issues instead of guessing
```

---

### Step 8 — Verify the work
```
/gsd:verify-work 1
```
Checks real functionality and user-level behavior — not just "did the code run."

```
# Example checks for a booking system:
- Can a user actually book a slot?
- Does double-booking get blocked correctly?
- Does the API return the right error when a slot is taken?
→ If broken: Claude auto-generates a fix plan
```

---

### Step 9 — Move forward
```
/gsd:next
```
Automatically advances to the next logical step or phase. No need to remember what comes next.

---

### Quick Mode (small tasks)
```
/gsd:quick
```
Skips the full discuss → plan → execute cycle. Use for:
- Bug fixes
- Small UI tweaks in React or React Native
- Adding a single API field to an Express route
- Updating a Mongoose schema with a new field

---

## Phase Numbers Explained

Phase numbers come from your roadmap defined in `/gsd:new-project`.

```
# Example roadmap:
Phase 1 → User Auth (register, login, JWT)
Phase 2 → Booking (slots, availability, concurrency)
Phase 3 → Payments (Stripe integration)
Phase 4 → Notifications (push + email)

/gsd:discuss-phase 2  → discusses the Booking phase
/gsd:plan-phase 2     → plans the Booking phase
/gsd:execute-phase 2  → builds the Booking phase
```

---

## Complete Workflow (Best Practice)

```
# Step 1: Design with Superpowers
"Design a real-time chat system for my React Native app.
Backend is Node.js + MongoDB. Use Socket.io."
→ Brainstorm → Plan → Get architecture doc

# Step 2: Execute with GSD
/gsd:new-project        → "Implement real-time chat system"
/gsd:map-codebase       → understand existing code
/gsd:discuss-phase 1    → clarify Phase 1 (Socket server setup)
/gsd:plan-phase 1       → get task breakdown
/gsd:execute-phase 1    → build it
/gsd:verify-work 1      → confirm it works
/gsd:next               → move to Phase 2
```

---

## Common Mistakes

| Mistake | Why it's bad | Fix |
|---------|-------------|-----|
| Using Superpowers for heavy coding | It's designed for thinking, not implementation | Hand off to GSD after planning |
| Using GSD for system design | GSD needs a clear task — it won't handle ambiguity well | Use Superpowers to define the plan first |
| Skipping `/gsd:map-codebase` on existing projects | Claude won't know your patterns and may conflict with existing code | Always run it first on existing projects |
| Skipping `/gsd:discuss-phase` | Edge cases get missed, wrong assumptions get baked in | Always discuss before planning |
| Jumping straight to execute | Unreviewed plan = unpredictable code | Review the plan from `/gsd:plan-phase` first |

---

## Mental Model

```
THINK  →  Superpowers
BUILD  →  GSD
```

That's it.

---

## Backend Deep Dive: MongoDB MCP

This section covers how to connect Claude directly to your MongoDB database using the MCP server, so Claude can query, inspect, and help you design schemas without you copy-pasting anything.

---

### What is MongoDB MCP?

MCP (Model Context Protocol) lets Claude connect to real tools — in this case, your actual running MongoDB database. Once connected, Claude can:

- Run queries on your collections
- Inspect existing documents and indexes
- Suggest schema improvements based on real data
- Validate your Mongoose schemas against what's actually in the DB
- Help you write aggregation pipelines and test them live

---

### Step-by-Step: From VS Code to Claude Querying Your DB

#### Step 1 — Open your project in VS Code

```bash
cd your-mern-project
code .
```

Make sure your project has a `.env` file with your MongoDB connection string:

```
MONGODB_URI=mongodb://localhost:27017/yourdbname
# or Atlas:
MONGODB_URI=mongodb+srv://user:password@cluster.mongodb.net/yourdbname
```

---

#### Step 2 — Install the MongoDB MCP server (one-time)

Open a terminal inside VS Code and run:

```bash
npx -y @anthropic-ai/mcp-server-mongodb
```

Or if you prefer a global install:

```bash
npm install -g @anthropic-ai/mcp-server-mongodb
```

> This installs the MCP server that bridges Claude and your MongoDB instance.

---

#### Step 3 — Register the MCP server with Claude Code (one-time)

Still in the terminal:

```bash
claude mcp add mongodb-server -- npx -y @anthropic-ai/mcp-server-mongodb $MONGODB_URI
```

Replace `$MONGODB_URI` with your actual connection string if it is not in your environment:

```bash
claude mcp add mongodb-server -- npx -y @anthropic-ai/mcp-server-mongodb "mongodb://localhost:27017/yourdbname"
```

> This registers the server so Claude knows it exists. You only do this once per machine.

---

#### Step 4 — Start Claude in your project

```bash
claude --dangerously-skip-permissions
```

---

#### Step 5 — Verify the MCP connection

Inside Claude, run:

```
/mcp
```

You should see `mongodb-server` listed as connected. If it shows as disconnected, check that your MongoDB is running and the URI is correct.

```bash
# Confirm MongoDB is running locally:
mongosh
# or
brew services list | grep mongodb
```

---

#### Step 6 — Tell Claude to use MongoDB MCP

Now you can give Claude natural language instructions and it will query your real database.

**Example prompts:**

```
# Inspect your collections:
Use the MongoDB MCP to list all collections in the database
and show me the structure of a sample document from each one.

# Schema review:
Use the MongoDB MCP to look at the users collection.
Tell me what fields exist, which ones are missing indexes,
and suggest improvements for a production MERN app.

# Find data issues:
Use the MongoDB MCP to find all documents in the bookings collection
where the status field is missing or null.
List their _id values.

# Aggregation help:
Use the MongoDB MCP to run an aggregation on the orders collection.
Group by userId, sum the totalAmount, and return the top 10 users by spend.

# Index check:
Use the MongoDB MCP to check what indexes exist on the products collection.
Tell me if any queries I might run for an e-commerce app would be slow.
```

---

### Schema Design Workflow with Claude + MongoDB MCP

Use this when you are designing or changing a MongoDB schema.

#### Step 1 — Let Claude inspect your current schema

```
Use the MongoDB MCP to read 10 sample documents from the users collection.
Tell me the current shape of the data and flag any inconsistencies.
```

Claude will look at real documents and tell you things like:
- Some documents have `phone`, others don't
- `createdAt` is a string in some docs and a Date in others
- `address` is nested differently across documents

---

#### Step 2 — Ask Claude to propose a clean schema

```
Based on what you found, propose a clean Mongoose schema for the users collection.
This is a MERN app. Users can have multiple addresses.
Include proper types, required fields, indexes, and timestamps.
```

Claude returns a Mongoose schema like:

```js
const userSchema = new mongoose.Schema(
  {
    name: { type: String, required: true, trim: true },
    email: { type: String, required: true, unique: true, lowercase: true },
    phone: { type: String },
    addresses: [
      {
        label: { type: String, enum: ['home', 'work', 'other'] },
        street: String,
        city: String,
        pincode: String,
      },
    ],
    role: { type: String, enum: ['user', 'admin'], default: 'user' },
  },
  { timestamps: true }
);

userSchema.index({ email: 1 });
```

---

#### Step 3 — Ask Claude to write the migration

```
Write a migration script to clean up the existing users collection
to match this new schema. Use MongoDB's bulkWrite for performance.
Handle the case where address is stored as a plain string in old documents.
```

Claude writes a Node.js script that you can run directly:

```bash
node scripts/migrate-users.js
```

---

#### Step 4 — Verify with MCP after migration

```
Use the MongoDB MCP to fetch 5 documents from the users collection
and confirm the migration ran correctly.
Check that timestamps exist and address is now an array.
```

Claude queries the DB and confirms — no manual checking needed.

---

### Other Useful Backend Prompts with MongoDB MCP

```
# Performance audit:
Use the MongoDB MCP to run explain() on this query:
db.orders.find({ userId: ObjectId("..."), status: "pending" })
Tell me if it's using an index or doing a full collection scan.

# Duplicate detection:
Use the MongoDB MCP to find duplicate emails in the users collection.
List them grouped by email address.

# Data volume check:
Use the MongoDB MCP to count documents in each collection
and tell me which ones are growing fastest based on createdAt.

# Relationship check:
Use the MongoDB MCP to verify referential integrity:
check if every booking document has a valid userId
that exists in the users collection.
```

---

### Quick Reference: MongoDB MCP Setup

| Step | Command | When |
|------|---------|------|
| Install MCP server | `npx -y @anthropic-ai/mcp-server-mongodb` | Once per machine |
| Register with Claude | `claude mcp add mongodb-server -- npx ...` | Once per machine |
| Start Claude | `claude --dangerously-skip-permissions` | Every session |
| Verify connection | `/mcp` inside Claude | When unsure |
| Use it | Natural language prompt mentioning "MongoDB MCP" | Any time |

---

*More chapters coming...*
