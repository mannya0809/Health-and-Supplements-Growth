# H&S diagnosis: the 2x3 grid and where to start

Dec 17, 2026 · Mannya

## Summary

Prioritise one cell: **FirstClub customers who take supplements but buy them elsewhere.** It is the largest reachable cell (roughly 1.2 to 1.7 lakh people, a guess), 12 to 18 times the 9,800 who buy H&S on FirstClub today, and they are already in the app, so winning them costs product work, not acquisition spend or discounts.

The three biggest reasons they buy elsewhere are fixable without discounts: they don’t know FirstClub sells supplements (34% of surveyed supplement takers), their brand or variant is missing (31%), and they want reviews or proof the product is genuine before buying (27% and 16%). Price is real (29%) but concentrated in big-ticket protein and multivitamins, where we should not try to win on price.

Which people inside this cell to start with (parents, 45+, fitness) is parked until the goal thread settles it.

## The 2x3 grid, sized

Only the top row can be sized from the data pack; the bottom row needs Bengaluru-wide data we don’t have. Figures marked **(guess)** rest on the assumption that 50% to 70% of FirstClub customers take a supplement, which is lower than the 73% LocalCircles found in urban India because that panel is self-selected.

|  | Buys H&S on FirstClub | Takes supplements, buys elsewhere | Doesn’t take supplements |
| --- | --- | --- | --- |
| **FirstClub customer** (2.6 lakh ordered in 90 days) | **9,800** (3.8%), ₹1.43 Cr, about ₹1,460 each per quarter. 73% of first-time buyers don’t buy again within 90 days | **1.2 to 1.7 lakh (guess)**. In the survey only 6% of supplement takers mostly buy on FirstClub | **0.8 to 1.3 lakh (guess)** |
| **Not a FirstClub customer** (rest of Bengaluru) | Empty by definition | Large, not sized. Needs acquisition spend | Large, not sized. Needs acquisition and habit change |

**Why the elsewhere cell wins.** If 10% of it moved to FirstClub, H&S buyers would roughly double to 22,000 to 27,000, with no acquisition cost. The current-buyer cell is too small to scale from (doubling frequency adds about ₹1.4 Cr a quarter at best). The non-taker cell needs us to create a habit, and urban non-takers are few: in PwC’s 2026 India survey only 4% said they don’t buy any health and wellness products. The non-customer row is a marketing problem first, and FirstClub’s pitch to them is stronger once the in-app experience works for existing customers.

**What they buy elsewhere today** (survey of 640 FirstClub supplement takers, weighted across all segments): online marketplace 41%, offline pharmacy 23%, brand website 15%, other quick-commerce app 15%, FirstClub 6%.

## Why Indians who take supplements don’t buy them online or on quick commerce

Across India, the pharmacy and the doctor still decide most supplement purchases, and trust in what is sold online is low. Quick commerce is growing fast but from a small base, and mostly on protein.

- **The pharmacy is still the default.** 64% of urban supplement takers buy at a local medical or general store and 30% online ([LocalCircles via ThePrint](https://theprint.in/feature/indian-supplements-without-prescriptions-red-flags/3119953/), 90,000+ responses, Dec 2026). In PwC’s 2026 survey the local chemist leads at 56%, with quick-commerce apps at 42% (multiple answers allowed) ([PwC](https://www.pwc.in/industries/retail-and-consumer/voice-of-the-consumer-2026-india-perspective.html)).
- **The doctor picks the brand.** 66% say a doctor’s recommendation shaped their brand choice ([ThePrint](https://theprint.in/feature/indian-supplements-without-prescriptions-red-flags/3119953/)). On FirstClub this shows up as “doctor or pharmacist decides” at 14% overall and 41% among 45+.
- **Fakes and bad experiences.** 79% of urban Indians have bought a counterfeit at least once and 54% say they or someone they know had a health or safety problem from one; online marketplaces are increasingly linked to unknowing purchases ([ISB with YouGov](https://www.isb.edu/faculty-and-research/isb-institute-of-data-science/research/counterfeit-crisis-in-india-consumers-consumption-and-consequences), n=1,012). About 24% of supplement takers had a side effect in the past year ([ThePrint](https://theprint.in/feature/indian-supplements-without-prescriptions-red-flags/3119953/)).
- **Regulators are cracking down, which raises doubt.** Maharashtra FDA seized ₹108 crore of products in Nov 2026, FSSAI suspended six manufacturers’ licences, and ASCI found 60 of 61 nutraceutical ads broke its code ([ThePrint](https://theprint.in/feature/indian-supplements-without-prescriptions-red-flags/3119953/)).
- **Online is small but quick commerce is the fastest part.** Online is about 24% of a $5.3B market (FY26); quick commerce is about 17% of online and could reach 37% to 47% by FY31. About 55% of supplements sold on quick commerce are protein and sports nutrition ([Redseer via BW Retail World](https://bwretailworld.com/health/indias-health-supplements-market-nears-usd-10-bn-quick-commerce-eyes-47-share), Nov 2026).
- **Supplements read as medicine, not a daily item.** Redseer describes supplements as seen as “a recovery or medicinal product rather than a daily wellness essential”, and HealthKart says small packs and sachets do best on quick commerce ([NutraIngredients](https://www.nutraingredients.com/Article/2025/10/08/nutra-businesses-ride-on-indias-q-commerce-boom/)).

I couldn’t find a recent, credible Indian survey on why non-takers don’t take supplements; the studies that turn up are small student samples. That gap is one more reason not to start with the non-taker cell.

## Why H&S is small on FirstClub: hypotheses and tests

Six reasons, ordered by how much of the elsewhere cell each one blocks and how cheap it is to fix. Survey shares are weighted across all 640 respondents.

| # | Hypothesis | Evidence in the data pack | How to test it |
| --- | --- | --- | --- |
| 1 | **They don’t know we sell supplements** | 34% say so (46% of parents). Only 9% of H&S buyers bought it on their first order; 52% first bought on order 11 or later | Holdout test: show an H&S entry point on home and cart to customers with 5+ orders and no H&S purchase. Measure first-H&S-purchase rate vs control over 4 weeks |
| 2 | **Their brand or variant is missing** | 31% (48% of fitness). Searches with near-zero add-to-cart: Horlicks 480/wk at 6%, Bournvita 0%, Pediasure 2%, iron 2%, pre-workout 2%, fish oil 4%, vitamin D 5% | Audit each zero-converting term: is the item missing, or are results irrelevant (Horlicks shows 125 results)? List the top 10 missing SKUs, then track search add-to-cart after listing them |
| 3 | **They don’t trust the product page enough to buy** | 27% want reviews first, 16% unsure it’s genuine or fresh. Product page to cart is 7% for vitamins and 10% for kids’ and women’s vs 27% store-wide | A/B a product page with reviews, sourcing (“from brand or authorised distributor”), batch and expiry date shown. Measure page-to-cart by sub-category |
| 4 | **Short expiry and damaged packs push them away** | 6.1 complaints per 1,000 units vs 3.4 store-wide; 41% are short expiry, 22% damaged seal. Gut health arrives with 4 of 12 to 18 months left, protein 5 of 18 | Compare repeat rate of customers whose first H&S order had a complaint vs not. Set a minimum shelf life at delivery and watch complaints and repeat |
| 5 | **They buy in bulk or on subscription elsewhere** | 18% (29% of fitness). 60-day repeat is lowest for long-cycle packs (vitamins 15%, Ayurveda 12%) | Offer a refill reminder timed to pack size (not a discount). Measure repurchase in the pack-adjusted window |
| 6 | **It’s cheaper elsewhere** | 29% (44% of fitness). Gap to lowest marketplace price is large on big-ticket items (multivitamin +39%, ashwagandha +38%, whey +32%) and small on everyday ones (electrolytes +6%, probiotic +9%) | Across SKUs, plot conversion against price gap. If conversion only drops where the gap is above about 15%, lead with low-gap categories and don’t chase whey on price |

What this points to: reasons 1 to 4 are about discovery, range and trust, which suit a quality-first brand. Reason 6 is the one we should accept rather than fight, given no discount-led growth. Electrolytes and gut health have the smallest price gaps and the best repeat (38% and 31%) and add-to-cart (29% and 22%), so they are natural lead categories for the elsewhere cell.

## Data traps

- **H&S buyers retain better, but H&S didn’t cause it.** 58% vs 41% still ordering in month 3 (table F), but the H&S group also placed 4.6 vs 2.1 orders in the first 30 days. Heavier shoppers see more of the catalogue and are more likely to try H&S. Only a holdout test can show H&S lifts retention.
- **60-day repeat undercounts long-cycle packs.** A 60-tablet multivitamin or a 1 kg whey lasts 1 to 2 months or more, so a loyal buyer can look like a non-repeater. Measure repeat in a window matched to pack size.
- **Zero add-to-cart isn’t the same as zero results.** Horlicks shows 125 results and still converts at 6%, so the gap may be relevance or a missing exact SKU, not an empty search.
- **Protein’s 45% share hides a weak position.** It has the biggest price gap, 11% page-to-cart and 24% repeat. Its sales are large because its price is high (₹1,850 average).
- **The survey isn’t the customer base.** The 640 are FirstClub customers who already take supplements; segments are self-reported and fitness people are 38% of the sample. Don’t read segment shares as market shares.
- **The biggest health searches are in other categories.** High-protein milk (4,800/wk), paneer and bread are counted outside H&S (protein bars probably too, as snacks), so H&S looks smaller than customer intent is.

## Assumptions and open questions

- **Assumption:** 50% to 70% of FirstClub customers take a supplement. This drives the size of the two right-hand cells. Do we have any data to firm it up, such as a question in the next app survey?
- **Assumption:** the 640 survey answers reflect all supplement takers on FirstClub. If fitness people are over-represented, price matters less than the survey suggests.
- **Assumption:** customers who bought H&S in the last 90 days are roughly the ones who would also have bought it over 12 months; table F covers 12 months, table B covers 90 days.
- **Open:** which people inside the elsewhere cell to start with (parents, 45+, fitness) is parked until the goal thread settles it.
- **Open:** is the price gap in table D typical, or did the check day catch a marketplace sale?

## Sources

All opened and checked on 17 Dec 2026. Internal figures come from the case study data pack (tables A to G).

- [ThePrint, 7 Dec 2026: LocalCircles survey and regulator actions](https://theprint.in/feature/indian-supplements-without-prescriptions-red-flags/3119953/)
- [PwC Voice of the Consumer 2026, India perspective](https://www.pwc.in/industries/retail-and-consumer/voice-of-the-consumer-2026-india-perspective.html)
- [ISB Institute of Data Science: Counterfeit crisis in India (with YouGov)](https://www.isb.edu/faculty-and-research/isb-institute-of-data-science/research/counterfeit-crisis-in-india-consumers-consumption-and-consequences)
- [BW Retail World, Nov 2026: Redseer supplements market report](https://bwretailworld.com/health/indias-health-supplements-market-nears-usd-10-bn-quick-commerce-eyes-47-share)
- [NutraIngredients, Oct 2025: Q-commerce uptake in India](https://www.nutraingredients.com/Article/2025/10/08/nutra-businesses-ride-on-indias-q-commerce-boom/)
