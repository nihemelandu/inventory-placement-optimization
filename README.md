# Inventory Placement Optimization

**Live dashboard: [inventory-placement-optimization.streamlit.app](https://inventory-placement-optimization.streamlit.app)**

> How much stock should each location hold before a seasonal sale, and which location should fulfill each order, when demand is uncertain and nothing can be restocked mid-sale?

## The problem

A regional manager must determine how to allocate inventory across multiple locations before a fixed-length seasonal sale, when demand at each location is uncertain and replenishment is not possible. The manager must also develop a fulfillment policy to determine which location should serve each customer's demand, allowing inventory to be shared across locations when appropriate. The objective is to minimize the expected total cost of leftover inventory, unmet demand, and transportation while balancing the risks of overstocking and stockouts.

The three costs are:

- **Leftover inventory:** stock left over at the end of the sale.
- **Unmet demand:** customers who cannot be served.
- **Transportation:** shipping from a location farther from the customer.

The obvious approach is to let each location stock for its own customers. That leaves some locations with surplus while others run out, even though a surplus unit could often serve a neighbouring region at a modest transportation cost. The question is how much of that sharing is worth doing, and how much stock to place where, before anyone knows what demand will be.

## Why it matters

- **Stock is committed before demand is seen.** A wrong placement cannot be fixed during the sale.
- **Errors are costly in both directions.** Too much stock is paid for and unsold; too little means lost sales.
- **Sharing stock is a trade-off, not a free win.** Extra transportation has to be weighed against the leftover inventory and shortage costs it avoids.

## Where this applies

The method suits any business that must commit stock to several locations before demand is known and can then ship between them. Examples are a retailer preparing a seasonal sale, an online retailer positioning stock across warehouses, or a relief organization pre-positioning supplies (this last case needs extra modelling, such as spoilage and capacity, that is not built here).

To run it on your own data you need four inputs:

1. **Demand history:** units demanded in each customer region for each past sales period.
2. **Leftover cost:** the cost of one unsold unit at the end of the sale.
3. **Unmet-demand cost:** the cost of one unit that could not be delivered.
4. **Transportation costs:** the cost of shipping one unit from each location to each customer region.

The output is the stock to place at each location, and the shipping plan that results for any demand outcome.

## Approach

A fulfillment policy is developed using a two-stage stochastic programming model, solved with sample average approximation (SAA). SAA replaces the unknown expected cost with an average over past demand observations, so no demand distribution has to be assumed.

1. **Stage 1** chooses the stock to hold at each location, before demand is known.
2. **Stage 2** decides which location ships to which customer region, once demand is known. Any location with stock can serve any region (virtual pooling).

The objective is the average total cost (leftover inventory + unmet demand + transportation) across the demand scenarios. The full definition is in [Mathematical formulation](#mathematical-formulation). The model is written in Python with Pyomo and solved with the open-source HiGHS solver.

**Baseline:** each location stocks only for its own customers, at the level that minimizes that location's own cost.

## Result

**Out of sample, pooling stock cuts cost per unit of demand from 9.45 to 5.34, a 43.5% saving over the independent-location baseline, and lands within 16% of the best cost achievable with perfect knowledge of demand (4.62).**

Success targets, set before the runs: at least 30% below the independent-location baseline out of sample, and within 20% of perfect information. Both are met.

### Out-of-sample and ablation results

"Out of sample" means the plan is scored on periods it was not fitted on.

| Plan | Cost per unit of demand (held-out periods) |
|---|---|
| Stochastic plan with pooling | 5.34 |
| Deterministic mean-demand plan with pooling | 6.71 |
| Independent locations (baseline) | 9.45 |
| Perfect information (lower bound) | 4.62 |

The deterministic row separates two effects the baseline mixes together: the value of pooling, and the value of modelling uncertainty. Of the 4.11 reduction from the baseline, pooling accounts for 2.74 and modelling uncertainty for the other 1.37.

### In-sample detail

These figures are **in-sample**: the plan was fitted on the same 30 past periods it is scored on, so they are optimistic. They are shown because they break the cost into its parts.

| | Model plan | Baseline |
|---|---|---|
| Cost per unit of demand | **4.98** | 8.87 |
| Total stock held (units) | 78 | 91 |
| Leftover inventory cost | 2.10 | 4.35 |
| Unmet demand cost | 1.10 | 3.62 |
| Transportation cost | 1.78 | 0.90 |

In sample, the plan is 43.9% below the baseline and within 9% of perfect information (4.57). It costs less because sharing stock cuts leftover inventory and unmet-demand costs by more than the extra transportation adds.

| Location | Stock to hold (model) | Stock to hold (baseline) |
|---|---|---|
| Location 1 | 20 | 29 |
| Location 2 | 28 | 30 |
| Location 3 | 30 | 32 |

## Mathematical formulation

This section defines the model that `src/` implements. It follows the formulation of Wang & Minner (2025) for virtual pooling, adapted to a single sale window with no replenishment.

### Notation

| Symbol | Type | Meaning |
|---|---|---|
| `i` = 1…N | index | Stocking location (N = 3) |
| `j` = 1…N | index | Customer region |
| `s` = 1…S | index | Demand scenario (one past sales period, or a cluster of them) |
| `d_js` ≥ 0 | data | Demand in region `j` under scenario `s` |
| `w_s` > 0 | data | Weight of scenario `s`; the weights sum to 1 |
| `h` | data | Cost of one unit of leftover inventory (1.00) |
| `p` | data | Cost of one unit of unmet demand (9.00) |
| `c_ij` ≥ 0 | data | Cost of shipping one unit from location `i` to region `j` (1.00 to 5.00) |
| `y_i` ≥ 0 | stage 1 decision | Stock placed at location `i` before the sale |
| `z_ijs` ≥ 0 | stage 2 decision | Units shipped from location `i` to region `j` under scenario `s` |

### Stage 2: fulfillment for one scenario

Given stock `y` and a demand scenario `d_s`, the cheapest fulfillment plan costs:

```
G(y, d_s) = min over z ≥ 0 of

      h · Σ_i ( y_i − Σ_j z_ij )        leftover inventory
    + p · Σ_j ( d_js − Σ_i z_ij )       unmet demand
    + Σ_i Σ_j c_ij · z_ij               transportation

subject to
    Σ_j z_ij ≤ y_i        for every location i
    Σ_i z_ij ≤ d_js       for every region j
```

A location cannot ship more than it holds, and a region cannot receive more than it demands. Any location may ship to any region (virtual pooling).

### Stage 1: placement

Stock is chosen to minimize the weighted average of the stage 2 cost across scenarios:

```
min over y ≥ 0 of   Σ_s  w_s · G(y, d_s)
```

This is sample average approximation (SAA). With all T = 24 training periods used as scenarios, `w_s` = 1/T for every `s`.

Because the stage 2 problem is solved per scenario, the whole model can be written as one linear program (LP) over `y` and all `z_ijs`:

```
min over y, z of   Σ_s  w_s · [ h · Σ_i ( y_i − Σ_j z_ijs )
                              + p · Σ_j ( d_js − Σ_i z_ijs )
                              + Σ_i Σ_j c_ij · z_ijs ]

subject to, for every scenario s:
    Σ_j z_ijs ≤ y_i       for every location i
    Σ_i z_ijs ≤ d_js      for every region j
    z_ijs ≥ 0
    y_i ≥ 0
```

It is solved with Pyomo and HiGHS.

### Scenario reduction

To keep solve time low on larger networks, the T training demand vectors are grouped into K clusters with k-means. Each cluster `C_k` becomes one scenario:

```
d_bar_k = (1 / |C_k|) · Σ_{t in C_k} d_t        mean demand of the cluster
w_k     = |C_k| / T                             share of periods in the cluster
```

The formulation above is unchanged. Only the scenarios and weights are replaced.

### Why shipping is always worthwhile here

Shipping one unit from location `i` to region `j` avoids a unit of unmet demand (`p`) and a unit of leftover inventory (`h`), and costs `c_ij`. Shipping is worthwhile whenever `c_ij < p + h`. With `p + h` = 10 and `c_ij` ≤ 5, it always is. A region is therefore left short only when total demand across the network exceeds total stock.

### Benchmarks

All benchmarks are scored on the same held-out periods as the model.

**Independent locations.** Location `i` serves only region `i` and chooses `y_i` to minimize its own expected cost on the training periods. The solution is an empirical quantile of that location's training demand. When shipping within a region is free (`c_ii` = 0), the quantile is at p / (p + h) = 0.9, which is the 90% service target.

**Deterministic mean-demand plan.** The same pooling model as above, but with a single scenario `d_bar`, the mean of the training demand vectors, with weight 1. This isolates the value of modelling demand uncertainty.

**Perfect information.** For each held-out period `t`, the stock and shipments are chosen knowing that period's demand:

```
min over y ≥ 0, z ≥ 0 of   cost(y, z; d_t)
```

The result is averaged over the held-out periods. It cannot be achieved in practice. It is a lower bound that shows how much cost remains because demand is uncertain.

### Evaluation

1. Fit the plan on the training periods to get `y*`.
2. Freeze `y*`. For each held-out period, solve only the stage 2 problem with that period's realized demand.
3. Report **cost per unit of demand**: total cost (leftover inventory + unmet demand + transportation) divided by total demand over the same periods.

Cost per unit of demand is the model's objective expressed per unit, so it measures performance on the same terms the model optimizes. The paper does not give an explicit formula for it. This is the definition used here.

## Assumptions

| Input | Value |
|---|---|
| Locations | 3 |
| Past sales periods used | 30 |
| Cost of one unit of leftover inventory (`h`) | 1.00 |
| Cost of one unit not delivered (`p`) | 9.00 (implies a 90% service target) |
| Cost to transport one unit (`c_ij`) | 1.00 to 5.00, by distance |

## Limits of these results

- The network is small (3 locations, 30 periods), so results show the mechanism, not how a full network would behave.
- The model only knows demand levels seen in past periods. A spike larger than anything in the history is not represented.
- Only demand is uncertain. Supply and lead-time uncertainty are not modelled.
- One product at a time, with no capacity limits at any location.
- The leftover and unmet-demand costs are modelling inputs, not booked costs, so results depend on how they are set.
- The baseline is a location-by-location policy, not an existing company policy.
- The held-out test scores 6 periods per split, and all 20 splits are drawn from the same 30-period history, so the splits overlap and are not independent. Read the spread across splits as indicative, not as a confidence interval.

## Next steps

- Fixed pooling (each region permanently assigned to one stocking location), to compare against virtual pooling. This needs binary assignment variables and makes the model a mixed-integer linear program.
- Multiple products with shared capacity limits.
- Supply and lead-time uncertainty.
- A full-size network with real facility locations.
- Demand drivers such as promotions.

## Repository

```
src/         Model code
data/        Input data
docs/        Design notes
dashboard/   Streamlit app, metrics.json, requirements.txt
```

## Run it

Python 3.11. Package versions are pinned in `requirements.txt`. A full run over all 20 splits takes under a minute.

```bash
pip install -r requirements.txt
python src/run_model.py --seed 0
streamlit run dashboard/app.py
```

Re-running the model rewrites `dashboard/metrics.json`. Commit it and the deployed dashboard refreshes from the repository.

## Where this departs from the paper

This project applies the paper's formulation to new data and extends it. The departures are:

- Public Olist data is used in place of the paper's RiRiShun Logistics data, so the paper's company-policy benchmark is not reproduced.
- A single sale window is solved with no replenishment, where the paper reapplies one fixed stock target across many periods.
- Only virtual pooling is implemented. Fixed pooling is not.
- Scenario reduction is added, following Abouelrous et al. (2022). The paper solves on every historical period.
- A deterministic mean-demand comparison is added. The paper does not include one.

## How the work is run

CRISP-DM (Cross-Industry Standard Process for Data Mining) in Agile sprints; backlog and milestones are tracked in GitHub Issues and Projects.

## Reference

Wang, Y., & Minner, S. (2025). Data-driven multi-location inventory placement in digital commerce. *Computers & Industrial Engineering*, 200, 110842.

Abouelrous, A., Gabor, A. F., & Zhang, Y. (2022). Optimizing the inventory and fulfillment of an omnichannel retailer: A stochastic approach with scenario clustering. *Computers & Industrial Engineering*, 173, 108723.
