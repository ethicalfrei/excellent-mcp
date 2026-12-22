<p align="center"><img src="logo-400.png" alt="Excellent" width="200"></p>

# Excellent MCP connector

Run your restaurant group's events, leads, contacts, invoices, documents, staff schedule and training,
marketing and investor documents from Claude and other AI assistants.

[Excellent](https://beexcellent.ai) is the operating platform for restaurant groups: private dining and
events (inquiries, proposals, e-signed contracts, banquet event orders, deposits and invoices), room
availability, staff scheduling and training, and guest marketing. The Excellent connector is a hosted
[MCP](https://modelcontextprotocol.io) server that lets an AI assistant read your group's workspace, stage
drafts for your review, and — when you allow it — make everyday changes you can undo.

| Server | URL | Sign-in | MCP Registry |
|---|---|---|---|
| Excellent | `https://beexcellent.ai/api/mcp` (Streamable HTTP) | OAuth with your Excellent account | `ai.beexcellent/excellent` |
| Excellent Reference (free) | `https://beexcellent.ai/api/mcp/public` (Streamable HTTP) | None | `ai.beexcellent/reference` |

- **Docs:** [beexcellent.ai/mcp](https://beexcellent.ai/mcp)
- **Tools:** the signed-in connector lists 106 tools — 104 for your group's records (31 that read, 25 that
  draft, 48 that make changes you can undo) and the free server's two read tools.
- **Claude plugin:** [`plugins/excellent`](plugins/excellent) adds seventeen ready-made workflows on top of the
  connector.

This repository holds documentation and the Claude plugin only. The connector is a hosted service, so there
is nothing to install or run. Everything here is published from Excellent's own codebase on each release, so a
change made in this repository directly is overwritten by the next one; write to support instead.

## What you can ask for

- What the coming days hold by venue: bookings, holds about to lapse, payments coming due and inquiries
  nobody has answered, with your own open to-dos beside them
- One event in full: host and contacts, menu (and where the contract, proposal and BEOs disagree),
  documents and signatures, invoices, installments and payments, and its seating and custom fields
- One invoice in full: every line, the totals, deposit and amount paid, its payment schedule, and whether it
  can still be revised
- Which rooms fit a party size and when they are free on a given day
- Search across events, leads, contacts, invoices, documents and rooms
- Lists of events, leads, contacts, rooms, invoices and documents
- The Events report: revenue booked, collected and outstanding, pace against goal, pipeline, win rate, lead
  sources and the per-venue rollup
- Who is on shift today, and the week's coverage, open shifts and warnings; the training roster's people,
  courses and competencies
- The marketing queue, and drafts of social posts (Instagram, Facebook, LinkedIn), bilingual guest emails
  and post-event thank-you cards
- **Drafts for a person to decide in Excellent:** replies to inquiries, proposals, banquet event orders and
  contracts priced from your own menus, invoices and their payment installments, the day's pre-shift note,
  staff shifts, training courses built from your own lessons and SOPs, new words for the automatic event
  emails, Excellent Partner pro formas, pitch decks and investor updates (the assistant writes the narrative,
  Excellent computes every figure from your records), and imports of contacts, menu items, inquiries, past
  events, the staff roster or a posting plan — each with a review link that works only for you, signed in to
  Excellent. A post, campaign or invoice still in draft can be revised the same way
- **Changes you can undo** (with change access): create and book events, hold, block or book rooms, close a
  venue for a day, turn a hold into an event, give an event extra rooms, seat tables and fill in custom
  fields, move an event or a lead along the pipeline, change a guest count or host, assign or snooze a lead,
  convert an inquiry into an event, add contacts and notes and keep look-alike contacts apart, add staff,
  correct their details, define and assign competencies and courses, add investor contacts and create
  marketing lists. Every change returns a `change_id`, and `undo` puts it back, once, for 30 days unless
  someone has changed the record since

Nothing is published, approved, sent, paid or imported from an assistant. Sending a reply or an invoice,
finalizing a document, publishing a schedule, a post, a course or an email, committing an import and taking
payments stay with a person in Excellent. A record an assistant removes is hidden, not deleted, and can be
restored. One exception: removing a team member deletes for good their profile photo and any allergy or
dietary record they shared.

The **free reference server** needs no account. It answers how Excellent works from its own help text
(`excellent_help`), searches Excellent's public feature, comparison and blog pages
(`search_excellent_pages`), can start a sample workspace with a one-time link for a person to claim
(`start_excellent_workspace`), and, for a diner, can find venues that accept inquiries from AI assistants
(`find_event_venues`) and send one an inquiry (`send_event_inquiry`). It reads no restaurant group's data.

## Example prompts

> What does the next two weeks of private events look like across all our locations?

> Which new leads haven't been contacted yet, and what dates and party sizes are they asking about?

> Is the Garden Room free next Saturday evening for 60 people?

> Pull up the Adler gala: who's hosting, what's on the menu, and what's still owed?

> How are we pacing against this year's events revenue goal, and which location is behind?

> Draft an Instagram post about our patio room using our recent events.

> Book the Kim inquiry into the Garden Room for Saturday 6 to 11 and draft a reply confirming it.

> Build the BEO for the Adler wedding.

> They're 80 now, not 60 — update the Adler wedding. Actually, undo that.

> We're closed on Thanksgiving — block the Mission venue for the day.

> Draft our Q3 investor update and lead with how bookings grew.

> Import this list of contacts from our old system.

## Connect

You need an Excellent account on the team of the group you want to connect. The assistant sees only that
group, acts as you with your role, and only after you approve the connection. To draft, tick **Also allow
drafts** when you approve; to let it make changes you can undo, also tick **…and make changes you can undo**.

### Claude

In Claude, go to **Settings → Connectors**, find Excellent in the directory and choose **Connect**. Or add a
custom connector with the URL `https://beexcellent.ai/api/mcp`. Sign in to Excellent and approve access.

For the free reference server, add a custom connector with `https://beexcellent.ai/api/mcp/public` and no
sign-in.

### Claude Code

Install the plugin:

```
/plugin marketplace add ethicalfrei/excellent-mcp
/plugin install excellent@excellent
```

Or add the connector on its own:

```sh
claude mcp add --transport http excellent https://beexcellent.ai/api/mcp
```

Then run `/mcp` in Claude Code and sign in.

### Cursor

Add to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "excellent": {
      "url": "https://beexcellent.ai/api/mcp"
    }
  }
}
```

### VS Code

Add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "excellent": {
      "type": "http",
      "url": "https://beexcellent.ai/api/mcp"
    }
  }
}
```

### Other MCP clients

Any client that supports remote MCP servers with OAuth sign-in can use `https://beexcellent.ai/api/mcp`. A
client that only accepts a bearer token can use a scoped, expiring token you mint for yourself in Excellent
(see the [connector guide](https://beexcellent.ai/mcp)). The connector is tested in Claude.

## Your data

- You sign in with your own Excellent account and approve the connection. Each connection sees exactly one
  group and can only read, draft and change what your role allows.
- Connections use OAuth 2.1 with PKCE and short-lived access tokens. No tool takes or returns a password.
- You can see and disconnect your connections in Excellent under **Settings → AI assistant access**, or
  remove the connector from your AI app's settings.
- What you type in a chat is handled by your AI provider under its own terms. Excellent's
  [privacy policy](https://beexcellent.ai/privacy) and [security page](https://beexcellent.ai/security)
  cover your Excellent data.

## Support

Email [support@beexcellent.ai](mailto:support@beexcellent.ai) or see the
[connector guide](https://beexcellent.ai/mcp#support). Every error the connector returns ends with a code
in parentheses; include it when you write.
