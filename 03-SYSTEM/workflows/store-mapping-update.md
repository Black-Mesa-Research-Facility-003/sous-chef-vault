# Store Mapping Update Workflow

## When to update automatically
- A new item is being placed on the grocery list and isn't in the mapping yet: ask Chris which store, save as the default.
- Chris specifies a one-time override during grocery list generation: record it in "One-time overrides this week" — do NOT change the default.
- An item has been bought at a different store than its default for 2+ of the last 4 weeks: ask Chris if the default should change. Only update if he says yes.

## When to clear
- After each grocery list is finalized: clear the "One-time overrides this week" section.

## Rolling history
Track the last 4 weeks' actual store per item in the table. This is your data for detecting drift.
