# Agentic Discovery Endpoints Reference

Building OS is a contributing member of the **ADAPT Alliance** ([hotelmcp.org](https://www.hotelmcp.org/about) - Alliance for Direct Accommodation Protocol & Technology). Every property scaffolded with `/building-os` can expose standard machine-readable endpoints so AI travel agents (Claude, ChatGPT, Gemini, Perplexity) discover and book rooms directly with under 8% commission and 100% guest data ownership.

## Discovery Endpoints to Host Under `public/`

| Endpoint | Format | Template | Purpose |
|----------|--------|----------|---------|
| `/.well-known/hotel.md` | Markdown | `templates/hotel.md.template` | Zero-infrastructure booking sheet: room types, direct rates, policies, amenities, booking URL |
| `/.well-known/mcp.json` | JSON | `templates/mcp.json.template` | Model Context Protocol descriptor advertising live tools (`search_availability`, `get_rates`, `get_property`, `create_booking`, `cancel_booking`) |
| `/llms.txt` | Plain Text / MD | Optional (custom) | Concise AI-readable overview of the property, location, revenue modes, and protocol entrypoints |
| `/robots.txt` | Plain Text | Optional (custom) | Explicit pointers allowing AI user-agents to index `/.well-known/hotel.md` and `/llms.txt` |

## Standard MCP Tool Surface

Generated from `templates/mcp.json.template` into `public/.well-known/mcp.json` when agentic discovery is enabled:

```json
{
  "tools": [
    "search_availability(city, check_in, check_out, guests, max_rate?, room_type?)",
    "get_rates(property, check_in, check_out, format?)",
    "get_property(property)",
    "create_booking(property, room_type, check_in, check_out, guest_name, guest_email)",
    "cancel_booking(booking_id, reason?)"
  ]
}
```

## Commercial Commitments

- **Under 8% max commission** compared to 15-25% OTA commissions.
- **100% guest data ownership** - guest emails, preferences, and loyalty history remain with the property.
- **No Rate Parity clause** - properties set direct rates freely.
- **No Last Available Room clause** - properties retain full inventory control.
- **Programmable settlement** - direct payment reconciliation without virtual credit card (VCC) friction.

Live reference endpoints are served at:
- `https://www.building-os.io/.well-known/hotel.md`
- `https://www.building-os.io/.well-known/mcp.json`
- `https://www.building-os.io/llms.txt`
