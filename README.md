# Which Audiences Are Worth the Ad Spend?
Analysis of 1,143 Facebook ads across 3 campaigns to see how age, gender, and campaign settings affect acquisition cost.

## Key findings
- Cost per purchase ranged from $25.55 (men 30–34) to $119.94 (women 45–49).
- Older audiences and women clicked more but enquired less, so the biggest drop-off happened between click and enquiry.
- The same age group cost $4.45 vs. $37.43 per purchase depending on the campaign.

## Limitations
- No revenue per purchase, so results are based on cost alone, not profit or return on ad spend (ROAS).
- Campaign settings (budget, bidding, creative, product) aren't included, so differences between campaigns can't be fully explained.
- Campaign 916 had only 3–11 purchases per age group, too few to draw reliable conclusions.
- 204 ads recorded enquiries with no clicks, likely view-through conversions, so some results depend on how Facebook attributes them.

## Recommendations (within these limits)
- Gradually shift budget toward men and the 30–34 age group, which had the lowest cost per purchase, while monitoring whether costs rise as spend scales.
- A/B test the landing page or offer for older audiences, whose drop-off happens between click and enquiry, and for women, who convert less at both the enquiry and purchase stages.
- Investigate what Campaign 936 did differently: the same age group cost about 8x less per purchase there than in Campaign 1178.
- Add revenue data to measure return on ad spend before making larger budget decisions.

## Tools
Python (pandas, NumPy, Matplotlib, Seaborn, SciPy)

## Data
Sales Conversion Optimization dataset from Kaggle:
https://www.kaggle.com/datasets/loveall/clicks-conversion-tracking
