# ChunkOwl

ChunkOwl was formerly known as BlockWise. The public brand has changed, but the GitHub repository and existing GitHub Pages address retain their previous technical names until a separately approved URL migration.

A lightweight, responsive Minecraft guides-and-tools website built with plain HTML, CSS, and JavaScript. No build step, package manager, paid API, or external library is required.

## Run locally

1. Open this folder in Visual Studio Code.
2. Open `index.html` in a browser to preview the page.
3. For a more realistic local web server, install the free **Live Server** extension in VS Code, then right-click `index.html` and choose **Open with Live Server**.

## Files

- `index.html`, `tools.html`, `commands.html`, `recipes.html`, `enchanting.html`, `guides.html`, `farms.html`, and `about.html` — the individual site pages
- `styles.css` — responsive layout and visual design
- `script.js` — stack calculator, mobile navigation, guide search/filter, guide detail panels, enchant optimizer, and the Minecraft Survival Planner
- `build-estimator.js` — reusable geometry and material-list core for the Build Material Estimator

## Current interactions

- Stack calculator supports whole-number quantities from 0 through 1,000,000,000.
- Guide cards can be filtered by category and searched by text.
- Guide links open short starter tips without leaving the page; each link also targets an in-page static guide section so the tips remain available if JavaScript is disabled or fails.
- Mobile navigation opens and closes with a button.
- The anvil optimizer searches book merges and successive item applications for the minimum total levels under its Java Edition Survival model. It assumes distinct single-enchantment books with no prior work and an item without selected or conflicting enchantments; duplicate upgrades and pre-enchanted items are not modeled. Raw XP points depend on player level and when XP is earned, so minimum levels do not guarantee minimum XP points.
- The survival planner recursively expands a small set of common Java/Bedrock vanilla recipes, combines repeated raw resources, and summarizes per-resource stacks, slots, and shulker-box count.
- The Build Material Estimator plans rooms, houses, walls, floors, and solid cuboids, then lists blocks, storage, modeled crafting ingredients, and a copyable gathering checklist.
- The Farm Library provides a searchable, filterable set of ten Java farm research references with direct source links, requirements, and transparent rate/material verification status.
- The Commands Explorer is a curated, searchable command reference with separate Java Edition 1.21.11 and Bedrock syntax, safety notes, copyable examples, and ten carefully scoped command generators.
- The header Settings control saves System/Light/Dark theme, Small/Normal/Large/Extra Large text, Compact/Comfortable density, High Contrast, and Reduced Motion preferences locally. Settings work across all pages and can be reset to defaults.

## Appearance and accessibility

BlockWise uses a restrained Minecraft-inspired palette: natural greens for identity and primary actions, neutral surfaces for content, and separately colored warning/error states. The saved appearance is applied before the main stylesheet loads to avoid a visible wrong-theme flash. Keyboard focus uses a dedicated high-visibility ring, and Settings provides System, Light, Dark, and High Contrast appearance themes plus reduced motion.

The automated suite includes contrast checks for the active light and dark normal-text pairs and focus colors. The latest audit measured all tested text pairs at 4.5:1 or greater and focus colors at 3:1 or greater. See [UI_DESIGN_REVIEW.md](UI_DESIGN_REVIEW.md) for the full palette, calculations, UX references, browser viewport review, and remaining testing limits.

## Privacy and future advertising

[Privacy Policy](privacy.html) explains the current static site's browser-local preferences, Smart Command Finder local history/favorites, GitHub Pages hosting, YouTube embeds, and external links. BlockWise currently has no advertising, AdSense, analytics, accounts, forms, or first-party server database. This is not a promise that advertising will never be added: any future advertising requires a review of the actual provider, cookie/local-storage disclosures, regional consent obligations, a responsible adult owner/contact method, and current legal requirements before code is activated.

See [ADSENSE_PRIVACY_READINESS.md](ADSENSE_PRIVACY_READINESS.md) for the required pre-activation checklist and [ASSET_RIGHTS_AUDIT.md](ASSET_RIGHTS_AUDIT.md) for the image/content-provenance review. The current scenic WebPs were replaced on November 23, 2026 and have a public integrity record, but the owner-reported AI-generation context has no inspectable prompts, receipts, or private source package in this workspace. Human rights review remains required before advertising.

## Motion and interaction feedback

BlockWise uses a small shared motion system for immediate feedback: controls acknowledge hover/press, hover-capable cards lift slightly, disclosures reveal their related content, calculators briefly acknowledge completed results, and mobile navigation/dialogs fade and move a few pixels. These transitions use 140–280ms tokens, do not delay actions, and do not animate the large recipe list in bulk.

The **Reduced Motion** setting and operating-system reduced-motion preference disable nonessential movement while preserving all interaction states, keyboard focus, and feedback. See [UI_DESIGN_REVIEW.md](UI_DESIGN_REVIEW.md) for the tested behaviors and motion-design sources.

## Farm Library

Open `farms.html` for Iron, General Mob & XP, Sugar Cane, Bamboo, Creeper, Gold & XP, Enderman XP, Villager Crop, Slime, and Honey & Honeycomb references. This is deliberately a research catalog rather than a claim that all ten builds are verified for Java 1.21.11: nine cards say “Rate not verified,” and their materials are “Not audited.” The Gold & XP card retains ianxofour’s linked creator-stated 360-gold-blocks/hour figure but labels it as not independently benchmarked. See [farm-verification-report.md](farm-verification-report.md) for all coverage and limits.

Seven categories have verified rendered embeds: Iron, Sugar Cane, Bamboo, Gold & XP, Enderman XP, Slime, and Honey & Honeycomb. The Slime Farm credits BigBooty17's Java 1.21+-titled tutorial, while its 1.21.11 output and materials remain unverified. General Mob & XP, Creeper, and Villager Crop retain external YouTube source links only because a matching attributable BigBooty17 tutorial was not established for those categories. Candidate videos are not presented as watchable embeds.

## Commands Explorer

Open `commands.html` to browse the initial curated set of 39 common commands. Search by command, alias, category, or a practical goal such as “diamonds,” then select an edition to see its separate syntax. The page includes generators for `/give`, `/teleport`, `/gamemode`, `/time`, `/weather`, `/effect`, `/summon`, `/setblock`, `/fill`, and `/gamerule`; generated text must still be reviewed before it is run.

Above that reference is the separate **Smart Command Finder**, a local deterministic parser—not an AI service. It supports bounded natural-language requests for custom Knockback/Sharpness/Unbreaking items, effects, basic item giving, upward and coordinate teleports, time/weather/inventory world controls, zombie/charged-creeper summons, a small stone/cobblestone fill template, clearing inventory, Java XP levels, and game-mode changes. It offers only fields relevant to the recognized request, source links, local-only recent/favorite configurations, and validated shareable URLs. Smart Finder uses the existing Java 1.21.11 item-name registry for item-choice suggestions; it does not execute commands. Java custom items use the 1.21.11 simplified data-component syntax: `minecraft:enchantments={"minecraft:knockback":255}`. Enchantment component values must be 1–255; values above that are rejected for the user to correct, never silently clamped. The Smart Finder deliberately does not generate Bedrock custom-item component syntax, Java-only charged-creeper data, or Java XP-level syntax for Bedrock.

The Java examples are presented for Java Edition 1.21.11. Bedrock entries are a stable-reference comparison, not a claim that both editions share syntax. Each entry links to its external command reference. The first catalog is intentionally not a complete list of every Java or Bedrock command, argument tree, permission level, or in-game validation result. Clipboard copying uses the browser API when available and otherwise reveals focused, selected text for manual copying.

## Build Material Estimator notes

- Dimensions are outer block dimensions. For rooms and houses, the wall shell is `length × width × height − inner length × inner width × height`, so corner blocks are counted once.
- Optional floors and ceilings fill only the hollow interior, avoiding overlap with wall blocks. Doors remove 2 wall blocks each and windows remove 1. A house ceiling is treated as a flat roof; sloped and decorative roofs are not estimated.
- The initial material mappings are oak planks, stone bricks, glass, cobblestone, and bricks. Ingredient quantities round up to whole crafting batches. Glass warns that furnace fuel is not yet modeled.

## Survival Planner notes

- The first release supports a small set of common survival items and recipes, including stone bricks, glass, furnace, bread, crafting table, chest, iron pickaxe, bucket, brick block, planks, sticks, and their common ingredients.
- The planner is intentionally conservative: unsupported items are flagged, ambiguous or variable recipes are labeled with warnings, and the app avoids claiming full Minecraft recipe coverage.
- Storage math uses each resource's modeled stack size, 27 slots per shulker box, and counts slots separately for different item types.
- Crafting output batches are modeled for recipes such as planks (4), sticks (4), and stone bricks (4), so targets that do not divide evenly show the extra output.
- For items like glass, the planner labels the recipe as an estimate because the smelting step and fuel are not modeled.

## Important notes

- This is an independent fan project, not affiliated with Mojang or Microsoft.
- The planner is a first version: useful for everyday survival planning, but not a complete recipe database.

## Testing the project locally

1. Open `index.html` in a browser or use **Live Server**.
2. Confirm the stack calculator still updates correctly.
3. Open the resource planner in the Tools section and test a few examples such as:
   - Stone Bricks x 1 → expected: 1 stone
   - Stone Bricks x 5 → expected: 2 stone and 8 output stone bricks from 2 batches
   - Iron Pickaxe x 1 → expected combined checklist: 3 iron ingots + 1 log; the breakdown still shows the 2-stick intermediate and its 4-stick craft batch
   - Furnace x 1 → expected: 8 cobblestone
4. Check the checklist, Copy checklist button, Reset action, and warning states. If clipboard permission is unavailable, the planner reveals a selected manual-copy text field instead of leaving you with only an error message.
5. Confirm the guide filter/search and enchant optimizer still work after the planner is added.

## Known limitations

- Recipe support is intentionally limited to a starter set of common craftables.
- Some recipes vary by version or edition; the planner labels those cases instead of guessing silently.
- The result is a planning estimate, not a full-game recipe lookup or economy calculator.
- The selected Java/Bedrock edition is shown for clarity, but this starter recipe set contains only recipes shared by both editions; broader edition/version differences are not yet modeled.
- The checklist copy feature depends on browser clipboard access. If access is unavailable, BlockWise shows the exact checklist text in a focused, selected read-only field for manual copying.

## Automated checks

Run the dependency-free planner calculation tests with:

```sh
node --test tests/planner-calculations.test.js
```

This test command also covers the clipboard-unavailable fallback and confirms that the empty checklist placeholder is never copied.

Run the complete test suite, including Build Material Estimator geometry and validation tests, with:

```sh
node --test tests/*.test.js
```

## Public beta readiness

The site is buildless and can be served by free static hosts such as GitHub Pages or Cloudflare Pages; no server, package installation, or paid API is required. Before deploying, review [RELEASE_CHECKLIST.md](RELEASE_CHECKLIST.md). It records verified functionality, public-beta publication gates, and future research limitations. BlockWise does not distribute Minecraft textures; its original item initials are intentional and are not a release blocker.

For GitHub Pages, use **Settings → Pages → Build and deployment → Deploy from a branch**, select `main` and `/ (root)`, then save after the beta-readiness changes are merged. The expected project URL is `https://unknown10998.github.io/BlockWise/`; it is not confirmed live until GitHub reports a successful deployment. All page and asset paths are relative, so they are compatible with the `/BlockWise/` project path. After deployment, test the published HTTPS URL, external video/source links, and the target devices before promoting the beta.

## Java recipe browser

The Recipes section covers the imported **Java Edition 1.21.11** definitions, separately from the cross-edition starter planner. Open `recipes.html` to search by output name, item ID or recipe ID, filter by station and recipe type, and page through the results. Ingredient alternatives are listed below each grid; shapeless positions are illustrative. Click a crafting grid, or use Enter/Space while it is focused, to open a full-screen recipe view with larger slots and full item names.

The source is [misode/mcmeta](https://github.com/misode/mcmeta), a community-maintained extraction of Minecraft data, tag `1.21.11-data-json`, commit `3926dfaf527cbf692f161ef8f7cdad17a1a06b74`; item registry tag `1.21.11-registries` is commit `208aa83038851414dfe235068fe36650b068384b`; English item names use `1.21.11-assets-json` commit `00cd93a451611a147b99a439e76c74d040407b69`. It is not an official Mojang project. Its code license should not be assumed to license the underlying Minecraft data or graphics. [Minecraft's usage guidelines](https://www.minecraft.net/en-us/usage-guidelines) allow appropriately branded Minecraft-information websites and third-party ads that do not harm the brand, but treat textures as Minecraft assets and prohibit redistributing game files. No game textures are included; text initials provide the item cue while game-derived icons remain unavailable pending clear separate permission or licensing. Review data and asset rights before public or advertising-supported deployment.

### Local texture-pipeline investigation

For Java 1.21.11, item selection starts with `assets/minecraft/items/<item-id>.json`, which points to an item or block model. Simple item models resolve their `layer0` to `assets/minecraft/textures/item/<name>.png`; those files are already transparent PNGs and can be resized with nearest-neighbour scaling without changing their alpha. Block-model items and dynamic/conditional items instead require resolving parent models and rendering their block/item model to a transparent canvas using the version-matched `assets/minecraft/models/**`, `assets/minecraft/textures/**`, and item-definition JSON files. A reliable production renderer therefore needs the complete 1.21.11 model resolver, including parent inheritance, texture references, display transforms, overrides/selectors, block models, and block textures.

The repository includes an audit only; it does not export assets. To inspect a locally installed legal copy without writing artwork into this repository, run:

```sh
node scripts/audit-local-item-icons.js /path/to/1.21.11.jar /tmp/blockwise-item-icon-audit.json
```

This audit creates an ID-to-JAR-path manifest outside the project. It cannot grant a publication license. A screenshot is expressly treated differently in Mojang’s guidance: the guidelines specifically allow sharing gameplay screenshots, while a standalone PNG extracted from a JAR is a copied game texture/content file. For a public, potentially AdSense-supported website, the official materials reviewed do **not** expressly grant permission to redistribute a standalone extracted item-texture library. A third-party repository can only license its own work, not Mojang/Microsoft’s underlying artwork. Written permission or a clearly applicable official asset license is required before shipping those PNGs or generated derivatives.

To reproduce the audit, obtain that exact tag separately and run:

```sh
node scripts/audit-java-recipes.js /path/to/mcmeta/data/minecraft/recipe
node scripts/build-recipe-slice.js /path/to/data/minecraft/recipe /path/to/data/minecraft/tags/item /path/to/registries/item/data.json /path/to/assets/minecraft/lang/en_us.json recipe-data.js recipe-coverage.json
node --test tests/*.test.js
```

The build script regenerates `recipe-data.js` and `recipe-coverage.json`. The report records all 1,470 source definitions: 1,396 standard and 74 special, with zero unresolved static item/tag references and 977 distinct fixed output IDs. Automated structural validation covers all 1,470 imported definitions: shaped dimensions/slots, shapeless inputs, fixed output counts, and station-input layouts. The 74 specials are represented as follows: 32 transmutations show their two defined inputs and fixed item type; 18 smithing trims show their template/base/addition choices and honestly identify their input-dependent outputs; 12 smithing transforms show three inputs and a fixed output; and 12 game-rule recipes are rendered as labeled limitation panels without invented grids. This is not recipe-by-recipe visual or in-game verification.

## Search and content foundations

Every public page has a page-specific title, description, canonical URL under `https://unknown10998.github.io/BlockWise/`, and share metadata. `sitemap.xml` lists only real, intended public pages, including the three Java Edition 1.21.11 command references. The homepage also includes a modest `WebSite` structured-data record that matches its visible purpose; no ratings, FAQ, or review schema is claimed.

The site deliberately keeps useful explanatory text in the HTML around its JavaScript tools. Google can render JavaScript, but static titles, headings, descriptions, links, and reference notes make the site understandable before catalog scripts execute. See [SEO_LAUNCH_CHECKLIST.md](SEO_LAUNCH_CHECKLIST.md) for the Search Console steps and the project-path `robots.txt` limitation on GitHub Pages.

## Background-image policy

BlockWise now includes an owner-provided, locally hosted WebP background pack in `assets/backgrounds/`. The active page mapping is: Home (`home-hero.webp`), Tools (`tools-hero.webp`), Commands (`commands-hero.webp`), Recipes (`recipes-hero.webp`), Enchant Optimizer (`enchanting-hero.webp`), Guides (`guides-hero.webp`), Farms (`farms-hero.webp`), About (`about-hero.webp`), and the 1200×630 Open Graph/Twitter card (`social-share.webp`). `blockwise-site-background.webp` is a separate, shared lakeside scene behind content after the homepage hero and behind the other pages' solid/translucent content surfaces. The site loads these only from its own static files; CSS uses relative paths compatible with GitHub Pages under `/BlockWise/`.

The active files were replaced in November 2026 and their exact current hashes, sizes, dimensions, Git identities, and superseded predecessors are documented in [IMAGE_PROVENANCE_REGISTER.md](IMAGE_PROVENANCE_REGISTER.md). The owner reports text-directed ChatGPT generation without external website-image references; no generation receipt or private source ZIP was available for independent inspection. Before advertising, a responsible adult must review available generation context, full-resolution assets, current Minecraft policy, and intended use. Do not substitute extracted JAR textures, official promotional art, or images copied from fan sites.

### New visual backgrounds and ingredient recipe exploration

The active scenic banners use the supplied local WebP pack. Text overlays use strong contrast, while interactive tools stay on solid surfaces. High Contrast mode removes decorative imagery entirely to maximize legibility. The older unused SVG scenery was removed when the current WebP replacement set was installed; no extracted game textures are used.

The Recipes page supports fullscreen ingredient recipe exploration. Hover or keyboard-focus an ingredient for a miniature crafting preview (where a defined recipe exists), then click it to open that recipe. Use **Back** to return to the previous recipe and choose from tagged ingredient alternatives using the select menu. Non-craftable items show that no defined recipe exists in the imported dataset. This feature uses Java Edition 1.21.11 recipe data and runs locally.

### Minecraft recipe and command search guides

For free search discovery, BlockWise includes crawlable, independently useful Java Edition 1.21.11 pages for crafting a **Crafting Table, Chest, Furnace, Torch, Enchanting Table, and Hopper**, and command examples for **Knockback sticks, long-lasting effects, keep inventory, infinite Night Vision, and giving 64 Diamonds**. Each has a distinctive title ending in **— BlockWise**, a canonical URL, clear visible answer, and links back to the corresponding browser/generator.

The six recipe pages read their fixed ingredient combinations from the imported Java Edition 1.21.11 recipe dataset. Each includes a visible three-by-three grid. The recipe browser accepts validated `?item=minecraft:<item_id>` links that prefill a selected item query without creating duplicate indexable pages.

Technical SEO includes a unique title/meta description per public page, a sitemap, appropriate internal links, and version scope labels. See `SEO_GROWTH_PLAN.md` for the researched free publishing and indexing checklist, including parental Search Console setup when eligible, and why indexing or ranking first is not guaranteed.

## Image source and rights records

The ten published scenic WebP files now have an evidence-based chain-of-custody record in [IMAGE_PROVENANCE_REGISTER.md](IMAGE_PROVENANCE_REGISTER.md). This documents their recovered source pack, eight named original scene renders, matching source and published checksums, and the byte-identical standalone lakeside image. The source image pack and private image-rights archive are **not included** in this public repository. The full archive is retained by the project owner rather than being published.

The source pack characterizes the eight scene renders as original AI-generated Minecraft-inspired imagery, but the exact generation prompts, any third-party reference-image permissions, and independent commercial-use sign-off remain unresolved. Provenance does not mean legal clearance. See [ASSET_RIGHTS_AUDIT.md](ASSET_RIGHTS_AUDIT.md) and [ADSENSE_PRIVACY_READINESS.md](ADSENSE_PRIVACY_READINESS.md) before enabling advertising.
