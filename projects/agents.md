[← Bon Andre Opina](../README.md) &nbsp; · &nbsp; [Agent source](https://github.com/Boniqx/full-stack-lab/tree/main/src/lib/agents)

# Three AI agent demos

**Booking, account support and housing search** · TypeScript, Next.js, Cloudflare Workers AI, OpenAI

I built these demos to explore where a language model helps and where the application needs the final say. Each one works with sample records and has a local fallback.

| Demo | Example request | What the application checks |
| --- | --- | --- |
| **Waypoint** | “Can I move my stay to next weekend?” | Looks up the booking and previews the date change without modifying it. |
| **Fairplay** | “Why is my verification pending?” | Checks the account status and support policy. Sensitive requests follow a fixed handoff path. |
| **Dwell** | “Find me a two-bedroom home within my budget.” | Filters the catalog by city, budget and minimum bedroom count. A follow-up can change one condition without losing the others. |

### How an answer is assembled

The optional model first picks from a limited list of request types. The server validates the choice and looks up the relevant records. The response model can phrase an answer using those results. If a provider fails or the classification is uncertain, the local rules still produce a response.

The model integrations were tested with simulated provider responses. The demos cannot change a reservation, approve verification or book a viewing.
