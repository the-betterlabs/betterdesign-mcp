# betterdesign.ai for AI tools

Connects AI tools to betterdesign.ai, a library of app and website screens designed by people.

## Claude Code

Set the plugin up in the terminal, because the Claude desktop app does not ask
for the API key. After that it works in both. Open a terminal, run `claude`, then run:

```
/plugin install design-better --marketplace the-betterlabs/betterdesign-mcp
```

Choose **Install for you**. Claude Code then asks for your API key. Generate
one at betterdesign.ai under Settings → API keys (paid plans). The key is kept
in your system's secure storage.

On older versions of Claude Code, use two steps instead:

```
/plugin marketplace add the-betterlabs/betterdesign-mcp
/plugin install design-better@betterdesign-ai
```

Then start a new session and ask for a screen, or run `/design-better:find iOS onboarding`.

- Searching is free.
- Fetching a screen uses 1 credit and returns its image and its project's
  design.md. Fetching the same screen again in the same billing cycle is free.

To change the key, for example after revoking one, run `/plugin configure design-better@betterdesign-ai` in the terminal, then start a new session.
To get a new version: `/plugin update design-better@betterdesign-ai`.

### Upgrading from betterdesign-ai

The plugin used to be called `betterdesign-ai`. If you installed it under that
name, your API key may not carry over. In Claude Code in the terminal, run these
one at a time, and paste your key when the last one asks:

```
/plugin marketplace update betterdesign-ai
/plugin install design-better@betterdesign-ai
/plugin configure design-better@betterdesign-ai
```

Then start a new session.

See [claude-code/README.md](claude-code/README.md) for what the plugin does and sends.
