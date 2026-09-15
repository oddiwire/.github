# OddiWire

Self-serve API for the **ODDIN.GG esports odds feed** — live and prematch prices with the provider's
raw no-vig probability on every selection. REST and realtime SSE. League of Legends, CS2, Dota 2,
Valorant, King of Glory, eFootball, eBasketball, eCricket, Rainbow Six and the CS2/Dota 2 duel boards.

**Start in one minute** — the public demo key needs no signup:

```bash
curl "https://oddiwire.com/v1/fixtures?key=demo&limit=3"
```

- Site and free API key: https://oddiwire.com
- API documentation: https://oddiwire.com/docs.html
- Plans and pricing: https://oddiwire.com/#pricing
- Esports API guide: https://oddiwire.com/esports-api.html
- Self-serve vs a direct contract: https://oddiwire.com/compare.html
- For AI agents: https://oddiwire.com/llms.txt and an MCP server at https://oddiwire.com/mcp

Free tier: 100 REST calls per day, no card. Paid plans: $29/month (Basic) and $299/month (Full, with
realtime SSE and price-drop alerts).

This organisation publishes client tooling and integrations for the API. OddiWire is an independent
service and is not affiliated with ODDIN.GG.
