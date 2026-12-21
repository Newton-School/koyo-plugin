# Koyo in Codex

Codex installs the Koyo plugin from the koyo-plugin repo, just like Claude Code. You get Koyo's tools and the five Koyo
skills.
- The tools come from Koyo's remote MCP server, `https://ats.heykoyo.com/mcp`. Codex signs in to it as you.
- Small edits run at once; risky changes return a preview to confirm.

**Before you start:** the Koyo Assistant must be turned on for your organisation, otherwise every tool returns
`ERR_TAB_DISABLED`.

## 1. Install the plugin

Clone (or unzip) koyo-plugin somewhere it can stay (not Downloads), then run:

```
codex plugin marketplace add /path/to/koyo-plugin
codex plugin add koyo@heykoyo
```

- **Only have the Codex app?** Its command-line tool is `/Applications/ChatGPT.app/Contents/Resources/codex-cli/bin/codex`.
- **Check it worked:** `codex mcp list` shows `koyo` with the Koyo URL.

## 2. Sign in

```
codex mcp login koyo
```

Your browser opens Koyo: sign in if you aren't already, tick **Make changes** if you want Codex to change things too,
and click **Allow**. Codex keeps the sign-in. To sign out, run `codex mcp logout koyo`, or disconnect the app in Koyo
under Settings → Connected AI apps. Then **start a new Codex chat**.

## 3. Use it

- **Things to try:** *"What's on my plate in Koyo?"*, *"Create a Legal Consultant opening"*, *"Brief me on <candidate>"*.
- **Skills:** `koyo:create-opening`, `koyo:opening-review`, `koyo:candidate-brief`, `koyo:my-day` and
  `koyo:koyo-hiring`. Codex picks one from the request, or type `$` to choose.
- **Changes people will see** (moving candidates, emails, interviews, publishing): Codex shows the preview and asks
  you in chat before it confirms.
  - **Koyo's own confirmation form** needs MCP 2026-07-28, which Codex has as a feature under development. Turn it on
    in `~/.codex/config.toml` and Codex shows the form instead, running the change only if you pick "Yes, go ahead":

    ```toml
    [features]
    mcp_2026_07_28 = true
    ```
- **Creating an opening:** it asks its questions in Codex's question picker, a few at a time, and waits while the
  card is open. Answer each card while Codex is still working. If nobody answers for a few minutes, Codex writes
  the questions out instead, so you can reply by typing.

## Updating

Codex keeps its own copy of the plugin. After pulling (or unzipping) a new version of koyo-plugin:
1. Run `codex plugin add koyo@heykoyo` again.
2. Start a new chat.

## Which Koyo

The plugin connects to `https://ats.heykoyo.com/mcp`. To point Codex elsewhere, e.g. at a Koyo MCP server running locally, add
this to `~/.codex/config.toml` (it takes precedence over the plugin's address), then run `codex mcp login koyo`:

```toml
[mcp_servers.koyo]
url = "http://localhost:8080/mcp"
```
