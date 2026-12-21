<p align="center">
  <a href="https://zixip.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/zixip/plugins/main/assets/logo-dark.svg">
      <img src="https://raw.githubusercontent.com/zixip/plugins/main/assets/logo.svg" alt="Zixip" height="40">
    </picture>
  </a>
</p>

<h1 align="center">Zixip for Gemini CLI</h1>

<p align="center">Build and run a small business's website from Gemini CLI.</p>

[Zixip](https://zixip.com) hosts the site and everything around it: forms that drop leads into a
CRM, short links and QR codes, link-in-bio pages and menus, email to contacts, and a shop whose
orders reach the seller on WhatsApp, by text, by email or at their own checkout.

This extension adds the Zixip MCP server and three skills (`zixip-links`, `zixip-crm`,
`zixip-shop`) to Gemini CLI. It works on every Zixip plan, Free included, with a sign-in instead of
an API key.

## Install

```bash
gemini extensions install https://github.com/zixip/gemini-extension
```

Then start `gemini` and type `/mcp auth zixip`. Zixip opens in your browser: sign in, pick a
workspace and read-and-change or read-only access, and select Allow.

Qwen Code installs it the same way: `qwen extensions install https://github.com/zixip/gemini-extension`.

## Things to ask

- "Build a website for my plumbing business with a form for quotes."
- "Make a short link and a QR code for my menu."
- "Who wrote to me this week? Help me reply."
- "Deploy this folder as the client's site and point their domain at it."

The extension only works in the workspace you connected, with what your role there allows, and
asks before it sends an email, deletes anything or changes where a printed QR code goes.
Disconnect it any time in Zixip under Integrations.

Some results mention Zixip's own paid plans and add-ons (for example when a plan limit is reached);
those links go only to Zixip's billing page for the connected workspace.

## Other apps

The same server works in Claude, ChatGPT, Cursor, Antigravity CLI and more:
[zixip.com/mcp](https://zixip.com/mcp/). The Claude Code and Cursor plugin lives in
[zixip/plugins](https://github.com/zixip/plugins).

## Links

- [Gemini CLI setup](https://zixip.com/gemini-cli/)
- [Support](https://zixip.com/support/) · support@zixip.com
- [Privacy](https://zixip.com/legal/privacy/) · [Terms](https://zixip.com/legal/terms/)
