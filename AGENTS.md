<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.

## What Lovable manages

Rules outside this block are the project's own. Change the pieces below in
Lovable, not by hand. With the [Lovable MCP](https://mcp.lovable.dev)
connected, `send_message` asks Lovable to do it; otherwise ask the user to
use the editor.

- **Database.** Do not add or edit `supabase/migrations/` or `drizzle/`.
  Ask Lovable to change the schema.
- **Generated files.** Do not edit a file whose header says it is automatically
  generated.
- **AI gateway.** Keep model calls on Lovable's gateway, and keep
  `LOVABLE_API_KEY` out of browser code.
- **Connectors.** Lovable provides native connectors. `list_connectors` shows
  which are enabled; `add_connector` only returns the dashboard link. When a
  connector is enabled, calls go through the connector gateway and need
  `LOVABLE_API_KEY`. When Lovable does not provide one, users can bring their
  own key and store it in Secrets.
- **Secrets.** Lovable manages them. Do not put secret values in the repo.
<!-- LOVABLE:END -->

## FlyBees project rules
- Business details, services and destinations live in src/data/site.ts — edit content there, not in pages. Why: non-developers can update copy in one place.
- Enquiries are frontend-only with WhatsApp/email handoff (src/lib/enquiry.ts); no database or auth in Phase 1. Why: lean starter budget; add a backend later for direct booking.
- Never show live fares, prices, availability or booking confirmations. Why: no airline/hotel APIs are connected.
- Brand colours/fonts are tokens in src/styles.css (--navy = Royal Blue, --sun = Sunshine Yellow, --font-heading/--font-sans); the logo comes only from the officialLogo slot in src/data/brand.ts. Why: one official brand source, never a redrawn logo.
- Airport choices use the shared AirportAutocomplete and structured id/IATA/ICAO selections validated against the bundled directory; refresh sources through scripts/update-airports.py. Why: all enquiry/planner airport fields share reliable offline search and canonical handoff details without live inventory or credentials.
