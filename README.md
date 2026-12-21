# Portfolio

Small tools I've built. Each one has its own folder here, or its own repo for bigger projects, with a README covering what it does and how to run it.

## Tools

| Tool | What it does | Built with | Status |
|------|--------------|------------|--------|
| [KC Live Intel](https://github.com/JAYDEEMM/kc-live-intel) | Every Kansas City concert and sporting event through 2027 on interactive 2D and 3D maps, with team shortcuts, same-day overlap detection, and an Ask bar answered by Gemini. [2D](https://jaydeemm.github.io/kc-live-intel/) · [3D](https://jaydeemm.github.io/kc-live-intel/3d.html) | JavaScript, Leaflet, MapLibre, deck.gl, Cloudflare Workers, Gemini, GitHub Actions | Live: sports plus about 200 concerts; arena shows waiting on Ticketmaster |
| [venue-ops](https://github.com/JAYDEEMM/venue-ops) | Show-night planner for Arrowhead Stadium and T-Mobile Center: scores each upcoming show for demand from resale prices, weather, opponent strength and competing events, then recommends staffing, lot and gate times, F&B and premium areas, with a guarded Gemini brief and a what-if mode. [Live](https://jaydeemm.github.io/venue-ops/) | JavaScript, GitHub Actions, Cloudflare Workers, Gemini, SeatGeek, Open-Meteo | Built; price history starts once a SeatGeek key is approved |

## Adding a tool

1. Create a folder for it, e.g. `tools/my-tool/`.
2. Add the code and a short README: what it does, how to run it, a screenshot if it has a UI.
3. Add a row to the table above, linking the tool's name to its folder or repo.
