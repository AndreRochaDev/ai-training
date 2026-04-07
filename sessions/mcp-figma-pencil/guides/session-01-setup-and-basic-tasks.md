# Session 1 — Setting Up MCP in VS Code & Basic Tasks with Figma and Pencil

> Your AI agent is only as useful as the context it has. This session gives it eyes on your designs.

**Duration:** ~1 hour
**Objectives covered:**
- Understand how MCP works in VS Code
- Install and configure the Figma MCP server
- Install the Pencil VS Code extension and its MCP
- Perform basic design inspection and code generation tasks with both tools

---

## Opening: The Handoff Problem

Every developer knows the ritual.

Designer finishes a component in Figma. Posts a link in Slack. You open it, inspect it, note the padding (16px), the colour (`#0f766e`), the font weight (600). You open your editor, write the component, go back to Figma to check the border-radius, come back, make the adjustment. Export the icon. Import it. Realise the spacing is slightly off. Go back.

This is not a workflow. It is an interruption loop.

MCP breaks the loop. Instead of going back and forth between tools, your AI agent reads the design directly — and you stay in your editor.

---

## Part 1 — How MCP Works in VS Code (10 min)

### The Mental Model

MCP (Model Context Protocol) is a standard that lets AI agents connect to external tools via structured servers. In VS Code, this works as follows:

```
VS Code (with AI agent)
        ↓
  MCP Configuration (.vscode/mcp.json or settings.json)
        ↓
  MCP Server (runs locally or remotely)
        ↓
  External Tool (Figma API / Pencil.dev)
```

The AI agent uses the MCP server as a bridge. When you ask it to "read the selected Figma component," it calls the MCP server, which calls the Figma API, and returns structured data the agent can reason over.

### What MCP Is Not

- It is **not** a browser extension or screenshot tool
- It is **not** a one-time import — it maintains a live connection
- It is **not** limited to reading — some MCP servers can perform write operations (creating frames, updating variables)

### MCP in VS Code: Configuration Location

VS Code looks for MCP server configurations in two places:

1. **Workspace-level:** `.vscode/mcp.json` — shared with the team via the repo
2. **User-level:** VS Code settings (`settings.json`) under `"mcp.servers"` — personal, not committed

For team setups, prefer `.vscode/mcp.json` so everyone gets the same servers automatically.

---

## Part 2 — Setting Up the Figma MCP (20 min)

### Prerequisites

- A Figma account (free tier works)
- A Figma Personal Access Token
- Node.js installed (`node --version` to verify)

### Step 1: Get a Figma Personal Access Token

1. Open Figma → click your avatar (top left) → **Settings**
2. Scroll to **Security** → **Personal access tokens**
3. Click **Generate new token**
4. Name it `MCP` (or similar), set expiry as appropriate
5. Copy the token — you won't see it again

### Step 2: Configure the Figma MCP Server in VS Code

Create or open `.vscode/mcp.json` in your project root:

```json
{
  "servers": {
    "figma": {
      "command": "npx",
      "args": [
        "-y",
        "@figma/mcp-server-figma",
        "--figma-api-key",
        "${env:FIGMA_API_KEY}"
      ]
    }
  }
}
```

Then store your token as an environment variable. In your shell profile (`.zshrc`, `.bashrc`, or `.env.local`):

```bash
export FIGMA_API_KEY=your_token_here
```

> **Take:** Never commit the token directly into `mcp.json`. Always use environment variable references. The `${env:VAR_NAME}` syntax is supported natively in VS Code MCP configs and keeps secrets out of your repository.

### Step 3: Verify the Connection

1. Open VS Code Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`)
2. Type **MCP: List Servers** — you should see `figma` listed as active
3. Open Copilot Chat or Claude and type:
   > *"Using the Figma MCP, tell me who I'm authenticated as."*
   
   A successful response shows your Figma username and account details.

### Basic Figma MCP Tasks

#### Inspect a Component

1. Open any Figma file in your browser
2. Select a component (click it) and copy the URL — it contains the `node-id`
3. In VS Code chat:
   > *"Get the design context for this Figma node: [paste URL]"*

The agent returns the component's layout, spacing, colours, typography, and component hierarchy — structured and precise.

#### Get a Screenshot of a Frame

> *"Take a screenshot of this Figma frame: [paste URL]"*

The agent renders the frame and shows it inline in chat. Useful for quick visual reference without leaving VS Code.

#### Read Design Tokens / Variables

> *"List the colour variables defined in this Figma file: [paste file URL]"*

Returns all design tokens — names, values, and their collections. The agent can then use these when generating code, referencing token names rather than raw hex values.

#### Generate a React Component From a Figma Design

> *"Read this Figma component [URL] and generate a React functional component using Tailwind CSS. Use our design system token names, not raw values."*

This is the core workflow. The agent reads the real design, generates real code.

---

## Part 3 — Installing Pencil and Setting Up Its MCP (15 min)

### What Pencil Adds

Pencil.dev is a VS Code-native design tool. The key difference from Figma: **you design inside the editor, not in a browser tab**. This makes it the tightest possible integration between design and code — both live in VS Code, both accessible to the same AI agent in the same session.

### Step 1: Install the Pencil Extension in VS Code

1. Open VS Code Extensions (`Ctrl+Shift+X`)
2. Search for **Pencil**
3. Install the extension by Pencil.dev
4. Reload VS Code when prompted

After installation, you'll see a Pencil icon in the activity bar (left sidebar).

### Step 2: Open or Create a Pencil File

- To open an existing `.pen` file: click the Pencil icon → open file
- To create a new file: Command Palette → **Pencil: New Design File**

> **Important:** Pencil `.pen` files are encrypted and can only be read via the Pencil MCP tools. Do not attempt to open them with a text editor or use `cat`/`grep` on them — the contents are binary. Always use the Pencil MCP tools (`batch_get`, `get_editor_state`) to inspect their contents.

### Step 3: Configure the Pencil MCP Server

Add the Pencil server to your `.vscode/mcp.json`:

```json
{
  "servers": {
    "figma": {
      "command": "npx",
      "args": ["-y", "@figma/mcp-server-figma", "--figma-api-key", "${env:FIGMA_API_KEY}"]
    },
    "pencil": {
      "command": "npx",
      "args": ["-y", "@pencilapp/mcp-server"]
    }
  }
}
```

The Pencil MCP server reads your active Pencil file from the VS Code editor state — no additional authentication needed.

### Step 4: Verify the Pencil MCP

With a `.pen` file open in Pencil, ask the agent:

> *"Using the Pencil MCP, get the current editor state."*

A successful response shows the active file path, the current canvas, and the selected node (if any).

### Basic Pencil MCP Tasks

#### Inspect the Editor State

> *"What is currently open and selected in Pencil?"*

Returns the file name, active page, and selected node's ID and type. The starting point for any Pencil session.

#### Read a Node's Properties

> *"Get the properties of the currently selected element in Pencil."*

Returns layout, spacing, colour, font, and component type for the selected node.

#### Read Design Variables

> *"List all design variables defined in the current Pencil file."*

Returns your design system tokens as defined in Pencil — names, values, types.

#### Take a Screenshot of the Canvas

> *"Take a screenshot of the current Pencil canvas."*

Renders the current view. Useful for quick visual context during a code generation session.

#### Generate Code From a Selected Pencil Component

1. Select a component in the Pencil canvas
2. In VS Code chat:
   > *"Read the currently selected component in Pencil and generate a React component for it using our Tailwind design system."*

---

## Part 4 — Putting It Together: A Basic Design-to-Code Workflow (15 min)

### The Workflow

```
1. Designer completes a component in Figma or Pencil
2. Developer opens VS Code with MCP active
3. Agent reads the component structure directly via MCP
4. Agent generates the React component with correct tokens and layout
5. Developer reviews, adjusts, commits
```

No screenshots. No copy-paste of hex values. No "what font weight is that?" The agent knows.

### Exercise: Component From Scratch

**In Figma:**
1. Open any Figma design file you have access to
2. Select a button component
3. Ask the agent: *"Read this Figma component and generate a React button component. Use Tailwind classes. Map colour values to our nearest design token names."*
4. Review the output — check spacing, colours, and variant handling

**In Pencil:**
1. Open a `.pen` file (or create a new one with a simple card layout)
2. Select the card component
3. Ask the agent: *"Read the selected Pencil component and generate a React card component. Use functional component syntax, TypeScript props interface, and Tailwind."*

### What to Notice

- The agent uses the actual padding values from the design — not approximations
- Colour values reference token names when the design uses variables
- Component hierarchy in the design maps to JSX structure in the output
- You didn't leave VS Code once

---

## Wrap-Up: Before Session 2

1. Confirm both MCP servers are running (`MCP: List Servers`)
2. Practice reading one Figma component and generating code from it
3. Open a Pencil file and inspect at least one node via the agent
4. Note down: where did the output need adjustment? What context was missing?

Those adjustment points are the exact use cases we cover in Session 2.

---

## Discussion

- What's the most time-consuming part of your current design-to-code handoff?
- What information do you most frequently have to look up in Figma while coding?
