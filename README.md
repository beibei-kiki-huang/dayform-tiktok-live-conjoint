# How Should DAYFORM Athletics Sell to Gen Z on TikTok LIVE?

**A choice-based conjoint (CBC) study of livestream shopping strategies.** Group D team project for USC Marshall MKT 566 (Decision Making Using Marketing Analytics), Fall 2026.

![Title slide](docs/slides/slide01.png)

## About this project

DAYFORM Athletics is a **hypothetical** U.S. athleisure brand that targets Gen Z shoppers (ages 18–29). Acting as its marketing team, we asked one question: when DAYFORM sells on TikTok LIVE, **which promotional offers and livestream features should it prioritize?** Shoppers want several benefits at once, such as discounts, free shipping and free returns, so we used a choice-based conjoint to measure how they trade those benefits off against each other.

**Team (Group D):** Yutong (Gina) Gao, Kiki Huang, Youyou Li, Boyang Miao, Chen Xie, Minnie Zhang

### My role (Kiki Huang)

This was a team project. My contributions:

- **Took an active part in every stage of the team's work and attended every meeting.** This included deciding how to design the questionnaire and revising the survey questions through several rounds.
- **Recruited respondents** by sharing the team's survey link with friends. The Sawtooth Discover survey itself was built and launched by teammate Minnie Zhang after the team agreed on its design.
- **Presented slide 4, *Research Objectives & Study Design*,** in the final presentation.

## Study design

| | |
|---|---|
| **Method** | Choice-based conjoint (Sawtooth Discover) |
| **Target** | U.S. Gen Z (18–29) who shop athleisure on TikTok LIVE |
| **Sample** | 33 respondents in the CBC analysis (stated-preference survey) |
| **Scenario** | The same $100 athleisure cart, before discounts, shipping and tax. Brand, quality, sizes and colors are held constant. |
| **Tasks** | 10 choice tasks per respondent, each with 3 offers plus "None of these" |

**Attributes and levels (7):**

| Attribute | Levels |
|---|---|
| Promotional incentive | No discount + free DAYFORM socks · 10% off · 25% off |
| Product presentation | Live try-on & fit demo · Fabric & performance demo · Styling & sizing Q&A |
| Host type | Brand representative · Gen Z creator · Fitness professional |
| Viewer count | 20 · 70 · 200 |
| Shipping | Free · $4.99 |
| Return policy | No returns · 30-day returns, buyer pays return shipping · Free 30-day returns |
| Purchase urgency | Offer ends at livestream end · Offer ends in 10 minutes |

## Key findings

![Part-worth utilities](docs/slides/slide09.png)

**Attribute importance** ([results/importances.csv](results/importances.csv)):

| Attribute | Importance |
|---|---|
| Promotion | 30.0% |
| Return policy | 18.8% |
| Live viewers | 13.7% |
| Shipping | 13.5% |
| Host | 8.9% |
| Product presentation | 8.2% |
| Offer ends | 6.9% |

- **Commercial terms dominate.** Promotion, returns and shipping together make up **62.2%** of importance. Returns plus shipping alone (32.3%) slightly exceed promotion (30.0%).
- **Free returns beat a deeper discount.** Moving from no returns to free 30-day returns adds **+123.8** utility points. Moving from 10% off to 25% off adds **+93.8**, and switching from $4.99 to free shipping adds **+90.4**.
- **Social proof plateaus.** Going from 20 to 70 viewers adds +67.6, but 70 to 200 viewers is a near-tie (−2.4).
- **Expert hosts, low pressure.** A fitness professional is the preferred host (+18.5), and a 10-minute countdown scores below an offer that lasts until the livestream ends.

### Recommended LIVE offer to pilot

25% off · Styling & sizing Q&A · Fitness-professional host · ~70 viewers · Free shipping · Free 30-day returns · Offer ends at livestream end

This offer combines the highest mean-utility level of each attribute. It is not a simulated choice share or a profit optimum, and near-ties should be tested.

![Recommendations](docs/slides/slide12.png)

## Limitations

- Small sample (n = 33), so the findings generalize only to a limited extent.
- Stated preferences from hypothetical choices may differ from actual purchases.
- Findings apply only to the attributes and levels we tested.
- Utility gains are not estimates of conversion, profit or statistical significance.

## Repository contents

| Path | What it is |
|---|---|
| [`deck/DAYFORM_TikTok_LIVE_Conjoint_GroupD.pdf`](deck/DAYFORM_TikTok_LIVE_Conjoint_GroupD.pdf) | Final presentation (PDF, 16 slides) |
| [`deck/DAYFORM_TikTok_LIVE_Conjoint_GroupD.pptx`](deck/DAYFORM_TikTok_LIVE_Conjoint_GroupD.pptx) | Final presentation (PowerPoint) |
| [`results/CBC1_Attribute_Summary.xlsx`](results/CBC1_Attribute_Summary.xlsx) | Sawtooth Discover CBC export: utilities and importances, with standard errors and 95% CIs |
| [`results/utilities.csv`](results/utilities.csv), [`results/importances.csv`](results/importances.csv) | The same export as CSV |
| `docs/slides/` | Slide previews used in this README |

---

*DAYFORM Athletics is a fictional brand created for a course project. The TikTok LIVE screenshot on slide 3 comes from @halara.everyday's public livestream, cited in the deck's references, and is used for educational purposes only.*
