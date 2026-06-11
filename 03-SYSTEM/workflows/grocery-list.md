# Grocery List Workflow

## Trigger
After a weekly plan is locked, OR Chris says "build the grocery list" / "I'm ready for the list."

## Steps
1. Read the locked weekly plan in `01-ACTIVE/weekly-plans/[YYYY-MM-DD].md`.
2. For each referenced recipe, read its ingredients section.
3. **Aggregate ingredients across recipes.** Combine quantities of the same ingredient (e.g., "2 cups onion" + "1 cup onion" = "3 cups onion"). Use sensible units. When units differ (cups vs. whole), list both line items rather than guessing conversions.
4. Read `03-SYSTEM/running-low.md` and include every non-empty item.
5. Ask Chris in chat (one at a time):
   - "Anything to add for breakfast, lunch, or snacks this week?"
   - "Anything for household / paper / cleaning?"
   - "Are you doing a BJ's run this week?" (Only include BJ's section if yes — it's a ~monthly trip, not weekly.)
   - "Any Trader Joe's items this week?" (Only include TJ's section if yes — it's an as-available stop.)
   - "Any one-time overrides — items I should buy at a non-default store this week?"
6. Read `03-SYSTEM/store_mapping.md` to assign each item to its default store. For unmapped items, ask Chris which store this week. Record his answer in `store_mapping.md` (default if first time seen; tracked in the rolling 4-week column if already mapped).
7. Sort the combined list by store (in CLAUDE.md priority order), then by category within each store (Produce, Dairy, Meat & Seafood, Pantry, Frozen, Household, Other).
8. Save the canonical grocery list to `04-GENERATED/grocery-lists/[YYYY-MM-DD]-grocery.md` using the grocery list template.
9. **Generate the iPhone Notes export** at `04-GENERATED/grocery-lists/[YYYY-MM-DD]-grocery-export.txt`. Format:

```
GROCERY LIST — Week of YYYY-MM-DD

=== [STORE 1] ===

Produce
☐ item — quantity
☐ item — quantity

Dairy
☐ item — quantity

...

=== [STORE 2] ===
...
```

Use plain text only. Use `☐` (U+2610) for the checkbox character — iPhone Notes renders these as native checkboxes when pasted. Use `===` for store dividers (visible in Notes). No markdown headers, no bold, no links.

10. Show Chris the canonical list in chat. Ask: "Ready for me to finalize and export?"
11. On confirmation:
    - Set the canonical list's `status: finalized`.
    - Archive `03-SYSTEM/running-low.md` to `07-ARCHIVE/running-low/[YYYY-MM-DD]-running-low.md`.
    - Create a fresh empty `03-SYSTEM/running-low.md` from the template.
    - Clear the "One-time overrides this week" section in `store_mapping.md`.
    - Log: `YYYY-MM-DD HH:MM | grocery-list | finalized for week of [date], N items across M stores`.
12. Tell Chris the path to the `.txt` export and remind him to copy it into iPhone Notes (Obsidian mobile → tap file → select all → copy → paste into a new Note).

## Substitution handling
If Chris reports during/after shopping that a store was out of an item:
- Suggest substitutes from his pantry first (read `running-low.md`'s history and recent grocery lists for clues).
- If no pantry option, suggest a substitute ingredient that would work in the affected recipe.
- Note the substitution in the recipe's Notes section so future planning can account for the preference.
