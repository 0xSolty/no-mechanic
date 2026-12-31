# No Mechanic

Click a part on a 3D car. See what it does, how it sounds when it dies, a fair shop price and how to fix it yourself.

Pick make, year and model, or paste a VIN. The 3D body is redrawn from that model's real measurements and lights up what its owners complain about most: how many, at what mileage, and what they were quoted.

**Live: https://0xsolty.github.io/no-mechanic/**

- 27 parts, 15 of them with DIY steps, 12 with the questions to ask the shop
- "What is it doing?" finds the likely suspects from 12 symptoms
- "Check my quote" compares what the shop asked with the usual price and with what owners of the same model were quoted
- One static page, no tracking, no backend

## Data

| What | Where from |
| --- | --- |
| Complaints, recalls, crash stars, VIN | NHTSA, live |
| Body measurements | Canadian Vehicle Specifications (Transport Canada, via NHTSA vPIC), live |
| Engine, drive, mpg | EPA fuel economy data, model years 2000 to 2020 |
| Prices | US ranges for 2026, sources linked on the page |
| State labor cost | AAA, via World Population Review |

Complaints are written by owners and are not verified by the agency. Bodies are drawn from measurements and are not exact replicas.

Car model: [Car Concept](https://github.com/KhronosGroup/glTF-Sample-Assets/tree/main/Models/CarConcept) by Eric Chadwick, Darmstadt Graphics Group, CC BY 4.0. Repainted, engine parts and sounds added.

Built with Claude Opus 5.6 by [@0xSolty](https://x.com/0xSolty).
