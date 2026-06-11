# Weekly Meal Plan Workflow

## Trigger
Chris says "let's plan the week," "plan meals for [date]," or drops `PLAN-week-of-YYYY-MM-DD.md` in `05-QUEUE/`.

## Steps
1. Determine the Monday date of the week being planned.
2. **Sweep `00-CAPTURE/`** for anything relevant (cravings noted during the week, recipes Chris said he wanted to try). Include relevant items in your context. Move processed captures to `07-ARCHIVE/`.
3. Ask Chris (one question at a time, briefly):
   - How many dinners do you want to plan this week? (2/3/4/5/6/7)
   - What's going on this week — busy nights, takeout nights, anything I should know?
   - Any specific recipes you already want to use, or themes you want? (Otherwise I'll only propose if asked.)
4. If Chris asks for suggestions: query the recipe library, prioritizing recipes whose `last_cooked` is older than 4 weeks (or `null`), filtered by `weeknight_friendly` for tight nights. Surface 5–8 candidates with: title, last cooked, total time, main protein. Let Chris pick.
5. Build a draft plan in `01-ACTIVE/weekly-plans/[YYYY-MM-DD].md` using the weekly plan template. Status: `draft`.
6. Show the plan to Chris in chat. Get confirmation or revisions.
7. When Chris locks the plan:
   - Set `status: locked` in the plan file.
   - For each chosen recipe, update its frontmatter:
     - `last_cooked: [Monday date]`
     - Append `[Monday date]` to `cook_history`.
   - Log each update: `YYYY-MM-DD HH:MM | recipe-update | last_cooked stamped on [slug]`.
8. Ask Chris: "Want me to build the grocery list now, or hold off?" If yes, trigger the grocery-list workflow.

## Notes
- Do not push back on rut concerns or variety. Chris and his wife direct the plan.
- The `last_cooked` stamp is set even if Chris ends up not cooking that meal. Chris accepts this tradeoff. If he tells you "we didn't actually make X this week," remove the most recent date from that recipe's `cook_history` and recompute `last_cooked` to the previous date.
