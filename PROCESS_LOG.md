# Process Log — "Just the Recipe"

**Thread:** [r/Cooking — "Why the fuck is every recipe site an ad ridden…"](https://www.reddit.com/r/Cooking/comments/awyzh0/why_the_fuck_is_every_recipe_site_an_ad_ridden/)
**Deliverable:** `just-the-recipe.html` — single self-contained file, no build step, no dependencies. Open it in any browser.

## The complaint → the features

| Pain point from the thread | Feature |
|---|---|
| Ads, pop-ups, autoplay video | Zero ads, zero trackers, one static file |
| 2,000-word life story before the recipe | URL stripper: paste any recipe link, get only ingredients + steps |
| Endless scrolling to find the recipe | Recipe search (TheMealDB) rendered as clean cards |
| No good way to keep recipes you like | Recipe box: save, copy-as-text, download .txt, print, export/import JSON |

## How AI was actually used (the honest version)

1. **Grounding first, code second.** Direct Reddit fetching was blocked in the AI's environment, so instead of guessing, it pulled the thread's pain points from search coverage of the same complaint (it's a famous thread). Every feature maps to a specific complaint — not to what was fun to build.

2. **The key insight AI surfaced:** you don't need to "scrape" recipe sites at all. Almost every recipe site embeds a structured `schema.org/Recipe` JSON-LD block *for Google's rich results*. The ad-ridden page and the clean recipe data coexist on the same URL — the sites already publish machine-readable recipes; browsers just don't show them. The stripper mines that block instead of parsing messy HTML.

3. **Test-first, not vibes-first.** Before any UI existed, the AI wrote the extraction core as a standalone module and ran it in Node against 5 fixture styles it knew from real sites: plain string steps (old sites), `@graph` + `HowToStep` (WordPress/Yoast — most food blogs), nested `HowToSection` (AllRecipes/NYT style), single-string instructions, and pages with no recipe. 15/15 assertions passed before a line of UI was written.

4. **Probed the API before wiring it.** Hit TheMealDB live to confirm the real response shape (`strIngredient1..20` / `strMeasure1..20` pairs, `\r\n`-separated instructions with inconsistent "STEP 1:" prefixes) — the mapping code handles what the API actually returns, not what docs imply.

5. **Verified the assembled app headlessly.** Extracted the inline `<script>` from the finished HTML, syntax-checked it, then ran it in Node with shimmed `document`/`localStorage` and exercised the full loop: extract → render → save → dedupe → export-as-text. One test failure occurred — it turned out to be a test-harness scoping artifact, not an app bug, and the fix was to drive state through the app's own code path (a more realistic test anyway).

### Where it pushed back / changed direction
- **Couldn't fetch Reddit directly** → pivoted to search-snippet grounding rather than stalling or inventing quotes.
- **Couldn't fully verify the CORS proxies from the sandbox** (the AI's fetcher renders pages differently than a real browser). Rather than claim it works, it shipped a two-proxy fallback (`allorigins` → `corsproxy.io`) with honest error messages, and flagged the one manual test needed: paste a real URL in your browser.
- **Rejected scraping page HTML** for the stripper in favor of JSON-LD — less code, works across thousands of sites, and degrades gracefully (clear "no structured recipe found" message instead of garbage output).

### What surprised
The extraction problem is 90% solved by the sites themselves — SEO incentives force them to publish clean data. The same incentive that creates the life-story bloat (ad revenue per scroll) also guarantees the cure (structured data for Google ranking).

## Pulling in data programmatically over time

- **Now:** each search/strip is a live fetch; saved recipes persist in `localStorage`, portable via JSON export/import.
- **Next step:** a tiny serverless function (Cloudflare Worker / Lambda) as a first-party fetch proxy — kills the third-party proxy dependency, adds caching, and can normalize sites that gate JSON-LD.
- **Over time:** a scheduled job that re-fetches saved recipes' source URLs weekly — detect edits/dead links, archive a permanent copy. Add Spoonacular or Edamam APIs for nutrition data and much deeper search. Monitor r/Cooking via Reddit's API for recurring complaints to drive the roadmap the same way this build started.

## With more resources/tools

- **Accounts:** sync recipe boxes across devices (the #1 limitation of `localStorage`).
- **LLM fallback extractor:** when a site has no JSON-LD, pass the page text to a small model to extract ingredients/steps — covers the long tail the deterministic parser can't.
- **Unit scaling & conversions:** "make this for 2 instead of 6," metric/imperial toggle — parse quantities from ingredient strings.
- **Browser extension:** one-click "strip this page" instead of copy/pasting URLs.
- **Grocery-list mode:** merge checked ingredients across saved recipes into one shopping list.

## 5-minute Loom outline

1. **(0:00–0:45) The thread.** Show the Reddit rant. "Everyone knows this pain — I wanted the fix to map 1:1 to the complaints, so the first thing I did with AI was extract the pain points, not write code."
2. **(0:45–1:45) The insight.** Show a real recipe page's source with the JSON-LD block. "AI's key contribution wasn't code — it was knowing recipe sites already publish clean structured data for Google. That reframed 'build a scraper' into 'mine a standard.'"
3. **(1:45–3:00) The process.** Show the fixture tests running (15/15), the live API probe, the headless verification of the final file. "I had AI test the parser before building any UI, and when a test failed, we diagnosed it as a harness bug — the discipline was not trusting green *or* red blindly."
4. **(3:00–4:15) Demo.** Search "chicken" → open a clean card → paste a real ad-ridden URL → strip it → save → export .txt → print view.
5. **(4:15–5:00) Beyond.** Data-over-time plan (serverless proxy, re-fetch jobs, Reddit API for roadmap) and what more with resources (LLM fallback extractor, extension, scaling servings).

## Verify before recording

- Open `just-the-recipe.html`, search "chicken" — cards should appear.
- Paste 2–3 real recipe URLs (try Budget Bytes, AllRecipes, Sally's Baking Addiction) into the stripper. If a proxy is being flaky that day, that's the serverless-proxy talking point in part 5.
- Save a recipe, refresh the page, confirm it persists.
