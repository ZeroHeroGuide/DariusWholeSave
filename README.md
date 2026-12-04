# WholeSave agent guide

Call guide and training for GloBird sales agents selling WholeSave, the wholesale price plan with 5-minute prices and an optional cap that limits what grid power costs in a spike ($1/kWh including GST).

| File | What it is |
| --- | --- |
| [index.html](index.html) | **The guide.** A side menu with three groups. **On a call:** the Call guide (qualify, the three key features, costs, suggest a cap, quote and sign-up), the Cap calculator, Customer questions (with a Key facts fold) and a helper beside the guide. **Training:** Run a training session (seven modules for team leaders), How WholeSave works, A day on WholeSave (one chart, five customer stories, press Play to watch the day), Practice mode and Jargon. **Extras:** Bill estimate. |
| [playground.html](playground.html) | **The interactive parts.** index.html loads its sections (one 5-minute block, the day, the bill, meter data and jargon) with `?part=`, so the two files must sit side by side. It also works on its own. |
| [run-sheet.md](run-sheet.md) | **Trainer notes.** Q&A bank, a worked real bill, mistakes to listen for. The session plan itself is in the guide. |

Both pages are plain HTML and JavaScript with no build step, and work without AI. In the claude.ai version the helper uses AI; anywhere else it is called "Search the guide": it finds the closest answer, offers a "pop you on hold" line when nothing clearly matches, sends eligibility questions to the internal eligibility workflow, and won't compare other retailers. Meter data files are read in the browser and never uploaded.

Key facts (customers always hear prices including GST): prices change every 5 minutes (about -$1 to above $20 a kWh); the cap price is $1/kWh; the cap limits instant grid draw in kW, and kW ÷ 12 = kWh covered in each 5 minutes; the default quote cap is 0.1 kW, changeable once per quarter through a Change Price Plan activity; membership is $22 a month ($0.72127 a day). At a negative price each grid kWh costs the wholesale price plus the time-of-use usage charge. Rates vary by area and network, so real quotes always come from the sales portal.

Defaults in the day model: 10 kW solar, 30 kWh battery, 10 kW inverter, 28-day bills, typical appliances by time of day. The prices are invented for teaching. The bill example has had personal details removed.
