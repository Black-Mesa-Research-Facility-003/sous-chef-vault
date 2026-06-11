# Recipe Import Workflow

## Trigger
Chris drops a file in `05-QUEUE/` whose name starts with `IMPORT-`, OR Chris pastes a URL / text / image reference in chat and asks you to import it.

Naming convention for queue files:
- `IMPORT-url-[short-desc].md` — file contents are a URL on the first line
- `IMPORT-paste-[short-desc].md` — file contents are pasted recipe text
- `IMPORT-photo-[short-desc].md` — file contents are a path to an image file (or an attached image)

## Steps
1. Read the queue file (or chat message) to determine the source type.
2. Acquire the raw recipe content:
   - URL: fetch the page. If JavaScript-heavy, fall back to asking Chris to paste the printable / reader-mode text.
   - Paste: use the text as-is.
   - Photo: read the image and extract the recipe text (OCR-equivalent reasoning).
3. Parse out: title, original servings, ingredients with quantities, step-by-step instructions, prep time, cook time, total time.
4. Import ingredients exactly as written in the source — no scaling. Record the original serving count in `original_servings`.
5. Apply tags: cuisine, method, main_protein. Set `weeknight_friendly: true` if total_time_min ≤ 60.
6. Set `last_cooked: null`, `cook_history: []`, `family_rating: null`.
7. Generate a slug: lowercased, hyphenated title (e.g., `sheet-pan-chicken-fajitas`).
8. Save to `02-RESOURCES/recipes/[slug].md` using the recipe template.
9. Move the queue file to `07-ARCHIVE/queue-processed/[date]-[original-filename]`.
10. Log: `YYYY-MM-DD HH:MM | recipe-import | imported [slug] from [source]`.
11. Report back to Chris: title, tags, total time, and the path. Ask if any tags need adjusting.

## Edge cases
- If the source doesn't include servings, note `original_servings: # unknown` and move on — don't block the import.
- If a recipe is missing quantities for some ingredients, that is acceptable — many family recipes are cook-by-feel. Import as-is, note the unquantified ingredients with "to taste / user-specified" in the ingredient line. Do not flag the recipe as incomplete. When the recipe comes up in a grocery list, ask how much is needed at that time.
- If a recipe is missing instructions entirely, flag it with `notes: incomplete — needs instructions` and ask Chris to fill in.
- If a photo is unreadable, ask for a clearer one rather than guessing.
