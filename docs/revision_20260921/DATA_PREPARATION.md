# Data preparation

## Random instances

Customer and transfer coordinates are sampled without replacement from the integer
grid [0,100]², excluding the depot (0,0). Travel times equal Euclidean distance.
Stage durations are independent normal draws with standard deviation 0.1 times
the nominal mean, rounded to integers with a minimum of one. Instance JSON files
retain the exact settings. Each comparison's inventory defines its input cohort;
matching display labels across studies do not imply matching data.

## Amazon/Ng scenarios

1. Use all 13 routes in Amazon's official model-application example. Each source
   Station is the common departure/return depot. Select nested customer subsets
   of 5, 10, 25, 50 and 99 Dropoff stops from a fixed ordering, one synthetic AM order
   per stop. These subsets are not the original full delivery tours.
2. Copy the directed travel matrix and divide seconds by 60. Anonymized coordinates
   are for display only. Original package counts, capacity, time windows, service
   times and visit sequences are not imposed.
3. Choose ceil(n/5) candidate transfer locations among selected customer stops.
   Greedy additions minimize the sum, over customers, of travel time to the nearest
   candidate; then the best strictly improving one-for-one swap is repeated until
   no swap improves the sum. Only this selection criterion uses (t_ij+t_ji)/2.
   Routing retains the original directed costs. A transfer node and its colocated
   customer are distinct nodes with zero travel between them. Actual customer-to-
   transfer assignments are subsequently optimized, not fixed to the nearest node.
4. Pair each order's print and PVA-dissolution times from the same Ng Table 2
   condition. Print times are FlashPrint estimates; dissolution times are measured.
   Eight support settings are assigned cyclically at 30°C and 50°C, keeping each
   customer's setting and print time matched. At 40°C all orders use the center
   setting: 38-minute printing and 60-minute dissolution.
5. Size each fleet by ceil(maximum stage workload across the three temperatures /
   600), with at least one vehicle. Keep fleets, customers, transfer candidates and
   travel times fixed across temperatures. The 600-minute reference is not a deadline.

| Customers | Candidate nodes | Main vehicles | Sub vehicles |
|---:|---:|---:|---:|
| 5 | 1 | 1 | 1 |
| 10 | 2 | 1 | 2 |
| 25 | 5 | 2 | 3 |
| 50 | 10 | 4 | 6 |
| 99 | 20 | 7 | 12 |

The 13 routes × 5 sizes × 3 temperatures give 195 scenarios. Candidate locations,
mobile processing and zero-duration handovers are model assumptions, not observed
Amazon transfer operations. The source protocol and numeric transcription are in
`data/amazon_ng_case/`; source attribution is in `docs/THIRD_PARTY_DATA.md`.

## Latest processing-time comparison

`AMAZON_PROCESSING_PAIRS.csv` reports 65 matched route–size comparisons. Each input
uses ten LNS runs. Per-order sub-stage means are calculated from input durations;
percentage reductions are computed within a route–size pair, then averaged over
the 13 routes for each size. `AMAZON_PROCESSING_SUMMARY.csv` reproduces Table 6
and the 9.19–10.26% processing-time and 6.74–7.67% makespan reductions in the text.
