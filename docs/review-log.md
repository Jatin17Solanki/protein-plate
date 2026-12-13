# Review log — flagged recipes

Decisions Jatin makes about flagged recipes (`flags[]` in `data/recipes/*.json`), newest last. One line per decision: date · recipe (or rule) · decision · data change. Track B applies each one and runs `scripts/data/check.ts`. Raw caption text never goes here (it lives in the private repo).

Flag codes: `no_macros` · `macros_basis_unclear` · `missing_details` · `no_main_protein` · `source_conflict` · `other` (see `prompts/add-recipes.md` §4).

## Bulk rules

- 2026-10-20 · rule · new main protein value `other` for recipes that aren't really high-protein / have no significant protein source (Jatin) · schema enum + data; the filter chip and tile colour are Track A's
- 2026-10-20 · rule · when the 35 % rule finds no main protein, Jatin's choice is kept (check.ts) · `no_main_protein` clears once one is set

- 2026-10-20 · rule · posts with no written recipe are `video_only: true` (no transcribing, off the review list). They **stay in the main catalog** with a "video only" icon so they aren't lost; notes still work; no macros is accepted (Jatin). App badge = Track A
- 2026-10-20 · rule · a caption with ingredients but no method gets the single step "No written method — watch the video for the steps."; missing amounts are kept as is with a "watch the video" note

- 2026-10-20 · rule · sauces, dips and marinades need no macros (Jatin)
- 2026-10-20 · rule · estimates only where Jatin asks, in `estimated_macros`; shown only on the recipe page with a warning, never on home cards or in sorting — portion and whole-recipe numbers can mislead meal planning (Jatin). Display = Track A
- 2026-10-20 · rule · "keep blank" = `accepted_flags: ["no_macros"]` (off the review list)

## Per recipe

- 2026-10-20 · bread-pakoda-sandwich, paneer-chole-salad-bowl, ragda-patty-chaat, soya-pulav · creator's numbers are "per serving"/"per sandwich", so they are per-portion figures even without a serving count (fix by Claude, not a Jatin decision) · `per_portion` filled; `macros_basis_unclear` cleared
- 2026-10-20 · galouti-kebab-bowl · source_conflict (Soya: 'dry soya chunks' in the ingredient list, 'soya granules' in the method.) → Jatin: use dry soya chunks · note added to assumptions; flag removed
- 2026-10-20 · high-protein-pasta · source_conflict (Whole wheat flour: ½ tbsp in the ingredient list, 1 tsp in the method.) → Jatin: use 1 tsp whole wheat flour · note added to assumptions; flag removed
- 2026-10-20 · moong-bhajiya · source_conflict (Soaking time: 3 hours in the ingredient list, 1 hour in the method.) → Jatin: soak 1 to 3 hours · note added to assumptions; flag removed
- 2026-10-20 · protein-upma · source_conflict (Water: 150 ml in the ingredient list, 200 ml in the method.) → Jatin: use 150 ml water · note added to assumptions; flag removed
- 2026-10-20 · soya-poha · source_conflict (Soya granules: 30 g in the ingredient list, 25 g in the method.) → Jatin: use 25 g soya granules · note added to assumptions; flag removed
- 2026-10-20 · chickpea-pea-taco · no_main_protein → Jatin: pulses · main_proteins set; flag removed
- 2026-10-20 · cucumber-sushi-boats · no_main_protein → Jatin: pulses · main_proteins set; flag removed
- 2026-10-20 · protein-upma · no_main_protein → Jatin: tofu · main_proteins set; flag removed
- 2026-10-20 · besan-toast-breakfast-sandwich · no_main_protein → Jatin: paneer · main_proteins set; flag removed
- 2026-10-20 · chocolate-pudding · no_main_protein → Jatin: other · main_proteins set; flag removed
- 2026-10-20 · watermelon-sorbet · no_main_protein → Jatin: other · main_proteins set; flag removed
- 2026-10-20 · idli-shakshuka · no_main_protein → Jatin: other · main_proteins set; flag removed
- 2026-10-20 · avocado-burrata-toast · removed from the catalog (Jatin: the post only links to a website) · file deleted
- 2026-10-20 · batch-1 #79/#80 (sauces section) · the batch file had only links; titles were swapped. Jatin supplied both captions (private repo `batches/2026-10-20-jatin-captions.txt`) · `C8bV56bo7yT` → new **chipotle-paneer-dip-sandwich**; `DIk-CWWtQI1` → **chipotle-sauce** (was the `sauce` placeholder, now removed); both complete, flagged `no_macros`
- 2026-10-20 · chana-soya-galouti-kebab · missing_details (link only) → Jatin: video only; main protein soya · `video_only: true`; flags cleared
- 2026-10-20 · chickpea-salad · missing_details (link only) → Jatin: video only; main protein pulses; salad_bowl · `video_only: true`; flags cleared
- 2026-10-20 · lasooni-dhaniya-paneer · missing_details (link only) → Jatin: video only; main protein paneer; curry_sabzi; meals lunch, dinner · `video_only: true`; flags cleared
- 2026-10-20 · five-paneer-marinations · missing_details (link only) → Jatin: video only; main protein paneer · `video_only: true`; flags cleared
- 2026-10-20 · protein-kebab-air-fryer · missing_details (link only) → Jatin: video only · `video_only: true`; flags cleared
- 2026-10-20 · soya-chana-dal-tikki · missing_details (link only) → Jatin: video only; main protein soya · `video_only: true`; flags cleared
- 2026-10-20 · bread-pakoda-sandwich · missing_details (no method) → Jatin: method says 'watch the video' · steps = standard video step; status complete; missing cleared
- 2026-10-20 · tofu-paratha · missing_details (no method) → Jatin: method says 'watch the video' · steps = standard video step; status complete; missing cleared
- 2026-10-20 · hara-bhara-kebab · missing_details (no method) → Jatin: method says 'watch the video' · steps = standard video step; status complete; missing cleared
- 2026-10-20 · soya-tikki · missing_details (no method) → Jatin: method says 'watch the video' · steps = standard video step; status complete; missing cleared
- 2026-10-20 · chipotle-paneer-sandwich · missing_details (no method) → Jatin: method says 'watch the video' · steps = standard video step; status complete; missing cleared
- 2026-10-20 · green-moong-spinach-chilla · missing_details (one amount) → Jatin: fine as is · note added; missing cleared
- 2026-10-20 · soya-pea-kebab · missing_details (one amount) → Jatin: fine as is · note added; missing cleared
- 2026-10-20 · tempeh-pav-bhaji · missing_details (one amount) → Jatin: fine as is · note added; missing cleared
- 2026-10-20 · paneer-marinades · link only → Jatin supplied the recipe from the post's comments (private repo `batches/2026-10-20-jatin-captions-2.txt`) · now complete: 3 marinades, method = 'watch the video'; flagged no_macros
- 2026-10-20 · protein-kebab-air-fryer · Jatin confirms: video only · main protein still open
- 2026-10-20 · protein-kebab-air-fryer · no_main_protein (video only) → Jatin: soya · main_proteins = soya; flag cleared
- 2026-10-20 · breakfast-pizza-toast · no_macros → Jatin, from the video: 40 g protein, 447 kcal for 2 toasties · stated_macros set
- 2026-10-20 · peri-peri-chickpea-wrap · no_macros → Jatin, from the video: 24 g protein, 480 kcal per serve · stated_macros set
- 2026-10-20 · silken-tofu-veggie-pancakes · no_macros → Jatin, from the video: 23 g protein, 470 kcal · stated_macros set
- 2026-10-20 · tempeh-pav-bhaji · no_macros → Jatin, from the video: 45 g protein for the entire dish · stated_macros set
- 2026-10-20 · chipotle-paneer-dip-sandwich · no_macros → Jatin: keep blank · accepted_flags = no_macros
- 2026-10-20 · chipotle-paneer-sandwich · no_macros → Jatin: keep blank · accepted_flags = no_macros
- 2026-10-20 · idli-shakshuka · no_macros → Jatin: keep blank · accepted_flags = no_macros
- 2026-10-20 · paneer-dumpling-sticks · no_macros → Jatin: keep blank · accepted_flags = no_macros
- 2026-10-20 · shaam-savera · no_macros → Jatin: keep blank · accepted_flags = no_macros
- 2026-10-20 · vegetable-moonglet · no_macros → Jatin: keep blank · accepted_flags = no_macros
- 2026-10-20 · watermelon-sorbet · no_macros → Jatin: keep blank · accepted_flags = no_macros
- 2026-10-20 · chipotle-sauce, paneer-marinades · no_macros → Jatin: sauces/marinades need no macros · rule in check.ts (sauce_dip recipes never get no_macros)
- 2026-10-20 · hidden-veggie-paneer-steak · no_macros → Jatin: rough estimate from the ingredients · estimated_macros = 32 g protein, 340 kcal (per portion (makes 1)); recipe page only, with a warning
- 2026-10-20 · rajma-tacos · no_macros → Jatin: rough estimate from the ingredients · estimated_macros = 53 g protein, 1260 kcal (whole recipe (4 tacos)); recipe page only, with a warning

### Round 2 · macros_basis_unclear (32), 2026-10-20
- 2026-10-20 · 28 recipes · macros_basis_unclear → Jatin: the recipe is one portion · servings = 1, basis "… — one portion (Jatin)", per_portion = creator's numbers; flag cleared · balanced-breakfast-bowl, besan-toast-breakfast-sandwich, breakfast-pizza-toast, chickpea-pea-taco, cucumber-sushi-boats, dahi-tadka-sandwich, galouti-kebab-bowl, hara-bhara-kebab, healthy-nachos, makhana-bhel-puri, moong-dal-kosambari, moong-dal-veg-pizza, palak-papdi-chaat, paneer-burger-salad, paneer-chickpea-herb-rice, peri-peri-paneer-sandwich, rajasthani-malai-pyaaz, rajma-paneer-salad-bowl, rajma-tofu-taco, silken-tofu-veggie-pancakes, soya-corn-cheese-kebab, soya-pea-kebab, soya-tikka-masala, soya-tikka-salad, soya-tikki, soyabean-toast, tiramisu-overnight-oats, veg-omelette
- 2026-10-20 · methi-matar-malai · macros_basis_unclear → Jatin: macros are per serving; the ingredients make 2 · servings = 2, basis "per serving"; flag cleared
- 2026-10-20 · mint-cheese-spread · macros_basis_unclear → Jatin: a spread, ignore the macros · accepted_flags = macros_basis_unclear; numbers stay in stated_macros (recipe page, "whole spread"), not on home cards
- 2026-10-20 · protein-spaghetti · macros_basis_unclear → Jatin: macros are for the entire dish; ignore the "2 servings" hint · accepted_flags = macros_basis_unclear; servings stays null; recipe page only
- 2026-10-20 · tempeh-pav-bhaji · macros_basis_unclear → Jatin: macros are for the full dish, not 1 portion; not for the home page · accepted_flags = macros_basis_unclear; recipe page only
- Result: 0 flagged recipes. Whole-dish creator numbers (3 recipes) belong on the recipe page only; asked Track A to keep them off home cards and sorting.

## Batch 2 (B3, 2026-10-21)

- 2026-10-21 · rule · categories from Jatin's notes: condiment → sauce_dip, no meal; drink → noted meal or snack; coolers/staple drinks → no meal, main protein `other`; dessert → dessert tag (+ snack if no meal) (Jatin) · applied while converting
- 2026-10-21 · rule · reposts: keep the newer post only (Jatin) · 25 older posts not added
- 2026-10-21 · 34 existing recipes · creator null → `fit.khurana` (her posts in batch 2) (Jatin) · `source.creator` + `creator_url`
- 2026-10-21 · batch 2 flags open for B6 round 3: 135 `macros_basis_unclear`, 99 `no_main_protein`, 60 `no_macros`, 2 `missing_details` (229 of the 285 new recipes flagged; batch 1 still 0)
- 2026-10-21 · rule · fit.khurana / ral.livezy recipes are one portion unless the caption says otherwise (Jatin) · 118 recipes `servings: 1`; 17 kept whole-recipe with `accepted_flags: ["macros_basis_unclear"]` (6 serve several, 11 batch items: see DECISIONS) · `macros_basis_unclear` now 0
- 2026-10-21 · rule · no names in shown data (Jatin) · bases read "… — one portion"; assumptions say "The recipe makes one portion." / "Main protein set by hand."
- 2026-10-21 · butter-garlic-veggies-tofu, paneer-tadka-masala · missing_details → Jatin: remove · recipes deleted
- 2026-10-21 · rule · accompaniments are archived, not deleted (Jatin) · `archived: {reason}`; off the review list
- 2026-10-21 · 39 no_macros recipes (9 drinks/coolers, 17 sweets & snacks, 11 breakfast bowls & oats, 2 staple paneer preps) → archived · 20 no_macros meals → keep blank (`accepted_flags: ["no_macros"]`), Jatin gives feedback when he cooks one
- 2026-10-21 · 29 sweets (no_main_protein) → archived sweet_snack; 3 sweets get the dessert tag · 4 chutneys → archived sauce_dip; jam, chocolate PB, cream cheese, kimchi → archived condiment (sauce_dip tag removed) (Jatin)
- 2026-10-21 · 18 yogurt/oat breakfast bowls → main protein `other`; 2 → soya, 3 → pulses (Jatin) · flag cleared. 17 savoury recipes still `no_main_protein`, waiting on Jatin
- 2026-10-21 · 17 savoury no_main_protein recipes → archived `low_protein` (Jatin) · **0 recipes flagged**
- 2026-10-21 · duplicates (Jatin) · deleted tiramisu-chia-overnight-oats, tiramisu-skyr-overnight-oats, tiramisu-protein-overnight-oats, apple-oats-crumble-yogurt, mango-paneer-cheesecake-bowl, tofu-guacamole-toast, quinoa-light-tofu-coconut-curry, kosambari-moong-podi-salad, soya-stuffed-paratha-raita, quinoa-moong-masoor-khichdi; korean-tofu-wrap + tofu-rice-paper-rolls → dish_group tofu-rice-paper-roll. Future batches: skip these posts

## Recipe inbox (automated)

- 2026-11-02 · inbox batch B001 · 9 added, 8 flagged, 5 possible duplicates (chikkar-chole already in the catalog, not re-added)
- 2026-11-10 · inbox batch B002 · 5 added, 5 flagged, 2 possible duplicates
- 2026-11-14 · inbox batch B003 · 15 added, 11 flagged, 7 possible duplicates
- 2026-11-19 · inbox batch B004 · 15 added, 10 flagged, 11 possible duplicates (likely real: high-protein-marry-me-tofu ↔ marry-me-tofu, soya-peas-cutlets ↔ soya-peas-kebabs-beet-dip)
- 2026-11-28 · inbox batch B005 · 14 added, 13 flagged, 5 possible duplicates (peri-peri-paneer-popcorn already in the catalog, not re-added)
- 2026-12-13 · inbox batch B006 · 15 added, 12 flagged, 26 possible duplicates (likely real: high-protein-creamy-paneer-sandwich ↔ creamy-paneer-sandwich, same @foodiesroof recipe reposted)
