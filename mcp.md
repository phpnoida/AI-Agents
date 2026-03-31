# MCP — Model Context Protocol

> **What is MCP?**
> MCP is simply an API that allows AI agents to communicate with the outside world — databases, design tools, browsers, file systems, and any external service.

Without MCP, Claude only knows what you paste into the chat.
With MCP, Claude can *see*, *read*, and *act* on real external systems directly.

---

## MCP Servers Covered

| Tool | What Claude can do |
|------|--------------------|
| [Figma](#figma-mcp) | Read designs, extract colors, typography, spacing, icons |
| More coming... | |

---

## Figma MCP

### What does connecting Figma MCP actually do?

Once connected, Claude can read your Figma file directly — no screenshots, no copy-pasting values. It gives Claude access to:

- **Colors** — exact hex values from your design system → feeds into `global.css`
- **Typography** — font family, size, weight, line height for every text style
- **Spacing & padding** — exact values used in your components
- **SVG icons** — exported directly from Figma, ready to use in React or React Native
- **Component structure** — Claude understands layout, hierarchy, and naming from the design

This means you paste a Figma frame URL and ask Claude to build it — and it builds pixel-accurate because it's reading the actual design, not guessing.

---

### Step-by-Step Setup

#### Step 1 — Open your project in VS Code

```bash
cd your-project
code .
```

---

#### Step 2 — Open the Claude terminal (sidebar)

Open Claude Code in the VS Code sidebar or run in terminal:

```bash
claude
```

---

#### Step 3 — Add the Figma MCP server

Paste this command into the Claude terminal:

```bash
claude mcp add --transport http figma https://mcp.figma.com/mcp
```

> This tells Claude Code to download and register the official Figma MCP server.
> You only need to do this once per machine.

---

#### Step 4 — Restart Claude

Close and reopen Claude Code (or restart the terminal session) so it picks up the new MCP server.

```bash
# Just close and reopen, or:
exit
claude
```

---

#### Step 5 — Verify and authenticate

Inside Claude, run:

```
/mcp
```

You will see a list of all registered MCP servers. Find **figma** in the list.
Click or follow the prompt to **authenticate** — it will open a browser window to log in to your Figma account.

Once done, the status next to figma will show **connected**.

---

#### Step 6 — Get the right Figma URL

> **Important:** Do NOT paste your full Figma project URL. Paste the URL of the specific **frame or section** you want Claude to build.

How to get the right URL:
1. Open Figma
2. Click on the specific frame or component you want
3. Right-click → **Copy link to selection**
4. Paste that link into Claude

```
# Wrong (full project URL):
https://www.figma.com/file/abc123/MyProject

# Correct (specific frame):
https://www.figma.com/file/abc123/MyProject?node-id=12%3A345
```

---

#### Step 7 — Start building

Paste the Figma frame URL into Claude and give your instruction:

```
# Build a screen:
Here is my Figma design: [paste frame URL]
Build this as a React Native screen.
Use the exact colors, font sizes, and spacing from the design.

# Extract design tokens for global.css:
Here is my Figma design system frame: [paste URL]
Extract all colors, font sizes, and spacing values.
Write them as CSS variables in global.css.

# Get SVG icons:
Here is my Figma icon set: [paste URL]
Export all icons as React Native SVG components using react-native-svg.

# Typography setup:
Here is my Figma typography frame: [paste URL]
Create a typography.js file with all text styles
as a StyleSheet for React Native.
```

---

### What Claude Can Read from Figma

| Design Element | What Claude extracts | Where it's useful |
|----------------|---------------------|-------------------|
| Colors | Exact hex/rgba values | `global.css`, theme files, RN StyleSheet |
| Typography | Font, size, weight, line-height | `typography.js`, CSS classes |
| Spacing | Padding, margin, gap values | Component styles, layout |
| Icons | SVG paths and viewBox | React SVG components, RN SVG |
| Component names | Layer names from Figma | Component file naming |
| Layout structure | Flex direction, alignment | React/RN layout props |

---

### Quick Reference

| Step | Action | When |
|------|--------|------|
| Add server | `claude mcp add --transport http figma https://mcp.figma.com/mcp` | Once per machine |
| Restart Claude | Close and reopen | After adding server |
| Verify | `/mcp` inside Claude | When unsure if connected |
| Authenticate | Follow prompt in `/mcp` | First time only |
| Use it | Paste specific frame URL + prompt | Every time you build from design |

---

*More MCP servers coming — MongoDB, Playwright, GitHub, and more...*
