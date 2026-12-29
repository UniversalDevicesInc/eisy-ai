# Release Notes

## 2.7.9 - 2026-12-29

### In eisy-ai

- Fix developer mode refusing to save or package a plugin with "appears to contain a configured secret value" when no secret was in it. Any text containing the word "rules" was refused, and the assistant saw that word as `[REDACTED]` in attached files and saved chats.
- A chat saved before this update may still contain `[REDACTED]`. Start a new chat, attach your file again, and check files already generated for `[REDACTED]`.

### From nucore-ai 4.7.5

- Fix updating a plugin, even just its help text, replacing its start-up and polling code with empty stubs. The plugin still showed Connected but stopped updating. Code that an update doesn't change is now kept.
- This does not restore code already lost. Recover it from a backup, git, a packaged archive or the chat history.

## 2.7.8 - 2026-12-25

Picks up nucore-ai 4.7.4.

### In eisy-ai

- When the plugin starts with a profile set to `claude-sonnet-5-5`, it now shows a notice suggesting `claude-sonnet-5-6`, which has the same token cost. Your configuration is not changed.
- The configuration examples in the README, User Guide and Polyglot configuration page now use `claude-sonnet-5-6`.
- Require `nucore-ai>=4.7.4` (was `>=4.7.3`), which brings in the 4.7.4 changes below.

### From nucore-ai 4.7.4 (2026-12-25)

- Developer mode now knows how to give a plugin its own AI tools, for answers the assistant has to ask the plugin for, such as holiday dates or a list of upcoming events. It leaves them off unless the plugin needs them.
- Fix AI tools in a generated plugin never answering. If the request handler was left out, an empty one was written and every call timed out. Developer mode now requires the handler. If you have such a plugin, ask developer mode to add it.

## 2.7.7 - 2026-12-22

Picks up nucore-ai 4.7.3.

### In eisy-ai

- Require `nucore-ai>=4.7.3` (was `>=4.7.2`), which brings in the 4.7.3 change below.

### From nucore-ai 4.7.3 (2026-12-22)

- Fix MCP sign-out not cancelling the sign-in. The MCP client was told it had succeeded, but its refresh token stayed usable for up to 30 days. Signing out before this update did not cancel that token.

## 2.7.6 - 2026-12-22

**Security update. If you have `mcp_server: true`, update now.**

Picks up nucore-ai 4.7.2.

### In eisy-ai

- Fix: MCP sign-in could be bypassed. Anyone who could reach port 8260 could use every MCP tool, including shell commands and device control, without signing in. This affects 2.1.0 through 2.7.5 with `mcp_server: true`. Until you have updated, set `mcp_server` to `false` and restart the plugin.
- The MCP server now checks each sign-in token with eisy-ui on the device itself.
- To look for use you don't recognize, check the plugin log (`logs/eisyai.log`), which records every shell command run through MCP.
- Require `nucore-ai>=4.7.2` (was `>=4.7.1`), which brings in the 4.7.2 change below.

### From nucore-ai 4.7.2 (2026-12-22)

- `verify_bearer_token` now checks a token against the address it is given, never over the internal Unix socket, which does not check credentials.

## 2.7.5 - 2026-12-18

Picks up nucore-ai 4.7.1.

### In eisy-ai

- Require `nucore-ai>=4.7.1` (was `>=4.7.0`), which brings in the 4.7.1 changes below.

### From nucore-ai 4.7.1 (2026-12-18)

- Teach developer mode about a property's optional `hide` field. A nodedef property with `"hide": true` is kept out of the UI but is still stored, usable in program conditions and usable as a command parameter's `init` source; many nodes use it for `ERR`, which drives the error badge. The plugin-authoring prompt did not mention it (only the design docs and the JSON schema did), so the model had to search the web to learn it. It now describes `hide` with its use cases (hidden `init` values, program-only values, a visible Formatted-Date backed by hidden Year/Month/Day) and says never to hide a nodedef's `ST` property. The text sits in the agent-guide block, so generated plugins' `docs/nucore_agent_guide.md` gets it too; the customer-mode prompt is unchanged. Reported by Javier Refuerzo.
- `validate_profile` and `generate_plugin_scaffold` now reject a property whose `hide` is present but not a JSON boolean (for example `"hide": "true"`, copied from the string style of a command's `native`). Nothing checked this before, and the real hub does not treat a string as a boolean. `hide: true` and `hide: false` pass, and nothing else about profile handling changes: `hide` was never stripped or rejected.

## 2.7.4 - 2026-12-17

Picks up nucore-ai 4.7.0.

### In eisy-ai

- Require `nucore-ai>=4.7.0` (was `>=4.6.4`), which brings in the 4.7.0 changes below.

### From nucore-ai 4.7.0 (2026-12-17)

- Stop plugin-authoring updates from wasting a full payload on an evidence refusal after a restart. The evidence ledger that `generate_plugin_scaffold` checks lives per connection and starts empty on every restart, while the saved conversation still shows earlier research, so a model updating an existing plugin skipped the discovery step, wrote the whole scaffold (about 50 KB, several minutes of silent generation), and was refused with "no evidence gathered this session"; it then fetched a page and wrote the whole payload again. A customer's update turn took over 10 minutes this way, and the UI froze and showed "Reset". `generate_plugin_scaffold` now also accepts the sources already recorded in the plugin's own `sources.md`, so updating a plugin this tool generated needs no new lookup; a new plugin, or one whose `sources.md` has no rows, still needs a discovery call first. An update that relies on `sources.md` gets no "Sources consulted" line in its `context.md` entry, since nothing new was consulted.
- Tell the model the ledger state every turn. A new `EVIDENCE THIS CONNECTION` note at the end of the plugin-authoring system prompt says either "none gathered yet" (earlier history does not count; updating a plugin with a populated `sources.md` is exempt) or "N source(s) gathered". Rule 4 of the plugin-authoring prompt now names the `sources.md` exception. The customer tool set is unchanged.
- Not changed, and still open: the "AI busy" animation is sent only at the start and end of a turn, so a turn with several minutes of silent tool-call generation sends the UI nothing in between.

## 2.7.3 - 2026-12-16

Picks up nucore-ai 4.6.3 and 4.6.4.

### In eisy-ai

- Require `nucore-ai>=4.6.4` (was `>=4.6.2`), which brings in the 4.6.3 and 4.6.4 changes below.

### From nucore-ai 4.6.4 (2026-12-16)

- The IDE-agent instruction files added in 4.6.2 (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.github/`, `.cursor/` and `docs/nucore_agent_guide.md`) are no longer packed into the archive that goes to the store. They were being shipped to customers' systems, where nothing reads them. The developer's own files in `docs/` still ship, and a developer-owned `AGENTS.md` no longer ships either.
- **Upgrade note:** rebuild any plugin archive made with nucore-ai 4.6.2 or 4.6.3 before publishing it.

### From nucore-ai 4.6.3 (2026-12-16)

- The generated agent instructions are now strict about the dev environment. Everything an agent is told to run uses the plugin's own `.venv/bin/python3`. If `.venv/` is missing, the agent warns you that the dev environment is missing (`setup_dev_venv` creates it) and stops, rather than creating one or falling back to the system Python. If `unified.plugin_authoring.cli` can't be imported there, the agent installs `nucore-ai` into that `.venv`.
- **Upgrade note:** `regenerate_plugin_boilerplate` refreshes the instruction files of an existing plugin with this text.
- Developer mode now knows about the agent files: asked about using an AI coding agent on a plugin, NuCore explains what the files are and how each agent reads its own, and points you to `regenerate_plugin_boilerplate` for plugins generated before they existed. The ownership marker and `agent_files_skipped` are explained too. Customer mode is unchanged.

## 2.7.2 - 2026-12-16

Picks up nucore-ai 4.6.1 and 4.6.2.

### In eisy-ai

- Require `nucore-ai>=4.6.2` (was `>=4.6.0`), which brings in the 4.6.1 and 4.6.2 changes below.

### From nucore-ai 4.6.2 (2026-12-16)

- Generated plugins now include agent-instruction files so an IDE agent (Copilot, Claude Code, Gemini CLI, Cursor, Codex) picks up the plugin's layout and editing rules on its own: `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.github/copilot-instructions.md` and `.cursor/rules/nucore.mdc`, plus the developer guide `docs/nucore_agent_guide.md`. A file without the "Generated by NuCore AI" marker line is treated as the developer's own and is left alone; deleting the marker takes ownership of a generated file.
- **Upgrade note:** run `regenerate_plugin_boilerplate` once per existing plugin to add these files.
- New command-line runner, `python -m unified.plugin_authoring.cli <tool> '<json>'` (`--list`, `--describe <tool>`), which runs the plugin-authoring tools from a terminal so an IDE agent can call them directly, with no server and no MCP. Tools that need the hub return an error.

### From nucore-ai 4.6.1 (2026-12-13)

- Fix `/compact-session` showing no activity: the "AI busy" animation now runs for the whole summarization call, and always stops afterwards, including when compaction fails or there is nothing to compact.

## 2.7.1 - 2026-12-11

### In eisy-ai

- The MCP server's network listener (port 8260) now accepts IPv6 connections as well as IPv4. It was bound to `0.0.0.0`, which is IPv4-only; it now binds all interfaces on both families.

## 2.7.0 - 2026-12-09

Picks up nucore-ai 4.6.0.

### In eisy-ai

- Require `nucore-ai>=4.6.0` (was `>=4.5.0`).
- README, "Advanced plugin features": the **Webhooks** bullet now explains that eisy-ai asks which portal the plugin's webhook address uses (my.isy.io, dev.isy.io, or configurable by the installer through a `webhook_host` setting) and that "Remote connection offline" refers to that portal.

### From nucore-ai 4.6.0 (2026-12-09)

- The webhook portal is now the developer's choice instead of a guess from the eisy's store. When a plugin receives webhooks, plugin authoring asks which portal to use and will not generate the plugin until it is told: `my.isy.io` (production), `dev.isy.io` (development), or `configurable`. The generated plugin's "remote connection offline" message names the chosen portal.
- With `configurable`, the generated plugin gets a `webhook_host` setting on its configuration page (default `my.isy.io`), documented there, that accepts only `my.isy.io` or `dev.isy.io`; an empty or unsupported value is logged as an error and falls back to `my.isy.io`. After changing it, restart the plugin so the new address is registered with the third-party service.
- **Upgrade note:** a webhook plugin generated with nucore-ai 4.5.0 has no stored portal choice, so refreshing its boilerplate now returns an error asking for a choice and a one-time full regeneration. Webhook plugins from before 4.5.0 are unaffected.

## 2.6.0 - 2026-12-09

Picks up nucore-ai 4.4.1 and 4.5.0.

### In eisy-ai

- Require `nucore-ai>=4.5.0` (was `>=4.4.0`), which brings in the 4.4.1 and 4.5.0 changes below. `udi_interface>=3.4.10` is unchanged.
- README, "For installers" under file attachments: the minimum `nucore-ai` version now reads 4.4.1 (was 4.4.0). File attachments themselves are unchanged from 2.5.0.
- README, "Advanced plugin features": the **Webhooks** bullet now describes the generated webhook address and secret and the **Test webhook** button, with what each result means.

### From nucore-ai 4.4.1 (2026-12-08)

- Fix a Gemini reply coming back blank with no error. Gemini counts a reasoning model's thinking tokens against `maxOutputTokens`, so a model that spends the whole budget thinking finishes with no text and no tool call, and the customer saw nothing. It now gets the "response got cut off" notice instead. **Upgrade note:** if a Gemini model still gets cut off, raise `max_tokens` on its profile in the plugin's configuration (see POLYGLOT_CONFIG.md); thinking shares that budget with the reply.
- Any other abnormal Gemini finish (including `SAFETY` and `MALFORMED_FUNCTION_CALL`) now logs a warning with the effective `maxOutputTokens` and the thinking and output token counts, which makes `eisyai.log` useful for diagnosing these.
- Catch an empty reply from any provider. The customer now gets a message saying the model returned an empty reply and suggesting a higher `max_tokens`, instead of a silent blank answer, and the empty turn is kept out of the saved history.

### From nucore-ai 4.5.0 (2026-12-09)

- Plugin authoring now generates webhook support for a plugin that receives pushed calls from a third-party service (the **Webhooks** option under "Advanced plugin features" in the README). The generated plugin gets `webhook_url()` (the public portal URL to register with the third party), a random shared secret that is new on every plugin start, and a handler that only passes calls carrying that secret (as a `pragma` header or query parameter) on to the plugin's own `handle_webhook`.
- A generated webhook plugin's Controller gets a **Test webhook** button. It posts to the plugin's own URL and waits for the call to come back through the portal, then shows Success, Timeout, Failure, "Remote connection offline" (PG3 remote connection is not active on my.isy.io) or "Not authorized" (the eisy's uuid is not in the portal account, licensed and authorized). Customers are told to press it after installing.
- **Upgrade note:** a webhook plugin generated with 4.5.0 drops inbound calls that lack the current secret, so its `start()` registers the URL and secret with the provider on every start. For a provider that can send neither a header nor a query string, the model can turn the check off (`webhook_verify_secret: false`), and then says plainly that the endpoint is unauthenticated.
- Webhook plugins generated earlier keep working unchanged: refreshing one with `regenerate_plugin_boilerplate` leaves its direct `handle_webhook` subscription alone until it is fully regenerated. Generated webhook plugins now also import `requests`.
