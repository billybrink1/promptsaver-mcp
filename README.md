<img src="https://promptsaver.com/logo.png" alt="PromptSaver logo" width="72">

# PromptSaver

Better AI prompts, and your saved prompts, inside VS Code, GitHub Copilot, Claude, ChatGPT, Cursor and other apps that support MCP.

PromptSaver is a hosted MCP server, so there's nothing to install or run. Add the address, sign in with a free PromptSaver account, and ask for it in chat.

- **Address:** `https://promptsaver.com/api/mcp` (streamable HTTP, OAuth sign-in)
- **MCP Registry name:** `com.promptsaver/promptsaver`
- **Setup guide:** https://promptsaver.com/connector

## What it does

| Tool | What it does |
|---|---|
| `optimize_prompt` | **Full** turns a rough request into a complete prompt and lists the details the AI would otherwise guess. If nothing's missing, you get your own prompt back. **Stubby** cuts the filler and shows how many tokens that saves. |
| `list_saved_prompts` | Lists or searches your saved prompts. New accounts see five starter templates. |
| `get_saved_prompt` | Opens a saved prompt and lists the blanks to fill in. |
| `save_prompt` | Saves a prompt to your account. |
| `search_prompt_library` | Finds a ready-made prompt for a task in PromptSaver's free library. |
| `get_library_prompt` | Opens a library prompt. |

## Set it up

**VS Code:** run **MCP: Add Server** from the Command Palette and paste the address, or add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "promptsaver": {
      "type": "http",
      "url": "https://promptsaver.com/api/mcp"
    }
  }
}
```

**Claude:** open Connectors, search the directory for PromptSaver, and choose **Connect**.

**Claude Code:** run this, then `/mcp` to sign in.

```
claude mcp add --transport http promptsaver https://promptsaver.com/api/mcp
```

**Cursor:** add this to your `mcp.json`:

```json
{
  "mcpServers": {
    "promptsaver": { "url": "https://promptsaver.com/api/mcp" }
  }
}
```

**Other apps:** add a remote (HTTP) server with the address above.

The first time, your app opens a PromptSaver page. Sign in and choose **Allow**.

## Try it

- "Improve this prompt with PromptSaver: write a job post for a part-time bookkeeper"
- "Shorten this prompt with PromptSaver" (then paste the prompt)
- "Show my PromptSaver prompts"
- "Save this prompt to PromptSaver"
- "Find a PromptSaver template for a code review"

## Price and limits

Free accounts get 10 optimizations a day and 25 saved prompts. [Pro](https://promptsaver.com/pricing) gets 100 a day and 1,000 saved prompts.

## Privacy and support

The text you send is used to make the result, then discarded, unless you save it. Saved prompts are visible only to your account, and aren't used to train AI models. You can disconnect any app from your [account page](https://promptsaver.com/account). See the [privacy policy](https://promptsaver.com/privacy) and [terms](https://promptsaver.com/terms).

Questions: support@promptsaver.com

This repository describes the hosted server. The server's source code isn't public. PromptSaver™ is a trademark of Elevated Media Group LLC.
