# How Should DAYFORM Athletics Sell to Gen Z on TikTok LIVE?

**A choice-based conjoint (CBC) study of livestream shopping strategies.** Group D team project for USC Marshall MKT 566 (Decision Making Using Marketing Analytics), Fall 2026.

![Title slide](docs/slides/slide01.png)

## About this project

DAYFORM Athletics is a **hypothetical** U.S. athleisure brand that targets Gen Z shoppers (ages 18–29). Acting as its marketing team, we asked one question: when DAYFORM sells on TikTok LIVE, **which promotional offers and livestream features should it prioritize?** Shoppers want several benefits at once, such as discounts, free shipping and free returns, so we used a choice-based conjoint to measure how they trade those benefits off against each other.

**Team (Group D):** Yutong (Gina) Gao, Kiki Huang, Youyou Li, Boyang Miao, Chen Xie, Minnie Zhang

### My role (Kiki Huang)

This was a six-person team project. I contributed to questionnaire design discussions and multiple rounds of survey revisions, including clarifying the shopping scenario and simplifying attribute-level descriptions. I also recruited respondents by sharing the survey with friends and presented the research objectives and conjoint study design in the final presentation.

## Study design

| | |
|---|---|
| **Method** | Choice-based conjoint (Sawtooth Discover) |
| **Target** | U.S. Gen Z consumers aged 18–29, with a focus on potential athleisure shoppers on TikTok LIVE |
| **Sample** | 33 respondents recruited primarily from USC Marshall, with some from other universities. All responses were included in the CBC analysis. |
| **Scenario** | The same $100 athleisure cart, before discounts, shipping and tax. Brand, quality, sizes and colors are held constant. |
| **Tasks** | 10 choice tasks per respondent, each with 3 offers plus "None of these" |

**Attributes and levels (7, chosen jointly by the team):**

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

- **Commercial terms account for most measured importance.** Promotion, returns, and shipping together account for **62.2%** of attribute importance within the tested design. Returns and shipping combined account for 32.3%, compared with 30.0% for promotion. Percentages are calculated using unrounded values.
- **The tested return-policy upgrade produces the largest estimated utility gain among these comparisons.** Moving from no returns to free 30-day returns adds **123.8** utility points, compared with **93.8** for increasing the discount from 10% to 25%, and **90.4** for switching from $4.99 shipping to free shipping.
- **70 and 200 viewers have similar mean utilities.** Moving from 20 to 70 viewers adds 67.6 utility points, while moving from 70 to 200 changes utility by −2.4 points. This does not establish a general audience-size plateau.
- **Fitness professionals have the highest mean host utility.** Offers lasting until livestream end also score higher on average than 10-minute offers. These rankings are descriptive; pairwise statistical significance was not established.

### Recommended LIVE offer to pilot

25% off · Styling & sizing Q&A · Fitness-professional host · Free shipping · Free 30-day returns · Offer ends at livestream end

This offer combines the highest mean-utility level of each brand-controlled attribute. It is not a simulated choice share or a profit optimum, and near-ties should be tested.

Viewer count was a contextual attribute: 70 viewers had the highest mean utility, but its score was close to 200 viewers and should not be treated as an audience-size target.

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

*DAYFORM Athletics is a fictional brand created for a course project. Slide 3 includes a TikTok LIVE screenshot from @halara.everyday and a DAYFORM concept mockup created by Group D. Source attribution is provided in the deck.*
