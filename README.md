# UseMyContext.ai

The AI Context Manager you own. Keep who you are, what you are working on, your files and your calendar in
one place at [usemycontext.ai](https://usemycontext.ai), and take it into Claude, ChatGPT, Cursor,
Gemini CLI and more. Every AI reads it read-only, and with one click you revoke any app you connected
by signing in. **You stay in control:** your setup answers save to your context; anything else an AI
suggests waits until you say yes.

## One-click install

- **ChatGPT:** [Install in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6a62cbc0ff488191890ba6370456e73e), then sign in with your email and the code we send. Then start a message with `@UseMyContext`.
- **Claude:** [Open in the Claude Directory](https://claude.ai/directory/connectors/usemycontext) and click Connect.

## Coding tools

- **[Claude Code](https://github.com/anthropics/claude-code):** `/plugin marketplace add usemycontext/claude-code-plugin`, then `/plugin install usemycontext@usemycontext` ([plugin](https://github.com/usemycontext/claude-code-plugin))
- **[Cursor](https://cursor.com):** the Add to Cursor button on the Connect page at [usemycontext.ai](https://usemycontext.ai), or add the server below to `~/.cursor/mcp.json` (our plugin is coming)
- **[OpenCode](https://github.com/anomalyco/opencode):** a `remote` server in `opencode.json` ([plugin](https://github.com/usemycontext/opencode-plugin))
- **[Gemini CLI](https://github.com/google-gemini/gemini-cli):** `gemini extensions install https://github.com/usemycontext/gemini-cli-extension`

For tools that read a file at startup instead of speaking MCP, `npx usemycontext pull` writes your
curated context to a local `UMC-CONTEXT.md` ([how it works](https://usemycontext.ai/docs/cli-pull)).
It uses a long-lived token from the Connect page: treat it like a password, and "Disconnect
everything" on that page revokes it on the server.

Any other MCP client: add `https://mcp.usemycontext.ai/mcp` (Streamable HTTP). Sign-in is OAuth in
the browser, no API key to copy. Every client step is in the [docs](https://usemycontext.ai/docs/connect).

## What you get

- **Projects with their own @handle.** Each project has its own context, facts and files, and a
  permanent @handle any AI can use to address it, private or public.
- **Calendar.** Upload an .ics file or paste a private calendar link that refreshes daily: Apple,
  Google, Microsoft Outlook, Proton, Zoho and others (Google Calendar sign-in coming).
- **Your clouds, read where they are.** Connect Dropbox, Google Drive, kDrive or Notion and your AI
  reads the folders, files and pages you choose, on every plan, Free included. Nothing is moved, and
  we never change anything in your cloud ([what each cloud covers](https://usemycontext.ai/docs/clouds)).
- **Your files.** Upload a file, or copy one in: from Dropbox on every plan; from Google Drive, kDrive
  and Notion on Personal and Business. Screenshots are read as text.
- **Share My Context.** Share one project's curated context with someone else, and revoke it any time.
- **You stay in control.** AI access leaves a record in your activity feed, and you can revoke any AI
  from one page; revoking is enforced on the server.

## Plans

| Plan | Projects | Storage |
|---|---|---|
| Free | unlimited | 100 MB |
| Personal, $25/month or $20/month billed yearly (first month free, no card) | unlimited | 1 GB |
| Business, $100/month for each person | unlimited | 1 GB, plus intelligence tools set up for your work |
| Enterprise, custom pricing | unlimited | custom apps and integrations, team rollout, priority support |

Optional credit packs, on any plan, from $10; they last 6 months. Details on the [pricing page](https://usemycontext.ai/pricing).

**Try it first, no signup:** sign in at [usemycontext.ai](https://usemycontext.ai) as
`demo@usemycontext.ai` with code `424242`, a shared, read-only demo account.

[Docs](https://usemycontext.ai/docs) | [SDK on npm](https://www.npmjs.com/package/usemycontext) | [What is a context layer?](https://usemycontext.ai/blog/what-is-a-context-layer)
