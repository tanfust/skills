# Tanfust Skills

Agent skills for the parts of shipping a product where the documentation stops and the sequencing starts.

Each skill here is a procedure extracted from production work, not a summary of a vendor's docs. Every one of them ends with a way to prove the change landed, because the failures in this territory are silent: a wrong RLS policy returns rows instead of an error, and a wrong webhook handler charges someone twice.

## Install

**Claude Code, as a plugin**

```
/plugin marketplace add tanfust/skills
/plugin install tanfust-skills@tanfust
```

**Any agent, via the skills CLI**

```bash
npx skills add tanfust/skills
npx skills add tanfust/skills --skill supabase-multi-tenant-rls
npx skills add tanfust/skills --skill tanframe-cull-wedding
```

Works with Claude Code, Cursor, Codex, Copilot, Windsurf, Gemini, Cline, opencode, Zed and the rest.

**By hand**

Copy the skill directory into `~/.claude/skills/` or your agent's equivalent.

## Skills

| Skill | What it covers |
| --- | --- |
| [`supabase-multi-tenant-rls`](skills/supabase-multi-tenant-rls) | Organizations, memberships, roles and invites. Non-recursive policies, security definer helpers that cannot be shadowed, the UPDATE `with check` trap, and a cross-tenant proof that either passes or names the leak. |
| [`supabase-auth-emails`](skills/supabase-auth-emails) | Branded React Email templates for confirmation, magic link, recovery, invite and email change. The `token_hash` link flow that survives being opened on another device, custom SMTP so customers actually receive mail, `supabase config push` so production stops sending the default, and a verification that reads the sent message back out of Mailpit. |
| [`paddle-domain-verification`](skills/paddle-domain-verification) | Getting a domain through Paddle's website approval, or fixing a rejection. The facts that must match the Paddle account, the verbatim Merchant of Record sentence, a refund window with nothing attached to it, sourced requirements with URLs, templates with placeholders, and a curl check that runs against the live pages before you submit. |
| [`paddle-webhooks`](skills/paddle-webhooks) | Fulfilling one-time digital purchases from Paddle Billing into Supabase. Signature on the raw body, an `event_id` ledger, licences keyed on (transaction, product), refund and chargeback revocation by adjustment action and status with an `occurred_at` guard, and a verification that replays the simulator and reads the ledger. |
| [`revenuecat-supabase-entitlements`](skills/revenuecat-supabase-entitlements) | Syncing RevenueCat subscriptions into an `entitlements` table that RLS can read. An Edge Function that authenticates the shared header, dedupes on event id, then fetches the subscriber and writes expiry-based truth instead of trusting the event type; sandbox kept out of production; the paywall states; a drift query. |
| [`agent-readable-site`](skills/agent-readable-site) | Making a marketing site legible to agents. A generated `llms.txt`, a markdown mirror with negotiation that never catches browsers, Content-Signal in `robots.txt`, `Link` headers, 404s in the client's format, an optional MCP card, and a script that asserts the whole contract against the deployed host. |
| [`tanfust-skills`](skills/tanfust-skills) | Index and routing for the pack. |

`supabase-auth-emails` used to live in its own repository; its history was merged into this one.

### TanFrame skills, for photographers and videographers

These work inside [TanFrame](https://tanframe.app), a desktop app for wedding photographers, through its built-in MCP server. They need the app: open it once, then click **AI agent** for the set-up of your client. The agent reads, draws previews and proposes. It never accepts, saves, exports or deletes, and never touches Google Drive. You review every proposal in TanFrame.

| Skill | What it covers |
| --- | --- |
| [`tanframe-cull-wedding`](skills/tanframe-cull-wedding) | A first pass, moment by moment. Which close calls to look at, blink and blur flags as hints, a target count that does not empty part of the day, and a check that every moment still has a photo. |
| [`tanframe-edit-wedding`](skills/tanframe-edit-wedding) | One look per scene. An anchor frame, each photo's own recipe copied before it is changed, the photo's own tone model kept, and previews measured before one batch is proposed. |
| [`tanframe-retouch-portraits`](skills/tanframe-retouch-portraits) | Light skin, eye and teeth work with Smart Masks. A trial crop to check each face up close, because whole-photo previews and numbers hide plastic skin. |
| [`tanframe-style-match`](skills/tanframe-style-match) | The photographer's own learned style on a new shoot. What the training score really says, then proposals compared with delivered finals in the same kind of light. |
| [`tanframe-video-prep`](skills/tanframe-video-prep) | Clips before the edit. Which to keep, what they show, the best part of each and a first order, with speeches left for the ear, frame numbers in each clip's own rate, and a check that no kept clip fell out of the order. You send the timeline to Final Cut Pro, Premiere Pro or DaVinci Resolve. Needs a TanFrame release newer than 1.4.0. |
| [`tanframe-shoot-safety-audit`](skills/tanframe-shoot-safety-audit) | Before a card is formatted. Every card, copy and backup reported as TanFrame judges it, and never "safe" for a card TanFrame has not read. |

Previews, clip frames and file names go to your AI provider. Check that you may share a client's photos and footage that way.

## What these skills are not

They teach the procedure. They do not ship the implementation.

The full multi-tenant schema, the fulfilment tables, and the entitlement sync are in the TanBase boilerplates at [tanfust.com](https://tanfust.com). Use a skill to get it right by hand. Use the product to skip the week.

## Contributing

Issues and PRs welcome, with one rule that decides everything: a skill gets merged if it is a procedure someone has run in production at least three times, and it defines how to verify the result. Skills for Tanfust's own products are verified against the shipping product instead. Skills that restate documentation get closed, politely.

The full standard is in [skills-framework.md](skills-framework.md), the short version in [CONTRIBUTING.md](CONTRIBUTING.md). Run `python3 scripts/validate.py` before pushing; CI runs the same checks. Security problems in a skill's advice go to the address in [SECURITY.md](SECURITY.md), not a public issue.

## License

MIT. See [LICENSE](LICENSE).
