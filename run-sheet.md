# WholeSave trainer notes

The session plan lives in the guide itself. Open [index.html](index.html) and choose **Run a training session** under Training. It has seven modules (about 80 minutes), the page to open for each one, a check question with its answer, role-play cards and an exit ticket.

This file keeps the extras a trainer may want on paper.

## Questions agents ask, with answers

| Question | Answer |
| --- | --- |
| Is the Energy Made Easy price what they'll pay? | No. It's an estimate from past wholesale prices. They pay the live price every five minutes. |
| Does the cap fee apply if there's no spike? | Yes. It's charged per kW per day, like insurance. |
| What does a 1.2 kW cap cover? | 0.1 kWh in each five minutes (1.2 ÷ 12). The cap limits how hard the home pulls from the grid (kW), not how much it uses in a day. |
| At 80c a kWh, what does the cap do? | Nothing. It only kicks in above $1 a kWh (including GST). |
| Does the cap protect the whole bill? | No. Only covered usage in a spike. Fixed charges and usage above the cap still apply. |
| What happens when prices go below zero? | Each kWh from the grid costs the wholesale price plus the usage charge for that time of day, which is often a credit. The grid can run the home and charge the battery at the same time. Exports at a negative price cost money, so charge the battery instead. |
| What's the default cap on a quote? | 0.1 kW. Change it in Wholesale Cap Demand (kW) and press Update. |
| Can they change the cap later? | Once per quarter, before the next cap period. Raise a Change Price Plan activity. |
| Can the battery react to prices automatically? | Yes, once it's bound in the GloBird app (same steps as ZeroHero binding). Price-driven control charges and discharges at prices they set. |
| What's the membership fee? | $22 a month to access wholesale prices, charged as $0.72127 a day ($264 a year). |
| Can they get alerts? | Yes. High and low price alerts in the GloBird app. Alerts only notify; the battery and cap do the protecting. |
| A customer asks about another retailer. | Speak only about WholeSave. Don't comment on other retailers' prices or service. |

## Worked example: a real 13-day bill

A Victorian WholeSave customer with a 0.1 kW cap paid $56.15 for 9 to 21 August 2026, about $4.32 a day. Use it in module 5 or alongside the Bill estimate page to show what a real bill looks like. Personal details are removed.

| Line | Quantity × rate | Total |
| --- | --- | --- |
| Wholesale usage | 547.68 kWh × $0.03814 weighted average × 1.0699 DLF × 0.9978 MLF | $22.30 |
| Wholesale export | 28.97 kWh × $0.02597 weighted average × loss factors | -$0.80 |
| Peak usage (4pm to 9pm) | 0.20 kWh × $0.3135 | $0.06 |
| Off-peak usage (9pm to 11am) | 49.81 kWh × $0.0759 | $3.78 |
| Solar soak usage (11am to 4pm, VIC only) | 497.68 kWh × $0.0275 | $13.69 |
| Feed-in | 4.16 kWh × 3c and 24.52 kWh × 0.1c | -$0.14 |
| Daily charge | 13 days × $0.583 | $7.58 |
| Wholesale cap charge | 0.1 kW × 13 days × $0.231 | $0.30 |
| Membership fee | 13 days × $0.72127 | $9.38 |
| **Total (inc GST)** | | **$56.15** |

What to point out:

- Peak, off-peak and solar soak usage charges are billed on top of the wholesale usage. Solar soak only applies in Victoria.
- The wholesale usage rate is a weighted average of every 5-minute charge, after the cap, then adjusted for network losses (DLF and MLF).
- This customer ran 91% of their usage in the cheap middle of the day, so their weighted average was under 4c a kWh.
- The cap cost 30c for the whole bill. Their 11-day bill before it was $84.07, with more peak usage (53 kWh) and a weighted average of 7.5c.
- Time periods differ by state. This VIC rate card uses peak 4pm to 9pm; the NSW portal quote uses peak 4pm to 11pm.

## Mistakes to listen for

- Saying the cap covers the whole bill.
- Mixing up kW and kWh ("1.2 kW covers 1.2 kWh").
- Telling the customer what cap to have. Suggest one, or help them work out their own.
- Skipping the risk script, or ticking the acknowledgement box before the customer says yes.
- Pitching WholeSave to someone without a battery.

## After the session

- Listen to two calls per new agent in their first week. Check: questions asked, all three key features covered, cap suggested and read back.
- When rates change, edit the rate boxes on the Bill estimate page.
- Sources: GloBird's public [WholeSave page](https://www.globirdenergy.com.au/energy-saver/wholesave/) and [FAQ](https://www.globirdenergy.com.au/help-support/faq-wholesave/), the explainer video, and internal material (default 0.1 kW cap, quarterly changes, rate cards, push-back lines).

## Open questions

- [ ] **Energy Made Easy listing.** Confirm the listing shows the same rates as the rate card.
