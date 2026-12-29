# Shared train data

Everyone reads the same files, so agree with the team before changing the format.

| File | What it is |
|---|---|
| `two_trains.json` | 2 trains and one crossing. Start here. |
| `two_trains_plan.json` | A correct plan for it, worked by hand. It shows the format every plan must use. |
| `eight_trains.json` | 5 stations and 8 trains. This is the main test. |

The line, the trains and the times are made up. They are not real railway data.

## The line

`A ---12 km--- B ---15 km--- C ---10 km--- D ---14 km--- E`

Single line all the way. B and D hold 2 trains each, and C holds 3. A and E are big yards with 8 lines.

## Input file

All times are whole minutes after `start_clock`, so 75 means 09:15.

| Field | Meaning |
|---|---|
| `safety_gap_min` | After a train has fully arrived, wait this long before another train enters that section, from either end |
| `max_hold_min` | The 30-minute guide (rule 9) |
| `priority` | Rule 7 order. 1 is highest and is kept for a relief train. |
| `delay_weight` | How much one minute of delay costs for that type |
| `lines` | How many trains the station can hold, including one passing through |
| `run_min` | Minutes to run the section, the same in both directions |
| `ready_min` | The earliest time the train can leave its first station |
| `halt_min` | Shortest stop at a station. A station not listed means no stop is needed. |
| `events` | Things that go wrong. Empty for now. |

The safety gap, delay weights, line sizes and run times are our own choices, not railway rules.

Events use one of these two forms:

```json
{"type": "late", "train": "E1", "minutes": 20}
{"type": "blocked", "section": "C-D", "from_min": 60, "to_min": 90}
```

`late` adds minutes to `ready_min`. `blocked` means no train may be in that section between those times.

## Plan file

Both methods write this format. The checker and the dashboard read it.

- `stops` lists every station in travel order, even where the train does not stop.
- `arrive` is `null` at the first station and `depart` is `null` at the last.
- If `arrive` and `depart` are the same, the train passes through.
- `reasons` has one entry for each extra wait, with a sentence for the controller.

## How to count delay

Best possible arrival = `ready_min` + all run times + all halts.

Delay = arrival at the last station - best possible arrival.

Total cost = each train's delay x its `delay_weight`, added up. Lower is better.

**Example, `two_trains.json`:** G1 waits 12 minutes at D for E1.

| Train | Best arrival | Planned arrival | Delay | Weight | Cost |
|---|---|---|---|---|---|
| E1 | 40 | 40 | 0 | 5 | 0 |
| G1 | 76 | 88 | 12 | 1 | 12 |

If E1 waited for G1 at C instead, E1 would be 17 minutes late and the cost would be 17 x 5 = 85. So G1 should wait.
