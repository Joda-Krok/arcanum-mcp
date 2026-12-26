# Arcanum.Life Astrology — remote MCP server

[![Arcanum.Life Astrology MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/io.github.Joda-Krok/arcanum-astrology/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.Joda-Krok/arcanum-astrology)

Exact astrology calculations for AI agents, over the [Model Context Protocol](https://modelcontextprotocol.io).
Your agent stops guessing planet positions and gets them from an ephemeris instead.

- **Endpoint:** `https://api.arcanum.life/mcp` (Streamable HTTP)
- **Auth:** header `X-API-Key` (or `Authorization: Bearer <key>`)
- **Free key:** 500 requests/month — Telegram [@ArcanumLifeAI](https://t.me/ArcanumLifeAI?start=apikey), command `/apikey`
- **Registry:** `io.github.Joda-Krok/arcanum-astrology` in the [official MCP Registry](https://registry.modelcontextprotocol.io)
- **Glama:** [connector page](https://glama.ai/mcp/connectors/io.github.Joda-Krok/arcanum-astrology)
- **Website and REST docs:** [arcanum.life/en/api](https://arcanum.life/en/api/) · [Swagger](https://api.arcanum.life/docs)

Ephemerides: NASA JPL DE440 (planets within 2″ of Swiss Ephemeris on 500 random charts 1850–2150). No AGPL code,
so results can be used in closed commercial apps.

## Tools

| Tool | What it returns | Plan |
|---|---|---|
| `western_natal_chart` | Tropical natal chart: planets, houses (12 systems), angles, aspects, element balance | Free |
| `western_synastry` | Inter-aspects, house overlays, element balance and a compatibility score by category | Pro |
| `western_transits` | Exact transit dates to natal planets and angles for a day, week or month | Pro |
| `horoscope` | Horoscope by sign for a day, week, month or year, from the real sky | Free |
| `tarot_reading` | Rider–Waite spreads: three cards, love, career, Celtic Cross | Pro |
| `numerology_profile` | Pythagorean numerology: life path, personal year, pinnacles, name numbers | Pro |
| `numerology_compatibility` | Numerology compatibility of two people | Pro |
| `vedic_chart` | Sidereal (Lahiri) chart: signs, nakshatras with padas, houses, 48 yogas | Free |
| `vedic_dasha` | Current Vimshottari maha-, antar- and pratyantar-dasha with dates | Pro |
| `vedic_panchang` | Vara, tithi, nakshatra, yoga; sunrise, Rahu Kalam, Abhijit Muhurta | Free |
| `vedic_compatibility` | 36-point Ashtakoota matching, doshas and cancellations | Pro |
| `human_design_bodygraph` | Type, strategy, authority, profile, centers, channels, gates | Pro |
| `moon_phase` | Phase, illumination, tithi, next new and full moon | Free |
| `lunar_calendar` | Lunar calendar for up to 62 days | Pro |
| `griha_pravesh_dates` | Auspicious housewarming dates (Muhurta Chintamani) | Pro |
| `event_muhurta_dates` | Auspicious days for travel, marriage, business, buying, building, haircut, sowing (with tarabala and chandrabala) | Pro |
| `vedic_porutham` | South Indian ten Porutham matching with Rajju and Vedha | Pro |
| `yogini_dasha` | Yogini dasha (36-year cycle) with antardashas | Pro |
| `ashtottari_dasha` | Ashtottari dasha (108 years, BPHS ch. 47) with antardashas | Pro |
| `varshaphal` | Tajika annual chart: solar return, year lagna, Muntha, pancha adhikari | Pro |
| `prashna` | Horary chart for the moment of a question with classical indicators | Pro |
| `find_place` | Coordinates and IANA time zone by place name (GeoNames) | Free |

All tools are read-only. Tip for agents: call `find_place` first to get latitude, longitude and time zone of a birth place.

## Connect

**Claude Code**

```bash
claude mcp add --transport http arcanum https://api.arcanum.life/mcp --header "X-API-Key: YOUR_KEY"
```

**Cursor** — `~/.cursor/mcp.json`

```json
{"mcpServers": {"arcanum": {"url": "https://api.arcanum.life/mcp", "headers": {"X-API-Key": "YOUR_KEY"}}}}
```

**VS Code** — `.vscode/mcp.json`

```json
{"servers": {"arcanum": {"type": "http", "url": "https://api.arcanum.life/mcp", "headers": {"X-API-Key": "YOUR_KEY"}}}}
```

**LangChain / LangGraph** — `pip install langchain-mcp-adapters`

```python
import os
from langchain_mcp_adapters.client import MultiServerMCPClient

client = MultiServerMCPClient({"arcanum": {
    "transport": "streamable_http",
    "url": "https://api.arcanum.life/mcp",
    "headers": {"X-API-Key": os.environ["ARCANUM_API_KEY"]},
}})
tools = await client.get_tools()
```

## Plans

Free: 500 requests/month · Pro: 50,000 requests/month, all tools · Business: 500,000+ requests/month.
Prices and details: [arcanum.life/en/api/#pricing](https://arcanum.life/en/api/#pricing). Every tool call counts as one API request.

## Also from Arcanum.Life

Telegram bots [@ArcanumLife_bot](https://t.me/ArcanumLife_bot) (Western astrology, Tarot, numerology, dream book) and
[@ArcanumLifeAI](https://t.me/ArcanumLifeAI) (Jyotish, Human Design, Vastu, Ayurveda) run on the same calculations.

Support: support@arcanum.life · Places © GeoNames, CC BY 4.0. Interpretations are for entertainment.
