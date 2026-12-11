# Release Notes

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
