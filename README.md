# Avocado Price Elasticity Analysis — How Do Consumers Respond to Price Changes?

## 📌 Project Overview
This project applies econometric price elasticity modelling to 
real weekly retail scanner data from the Hass Avocado Board, 
covering 53,000+ observations across 51 US regions from 2015-2023.

The analysis goes beyond a single elasticity number — it investigates 
how price sensitivity differs between conventional and organic avocados, 
varies across US regions, changes seasonally, and identifies a 
psychological price threshold for organic buyers rooted in behavioural 
economics theory.

**Tools Used:** Python (Pandas, NumPy, SciPy, Matplotlib, Seaborn)  
**Dataset:** Hass Avocado Board — Weekly Retail Scanner Data 2015-2023  
**Techniques:** Log-Log Regression, Price Elasticity of Demand, 
Regional Segmentation, Seasonality Analysis, Threshold Analysis

---

## 🎯 Business Question
The Hass Avocado Board wants to understand:

1. How sensitive is consumer demand to price changes — and does 
   this differ between conventional and organic avocados?
2. Which US regions are most and least price sensitive — enabling 
   regionally differentiated pricing strategies?
3. Are there seasonal windows where price increases are safer or 
   riskier?
4. Is there a psychological price ceiling beyond which organic 
   buyers significantly reduce consumption?

---

## 📊 Dataset
- **Total observations:** 53,415 weekly records
- **Date range:** January 2015 — December 2023 (9 years)
- **Regions:** 51 individual US markets
- **Product types:** Conventional and Organic Hass avocados
- **Key columns used:** Date, AveragePrice, TotalVolume, type, region

> **Note on data preparation:** The dataset contains both individual 
> city-level records and regional aggregates (TotalUS, West, Northeast 
> etc.). To avoid double counting, regional aggregates were separated 
> from individual markets. All elasticity analysis was conducted on 
> individual city-level data only (45,024 observations).

---

## 🔍 Methodology

### Price Elasticity — Log-Log Regression
The standard econometric approach for elasticity estimation: log(Volume) = α + β × log(Price) + ε

The coefficient β directly gives the elasticity — the percentage 
change in quantity demanded for a 1% change in price. This method 
is robust to non-linear price-volume relationships and produces 
scale-independent coefficients comparable across regions and 
product types.

### Regional Analysis
Individual log-log regressions were run for each of the 51 regions 
separately for both conventional and organic avocados. Results were 
filtered for statistical significance (p < 0.05) before reporting. 
All reported regional elasticities were validated against observation 
counts to ensure reliability.

### Price Threshold Analysis
Organic avocado volume was segmented into price buckets ($0.25 
intervals) to identify non-linear demand behaviour and psychological 
price points consistent with reference price theory.

---

## 📈 Key Findings

### 1. National Elasticity
| Type | Elasticity | R² | P-Value | Observations |
|------|-----------|-----|---------|--------------|
| Conventional | -0.765 | 0.035 | <0.0001 | 22,515 |
| Organic | -0.777 | 0.026 | <0.0001 | 22,512 |

Both results are statistically significant at the 99.9% confidence 
level. A 1% increase in price leads to approximately 0.77% decrease 
in volume for both types — classifying avocado demand as **inelastic** 
at the national level (elasticity between 0 and -1).

### 2. Surprising Finding — Organic More Elastic Than Expected
Contrary to the initial hypothesis that organic buyers would be 
less price sensitive (given they already pay a premium), organic 
avocados show slightly higher elasticity (-0.777) than conventional 
(-0.765) at the national level, and dramatically higher elasticity 
in many individual markets.

**Behavioural explanation:** Organic buyers have an easy substitute 
— conventional avocados. When organic prices rise significantly, 
committed avocado consumers switch to conventional rather than 
reducing consumption altogether. Conventional buyers have no 
equivalent easy substitute.

### 3. Regional Variation — Conventional
| Most Price Sensitive | Elasticity | Least Price Sensitive | Elasticity |
|---------------------|------------|----------------------|------------|
| BuffaloRochester | <-1.0 | Boise | ~0.0 |
| Miami | ~-1.0 | CincinnatiDayton | ~-0.4 |
| Orlando | ~-0.95 | Nashville | ~-0.42 |

BuffaloRochester is the only conventional market with elasticity 
beyond -1.0 — meaning price increases here reduce total revenue. 
Boise shows near-zero elasticity — the safest market for price 
increases.

### 4. Regional Variation — Organic
| Most Price Sensitive | Elasticity | Least Price Sensitive | Elasticity |
|---------------------|------------|----------------------|------------|
| Tampa | ~-3.5 | Louisville | >0 |
| Orlando | ~-3.2 | Spokane | ~-0.3 |
| NewYork | ~-2.8 | Seattle | ~-0.35 |
| NewOrleans | ~-2.7 | Portland | ~-0.38 |

Organic elasticity varies dramatically across regions. Florida 
markets (Tampa, Orlando) are extremely price sensitive — a 1% 
price increase leads to 3%+ volume loss. Pacific Northwest markets 
(Seattle, Portland) show committed organic buyers who barely respond 
to price changes — consistent with the strong health-conscious 
consumer culture in these cities.

> All regional elasticity estimates were validated against 
> observation counts. No suspicious results were found — extreme 
> elasticity values reflect genuine consumer behaviour rather than 
> statistical noise from limited data.

### 5. Seasonal Patterns
**Conventional avocados:**
- Prices lowest in January-February (~$1.06-1.08) — Mexican 
  harvest peak increases supply
- Volume spikes in February (Super Bowl effect) and May 
  (Cinco de Mayo) — cultural events override price sensitivity
- Volume declines steadily from June-November as prices rise

**Organic avocados:**
- Same price seasonality as conventional — peaks in August (~$1.85)
- Volume drops sharply in summer (July-August) when prices peak — 
  no cultural event to compensate
- Cleaner inverse price-volume relationship than conventional 
  throughout the year

### 6. Psychological Price Threshold — Organic
| Price Range | Avg Volume | Change |
|-------------|-----------|--------|
| <$1.25 | 31,700 | — |
| $1.25-$1.50 | 20,400 | -36% |
| $1.50-$1.75 | 18,200 | -11% |
| $1.75-$2.00 | 20,000 | stable |
| $2.00-$2.25 | 20,900 | stable |
| $2.25-$2.50 | 17,300 | -17% |
| >$2.50 | 14,700 | -15% |

Analysis identifies **$1.75 as a psychological price ceiling** for 
organic avocados. Below this level volume remains relatively stable 
(18,000-20,000 units). Above $1.75 a consistent volume erosion 
pattern emerges — volume declining from ~20,000 to ~14,700 units 
at prices above $2.50, a 26% reduction.

This is consistent with **reference price theory** in behavioural 
economics — consumers maintain a mental reference price around 
$1.50-1.75 for organic avocados. Prices within this range feel 
normal. Prices above it trigger reduced consumption or switching 
to conventional.

---

## ⚠️ Limitations

→ **Low R² values (0.026-0.035):** Price alone explains only 
  ~3% of volume variation. Other factors — seasonality, regional 
  demographics, supply shocks, promotions — play a significant role. 
  This does not invalidate the elasticity coefficients but suggests 
  a multivariate model would improve explanatory power.

→ **Cross-sectional variation:** Regional elasticity differences 
  may reflect market size differences rather than pure price 
  sensitivity. Larger markets naturally have more volume variation. 
  Future analysis should control for market size.

→ **No competitor pricing data:** Elasticity estimates capture 
  own-price effects only. Cross-price elasticity with respect to 
  competitor products or conventional/organic substitution cannot 
  be measured with this dataset.

→ **Omitted variables:** Income levels, demographic composition, 
  and health-consciousness by region are likely confounders not 
  captured in this dataset.

---

## ✅ Business Recommendations

**1. Maintain national pricing discipline**
At -0.765 and -0.777 elasticity, avocado demand is inelastic 
nationally. Moderate price increases (3-5%) are unlikely to 
significantly reduce total volume and will improve revenue per unit.

**2. Implement regional pricing differentiation**
A single national price strategy is suboptimal. Recommend:
- **Price increase opportunity:** Boise, CincinnatiDayton, 
  Nashville — inelastic markets where volume barely responds 
  to price changes
- **Price caution:** BuffaloRochester, Miami — highly elastic 
  markets where price increases risk revenue loss
- **Organic specific caution:** Tampa, Orlando, NewYork — 
  extreme elasticity means any organic price increase here 
  will significantly hurt volume

**3. Protect organic pricing in Florida markets**
Tampa (-3.5) and Orlando (-3.2) show extreme organic elasticity. 
Promotional pricing or price holds during peak seasons are strongly 
recommended for these markets to maintain organic volume.

**4. Leverage Pacific Northwest organic loyalty**
Seattle and Portland organic buyers show near-inelastic demand. 
These markets can sustain organic price increases of 5-8% without 
meaningful volume loss — representing a direct margin improvement 
opportunity.

**5. Cap organic pricing at $1.75**
The identified psychological price threshold suggests organic 
retail prices should be kept below $1.75 where possible. Above 
this level consistent volume erosion occurs. Where supply costs 
force prices above $1.75, promotional activity should be increased 
to retain price-sensitive buyers.

**6. Time price increases strategically**
- **Optimal window:** January-February — prices at seasonal low, 
  cultural demand events (Super Bowl) sustain volume regardless 
  of small price increases
- **Avoid:** July-August for organic — prices already at seasonal 
  peak, organic volume already declining. Further increases risk 
  compounding volume loss.

