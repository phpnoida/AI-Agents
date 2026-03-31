# Claude Code Skills — What They Are and How to Write Them

> **What is a Skill?**
> A skill is an instruction file you write once that teaches Claude *how to think and behave* for a specific task — every single time it runs, forever. It's not a prompt you type each session. It's a permanent rule Claude follows automatically.

Think of it like hiring a developer and writing their onboarding guide. You write it once. Every time they do that task, they follow your guide — your way, not their default way.

---

## Why Skills Matter (The Real Reason)

By default Claude will:
- Build a REST API however it thinks is fine
- Add indexes wherever it feels like
- Skip Redis edge cases it doesn't know about
- Apply a generic pattern from the internet

With a skill written by an experienced developer, Claude will:
- Follow your exact architecture decisions
- Handle edge cases you've already thought through (CAP theorem, cache invalidation, race conditions)
- Build consistently — whether it's your first route or your fiftieth
- Apply your team's standards, not Stack Overflow's average answer

> Your insight is exactly right: **skills are worth writing only when the person writing them actually understands the system deeply.** A skill written by a senior who has been burned by Redis cache stampedes is worth 100x more than one copied from a blog post.

---

## Skills vs CLAUDE.md — What Goes Where

| | Skills | CLAUDE.md |
|--|--------|-----------|
| What it is | Reusable technique or pattern | Project-specific rules |
| Scope | Works across all projects | One project only |
| When to use | "Always build auth this way" | "In this project, use port 5001" |
| Example | How to design a REST API | This project uses MongoDB Atlas |

---

## Where Skills Live

**Personal skills (your machine, all projects):**
```
~/.claude/skills/
```

**Project skills (only for one project, shared with team via git):**
```
your-project/.claude/skills/
```

Most of the time you want personal skills — they follow you everywhere.

---

## File Structure

Every skill is a folder with one required file:

```
~/.claude/skills/
  skill-name/
    SKILL.md          ← required, this is the skill
    extra-file.md     ← optional, only if needed
```

The folder name becomes the skill name. Keep it lowercase with hyphens.

---

## Naming Convention

| Type | Format | Example |
|------|--------|---------|
| REST API patterns | `rest-api-[topic]` | `rest-api-design` |
| Database patterns | `mongodb-[topic]` | `mongodb-schema-design` |
| Caching patterns | `redis-[topic]` | `redis-caching-strategy` |
| Auth patterns | `auth-[topic]` | `auth-jwt-design` |
| React Native | `rn-[topic]` | `rn-offline-sync` |

Rule: name it what you'd search for when you need it.

---

## Skill File Format

Every `SKILL.md` starts with a frontmatter block, then the content:

```markdown
---
name: skill-name
description: One line — when should Claude use this skill? Be specific.
---

# Skill Title

## Overview
One paragraph. What problem does this solve? Why does it exist?

## When to Use
- Situation 1
- Situation 2

## Rules / Steps
The actual instructions Claude must follow.

## Examples
Real code examples.

## What NOT to Do
Common mistakes to avoid.
```

The `description` field is the most important line. Claude reads it to decide whether to use this skill. **Be specific.** Bad: "for APIs". Good: "Use when designing a new REST API endpoint — covers naming, status codes, error format, and pagination."

---

## Real Examples for REST API Development

Below are three complete skills you can create right now and use on your MERN projects.

---

### Skill 1: REST API Design Standards

**Create the file:**
```bash
mkdir -p ~/.claude/skills/rest-api-design
```

**File:** `~/.claude/skills/rest-api-design/SKILL.md`

```markdown
---
name: rest-api-design
description: Use when creating any new REST API endpoint in Express — covers URL naming, HTTP methods, status codes, response format, and error handling
---

# REST API Design Standards

## Overview
Consistent API design reduces bugs, makes frontend integration predictable,
and prevents the classic problem of every developer writing responses differently.
This skill ensures every Express endpoint follows the same contract.

## URL Naming Rules

- Use plural nouns, never verbs
- Lowercase with hyphens, never camelCase
- Nested routes show relationships

Good:
  GET    /api/users
  GET    /api/users/:id
  POST   /api/users
  PUT    /api/users/:id
  DELETE /api/users/:id
  GET    /api/users/:id/bookings

Bad:
  GET /api/getUser
  GET /api/UserList
  POST /api/createBooking

## HTTP Status Codes — Use These Exactly

  200 → Success (GET, PUT)
  201 → Created (POST)
  204 → Deleted, no body (DELETE)
  400 → Bad request, validation failed
  401 → Not authenticated (no token)
  403 → Authenticated but not allowed (wrong role)
  404 → Resource not found
  409 → Conflict (duplicate email, already booked)
  422 → Unprocessable — data format wrong
  500 → Server error (never expose stack trace)

## Standard Response Format

Every response must follow this exact shape:

Success:
{
  "success": true,
  "data": { ... },
  "message": "optional human readable message"
}

Error:
{
  "success": false,
  "error": {
    "code": "USER_NOT_FOUND",
    "message": "No user found with this ID"
  }
}

List with pagination:
{
  "success": true,
  "data": [...],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 143,
    "totalPages": 8
  }
}

## Error Codes

Use uppercase snake_case string codes, not just HTTP numbers.
Frontend can switch on these. Examples:
  USER_NOT_FOUND
  EMAIL_ALREADY_EXISTS
  INVALID_TOKEN
  SLOT_ALREADY_BOOKED
  INSUFFICIENT_PERMISSIONS

## What NOT to Do

- Never return raw Mongoose errors to the client
- Never use 200 for errors ("success: false with 200" is wrong)
- Never put verbs in URLs (/getUser, /deleteBooking)
- Never return different shapes from different endpoints
```

---

### Skill 2: MongoDB Schema Design (with real edge cases)

**Create the file:**
```bash
mkdir -p ~/.claude/skills/mongodb-schema-design
```

**File:** `~/.claude/skills/mongodb-schema-design/SKILL.md`

```markdown
---
name: mongodb-schema-design
description: Use when creating or modifying a Mongoose schema — covers data types, indexes, relationships, and production pitfalls to avoid
---

# MongoDB Schema Design

## Overview
MongoDB is schema-flexible but that flexibility is a trap if you don't
design intentionally. Inconsistent schemas cause bugs that only appear
in production with real data. This skill enforces consistent, safe schema design.

## Core Rules

1. Always use { timestamps: true } — you will always need createdAt and updatedAt
2. Always trim strings that come from user input
3. Always lowercase emails before storing
4. Never store passwords in plain text — always bcrypt
5. Use enums for fields with fixed options — prevents garbage data

## Index Rules (Read This Carefully)

Add indexes on fields you filter or sort by in queries.
Missing indexes = full collection scans = slow app at scale.

Always index:
  - Fields used in .find({ field: value })
  - Fields used in .sort()
  - Fields used in populate() / foreign keys

Compound index when you always filter by two fields together:
  bookingSchema.index({ userId: 1, status: 1 })

Unique index for fields that must be unique:
  { email: 1 }, { unique: true }

## Embedding vs Referencing

Embed when:
  - Data is always read together (user + their profile)
  - Sub-document has no meaning on its own
  - Array stays small (< 50 items)

Reference when:
  - Data is read independently
  - Multiple documents point to the same thing
  - Array could grow large (comments, orders, messages)

## CAP Theorem Reality for MERN Apps

MongoDB is CP — it prioritizes consistency and partition tolerance.
In practice for your MERN app this means:
  - Write acknowledged by primary before success response
  - Reads from secondary replicas may be slightly behind (eventual consistency)
  - Never use secondary reads for data the user just wrote

Practical rule: after a user creates or updates something,
read from primary, not secondary, to avoid showing stale data.

## What NOT to Do

- Don't store arrays that grow unbounded (e.g. all messages inside a user doc)
- Don't use _id as a string — keep it as ObjectId for performance
- Don't skip indexes and plan to add them later — do it at schema creation
- Don't store sensitive data (tokens, secrets) without encryption
```

---

### Skill 3: Redis Caching Strategy (senior-level edge cases)

**Create the file:**
```bash
mkdir -p ~/.claude/skills/redis-caching-strategy
```

**File:** `~/.claude/skills/redis-caching-strategy/SKILL.md`

```markdown
---
name: redis-caching-strategy
description: Use when adding Redis caching to any Express route — covers what to cache, TTL decisions, invalidation, and production edge cases like stampedes and poisoned cache
---

# Redis Caching Strategy

## Overview
Redis is fast but caching done wrong causes bugs that are worse than no cache.
This skill covers the patterns and edge cases that only show up at scale —
not the basic get/set tutorial, but the decisions a senior developer makes.

## What to Cache vs What Not to Cache

Cache:
  - Data that is read far more than it is written (product catalog, config)
  - Expensive database aggregations (analytics, reports)
  - External API responses (weather, exchange rates)
  - Session data

Do NOT cache:
  - Data that must be real-time (bank balance, seat availability)
  - User-specific sensitive data without scoping the key by userId
  - Data with no clear invalidation strategy

## Cache Key Naming Convention

Always use a consistent pattern:
  resource:id:field

Examples:
  user:123:profile
  product:456:details
  booking:search:2024-01-15:mumbai

Never use random or unstructured keys — you cannot invalidate by pattern
if the keys are inconsistent.

## TTL (Time To Live) Decisions

  Session tokens:      match your JWT expiry
  User profile:        15 minutes (changes rarely)
  Product catalog:     1 hour
  Search results:      5 minutes
  OTP codes:           2 minutes max (security)
  Reports/analytics:   1 hour to 24 hours

When unsure: shorter TTL is safer than stale data.

## Cache Stampede — The Edge Case Most Devs Miss

Problem: 10,000 users hit your API at the same moment.
Cache expires. All 10,000 requests hit MongoDB at the same time.
MongoDB falls over. This is called a cache stampede.

Solution — use a lock:
1. Check cache → miss
2. Try to acquire a Redis lock (SET key NX EX 5)
3. If lock acquired: fetch from DB, write to cache, release lock
4. If lock NOT acquired: wait 100ms and retry from cache

Never let all requests fall through to DB on a cache miss simultaneously.

## Cache Invalidation Rules

When data changes, invalidate the cache immediately:
  - User updates profile → delete user:userId:profile
  - Product price changes → delete product:productId:details
  - Admin updates config → delete config:*

For writes that affect multiple cache keys:
  - Use Redis SCAN to find and delete related keys
  - Or use cache tags if your setup supports it

## Poisoned Cache — Another Edge Case

If you cache a corrupt or error response, every user gets the error
until TTL expires. Always check before caching:
  - Only cache successful responses (status 200, data not null)
  - Never cache error responses
  - Never cache empty arrays if empty means "query failed"

## What NOT to Do

- Don't cache without a TTL — orphaned keys fill up memory
- Don't store entire Mongoose documents — cache only the fields you need
- Don't ignore cache misses in monitoring — spikes mean your TTLs are wrong
- Don't use the same Redis instance for cache and sessions without key namespacing
```

---

## How to Trigger a Skill

Once the file exists in `~/.claude/skills/`, Claude will automatically read
the description and use the skill when the situation matches.

You can also trigger it manually:

```
Use the rest-api-design skill to create a bookings endpoint.
```

```
Use the redis-caching-strategy skill to add caching to my product search route.
```

```
Use the mongodb-schema-design skill to review my User schema for production readiness.
```

---

## The One Rule for Writing Good Skills

> Write the skill based on what you've been burned by — not what sounds right in theory.

If you've never had a cache stampede take down your server, you won't know to write that rule.
If you have, you'll write it in bold and put it first.

Skills written from real experience protect your future self and your team
from the same mistakes. That's their entire value.

---

## Quick Reference

| Action | Command |
|--------|---------|
| Create personal skill | `mkdir -p ~/.claude/skills/skill-name` then create `SKILL.md` |
| Create project skill | `mkdir -p .claude/skills/skill-name` in project root |
| Trigger manually | `Use the [skill-name] skill to...` |
| Auto-trigger | Claude reads the description and decides automatically |
