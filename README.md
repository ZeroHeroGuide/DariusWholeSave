# WholeSave training pack

Call guide, interactive playground and training run sheet for GloBird sales agents selling WholeSave, the wholesale price plan with an optional $1/kWh price cap.

| File | What it is |
| --- | --- |
| [index.html](index.html) | **Call guide.** Use it live on a call: qualify the customer (questions, must-haves, redirects to ZeroHero, FullHouse or GloHome), the three compulsory key features, costs, picking a cap demand, and the quote checklist. A side menu opens the Cap calculator and Playground, plus training refreshers (WholeSave basics, a practical Customer FAQ grouped by topic, Cheat sheet). An AI helper chat stays open beside the guide: type (or say) what the customer asked and get an answer plus a line to read out. |
| [playground.html](playground.html) | **Playground.** Hands-on practice: one 5-minute block split at the cap, a whole day of 288 blocks with appliances, solar, battery and price-driven control, a bill laid out like a real WholeSave bill (sample VIC and NSW rates), a daily costs calculator (fixed charges and how many kWh to sell to cover them), and a meter data cap finder: load a customer's interval CSV to see what each cap covers and what it costs (kW × fee × days). |
| [run-sheet.md](run-sheet.md) | **Training run sheet.** A 90-minute session plan with temperature checks, Q&A breaks, quick-fire scenarios, role-play cards, a worked bill example and trainer handover notes. |
| [agent-guide-detailed-training.html](agent-guide-detailed-training.html), [field-guide-cap-demand-and-live-prices.html](field-guide-cap-demand-and-live-prices.html), [battery-vs-no-battery.html](battery-vs-no-battery.html) | Earlier versions and background pages: the detailed training guide, the cap demand field guide, and battery vs no battery. |

Both HTML pages are single files that work offline. The AI helper needs the claude.ai version of the guide; on GitHub Pages or offline it searches the whole guide instead, and gives a "pop you on hold" line when nothing matches. Meter data files are read in the browser and never uploaded. Open them in any browser, or turn on GitHub Pages for this repository to share a link.

Key facts used throughout: prices change every 5 minutes (about -$1 to above $20 a kWh); the cap price is $1/kWh (100c ex GST, 110c inc GST); cap demand in kW ÷ 12 = kWh covered in each 5 minutes; the default quote cap is 0.1 kW, changeable once per quarter through a Change Price Plan activity; membership is $22 a month ($0.72127 a day). Rates vary by area and network, so real quotes always come from the sales portal for the customer's address.

The prices in the playground are invented for teaching. The bill example has had personal details removed.
