# mifa — port notes (fourth dispatch: the dependency declaration; 0.2.2)

Port of **More Industrial Foregoing Addons 2.1.0**
(`mifa-neoforge-1.21.x-2.1.0.jar`, MIT, SHA-256
`dab09f72c4df39efc5d7f8949e4ab02b7d5f74242ee17b8c26fb172c2761d49f`, 243,510 B), Minecraft Java
1.21.1 / NeoForge; upstream `https://github.com/Christofmeg/MoreIndustrialForegoingAddons`,
commit `5fc3ac843f03397f7a117152a081e42980ee2e52` (tag `2.1.0`). Target pin: Horizon
**`0a875da91dbb0fdcb7ba8c42c11341aa229af51a`** + horizon-mixins
`e59da9094f0c2fdda6c627fe9eff22dec6a906f0`, game 26.3, API `0.2`. Delivered: `mifa.hmod`,
**0.2.2** — a **first publication** (the id is not on `main`). PR #1644 was opened with **0.2.0**
(61,784 B, `a647e8b3…`); the licence repair was the same PR's archive at **0.2.1** (62,998 B,
`19f1ffcd…`), and the dependency review fix is its archive at **0.2.2** (63,411 B, `cb562417…`, see
"The dependency" below).

**Licence: MIT — rank 0 (permissive).** Read from the jar (`META-INF/neoforge.mods.toml`:
`license = "The MIT License (MIT)"`; `audit_licences.py --mod mifa --fetch` → `AUDITED`,
effective MIT) and the upstream `LICENSE` (MIT, © Christofmeg). Not relicensed, no asset
regeneration needed (the art is MIT too). Publishing still needs the maintainer's approval
(ARCHITECTURE.md §8).

**Class + tier: `content` / `machines`, role add-on** (`ports/ledger.csv`; provenance
`ports/_shared/source-map/atm10-sources.csv`). The ledger is the authority and is not
contradicted: the row's `machines` describes what the mod *serves* — an Industrial Foregoing
machine reads the addons — not what its jar contains, and **the jar contains no machine**. The
first two dispatches recorded that mismatch as a block; this one records it as the **shape**:
19 content items whose whole behaviour is the parent's.

## The two blockers are gone (what changed since the last dispatch)

| # | Blocker (2nd dispatch) | Now |
|---|---|---|
| 1 | `titanium:augments` was a component type nothing registered, so a content item naming it failed the content root | `industrialforegoing` **0.2.3** registers the type (`fn component_types` → `event.types.push(AUGMENT_COMPONENT)`) and reads it in `AddonItem.useOn`'s port: right-clicking a machine seats an item whose `titanium:augments` decodes |
| 2 | `industrialforegoing:dissolution_chamber` did not exist, so all 21 recipes were dead data | **0.2.5** ships the machine, its own recipe type **and** a read-only serializer for it (API 36), with 23 of the jar's own recipes; its decoder reads any `industrialforegoing:dissolution_chamber` file the load finds, whatever namespace the file is in |
| 3 | the parent's gear items and tier-1/tier-2 addons did not exist | 0.2.3/0.2.5 ship `{iron,gold,diamond}_gear`, `{efficiency,speed}_addon_tier_1|2` and declare `c:gears/*`, `c:plastics` |

## The resolution matrix, re-run (`tools/resolve_symbols.py`)

Every symbol the jar names outside `mifa:` — **61** including its own 19 items — resolved
against the prepared 26.3 registries, `ports/industrialforegoing` 0.2.5 and this package:

| | unresolved |
|---|---:|
| **before** (2nd dispatch, `industrialforegoing` 0.2.2, recorded in `ports/_shared/evidence/mifa/parent-references.log`) | **29 of 61** |
| **after** (`industrialforegoing` 0.2.5 + this package) | **5 of 61** |

Evidence: `ports/_shared/evidence/mifa/resolve-symbols-after-0.2.5.log` (one line per symbol).
The five that still do not resolve, and what each blocks:

| Symbol | Why it does not resolve | Blocks |
|---|---|---|
| `c:experience` | a **fluid** tag; the pin ships 0 `c:` groups and five fluids (`empty`, `water`, `flowing_water`, `lava`, `flowing_lava`), so it has no member, and the parent's `fluid_of` reads `fluid`/`id`, not `tag` | `*_addon_4` (3 recipes) |
| `industrialforegoing:sludge` | the parent declares three fluid keys (`latex`, `pink_slime`, `ether_gas`); `sludge` is not one, and `declare_fluid` refuses a namespace that is not the caller's | `*_addon_5` (3 recipes) |
| `industrialforegoing:biofuel` | same | `*_addon_6` (3 recipes) |
| `industrialforegoing:processing_addon_tier_1` | the parent port ships **no processing addon at all** (its item set is the two efficiency and the two speed tiers) | `processing_addon_3` (1 recipe) |
| `industrialforegoing:processing_addon_tier_2` | same (and the re-declared processing tier-2 recipe produces an item nobody ships, so it is dropped rather than carried) | the re-declared processing tier-2 (1 recipe) |

Nothing else is missing: the 15 parent symbols now resolve (13 of 15 before the fluid check, and
`dissolution_chamber` resolves as a block *and* a recipe type), the `titanium:augments` component
type resolves, 13 of the 14 `c:` symbols resolve, all 13 declared by this package
(`c:gears/{iron,gold,diamond}` are also in the parent; `c:experience` is the fifth unresolved one), and every vanilla symbol resolved in both runs.

## Shape: a content-only package, and why (a deliberate departure from the brief's step 2)

The brief says to scaffold from `template-native-v2` and to keep a pure `runtime.rs`. This slice
ships **no Rust**, for a reason that is the whole finding: **every behaviour mifa has belongs to
the parent**. Measured, not assumed:

- the jar has 0 blocks, 0 block entities, 0 menus, 0 commands, 0 entities, 0 worldgen and 0
  `data/mifa/` files; its three item classes are 30-line subclasses that pass a tier number to the
  parent's `SpeedAddonItem`/`EfficiencyAddonItem`/`ProcessingAddonItem`, and `ItemRegistry` only
  registers (FINDINGS.md, from the upstream source);
- the values the items carry are the parent's arithmetic (`1 + tier`, `1 - tier * 0.1`);
- seating an addon is the parent's `AddonItem.useOn` (our port's `Machine::use_item_on`), reading
  a machine is the parent's `/industrialforegoing info`, and running a recipe is the parent's
  chamber;
- the parent itself carries **its own** addons the same way: `data/industrialforegoing/horizon/item/
  efficiency_addon_tier_1.json` is a content item whose `components.titanium:augments` is the whole
  payload, and its chamber then seats it. This package is that shape, six tiers further out.

So the deliverable is `horizon-mod.toml` + `assets/mifa/` + `data/mifa/` + `data/c/tags/item/`,
built by `cargo horizon-mod build` into one flat `.hmod` with no `Cargo.toml`, no `src/` and no
`[native]` block. The campaign has done this deliberately before: `simplylight` **retired** its
native 0.2.0 package for a content one, and `verify-sdk-package.py` has a content-only branch. The
brief's native evidence items are replaced as follows, so nothing is silently dropped:

| brief's native gate | this slice |
|---|---|
| `cargo test` count | the rule lives in `tools/gen_content.py`'s tables and its `--check` (84 files, 0 drifted); the **in-game** assertions are the behavioural gate |
| `cargo clippy`/`fmt` | not applicable (no Rust) |
| `Compiling mifa (1 of 1)` | `cargo horizon-mod build` re-runs on the bumped manifest: **107 entries**, 61,784 B, `a647e8b3…` (the trap the brief names is real — the first package was stale and still carried two recipe files the tree had dropped: the game then reported `recipes 33/35`) |
| `fits` exit 0, `made for` | `fits` **exits 2** for a content package — `… is a content mod, with no code to check against a build; fits doesn't apply.` — which HANDOVER §0g records as the tool's "not applicable" status, never 0, and `verify-sdk-package.py` accepts for a package with no `src/`; run against **both** `0a875da` and `0b14f8a`, the same line each |

## Family table (every family in the jar → what this package does with it)

| Family | Files in the jar | Disposition | Where it is proven |
|---|---:|---|---|
| blocks, blockstates, block models | 0 | — | none exist |
| machines / block entities / menus | 0 | — | none exist; the machine that consumes these items is the parent's |
| **items: `{efficiency,speed,processing}_addon_3…8`** (18) | 18 models, 18 textures, 0 lang keys | **carried** | leg A (19 items, 19 names), leg B (each tier's payload seated and read) |
| **item: `netherite_gear`** | 1 model, 1 texture, 1 lang key | **carried** | leg D (crafted in a smithing table); `c:gears/netherite` |
| **recipes: 21 × `industrialforegoing:dissolution_chamber`** | 21 | **10 carried**, 10 `blocked`, 1 dropped | leg E (each matches its own grid, runs, consumes its inputs and fluid), leg G (two crafts) |
| recipe: 1 × `minecraft:smithing_transform` | 1 | **carried** | leg D (+ a wrong-base control) |
| **tags: `c:gears` + 4 children** | 5 | **carried** | resolved by the recipes (leg E's grid feeds `#c:gears/netherite`) |
| **tags: the 9 conventional item tags the recipes name** | 0 (the jar relies on the pack) | **declared here** | leg E: the chamber's table reports 33/33 only because every one resolves, and each grid feeds a member |
| advancements | 23 | `not ported` | they are recipe-book unlocks whose `recipe` field points at `industrialforegoing:dissolution_chamber/…` ids that do not exist here; the recipes are carried as `mifa:…`, and the pin's content model shows no recipe book. The parent carries its own |
| creative tab (`itemGroup.mifa_addons`) | 0 files (Java tab) | **carried** (`creative_tab/addons.json`, the 19 items) | carried, **not asserted in game**: `ctl` has no reader for creative tabs at this pin. The tab's items are exactly the 19 ids leg A gives and names |
| commands / config / GUI / worldgen / entities / loot tables | 0 | — | none exist |

Per-family `blocked` symbols, so the gap is a line and not a shrug:

| Blocked | Symbol | Assertion that would prove it when it lands |
|---|---|---|
| `{efficiency,processing,speed}_addon_4` (3) | `c:experience` (fluid tag, no member; the parent's `fluid_of` does not read `tag`) | the same `run_recipe` call with `fluid experience 4000` |
| `{efficiency,processing,speed}_addon_5` (3) | `industrialforegoing:sludge` (undeclared fluid) | `run_recipe …_addon_5 1000 sludge 5000` |
| `{efficiency,processing,speed}_addon_6` (3) | `industrialforegoing:biofuel` | `run_recipe …_addon_6 1200 biofuel 6000` |
| `processing_addon_3` (1) | `industrialforegoing:processing_addon_tier_2` (the parent ships no processing addon) | `run_recipe processing_addon_3 600 pink_slime 3000` |
| the processing tier-2 re-declaration (1, **dropped**) | `industrialforegoing:processing_addon_tier_2` as an **output** nobody ships | the parent shipping the item; then it is one more file in `gen_content.CARRIED` |
| the `Processing` payload's **effect** (6 items carried) | the parent's `AugmentType::ALL` is `[Speed, Efficiency]` — a `Processing` component decodes to nothing, so `use_item_on` refuses the seat | leg B3 measures the refusal today; when the parent reads `Processing`, one more `expect` on the machine's readout |

## Coverage table (what the leg actually asserts)

`ports/_shared/evidence/mifa-e2e/e2e-default.log` — `PASS` + `EXIT:0`; control
(`e2e-negative.log`) and `SELFTEST=1` (`e2e-selftest.log`) both `FAIL` + `EXIT:1`;
`check-e2e-logs.py mifa-e2e --strict` → 3/3 ok.

| What | State | Phase / assertion |
|---|---|---|
| the parent dependency is declared, and its absence is refused by name | `tested` | `tools/dependency-refusal.sh`: `mod load refused: mifa requires missing mod industrialforegoing (… reason + url)`, exit 1, no `content from`; `SELFTEST=1` `EXIT:1` |
| the declared floor `>=0.2.5` is a version this package runs on | `tested` | the parent compiled from its delivered **0.2.5** source (`Compiling industrialforegoing (1 of 1)`) and the whole leg is green on that build; 0.2.3 alone has the component but not the chamber, so the 10 recipes would be dead |
| the package loads beside the parent, with its recipes and items | `tested` | P: 0 `load-items`/`horizon-recipes`/`unknown component type` errors in the log; the game logged `content from 2 mod(s)` |
| an unknown id is refused | `tested` | P: `/give mifa:not_an_item` → the game's own `Unknown item 'mifa:not_an_item'` (the exit status of `ctl command` is `ok:true` for this, so the reply is parsed) |
| the 19 items exist and are named | `tested` | A: 19 gives, 19 `Gave 1 [<name>]` lines, 19 inventory counts |
| speed tier t makes the bar fall `1 + t` | `tested` | B: tiers 3–8 read `speed 4,5,6,7,8,9`; B2 measures the rate (58 → 26 over 8 ticks, four a tick) |
| efficiency tier t scales the bar to `floor(100 * (1 - t*0.1))` | `tested` | B: `efficiency 0.70/0.60/0.50/0.40/0.30/0.20` with bars `70/60/50/**39**/30/**19**` — the jar's `0.39999998`/`0.19999999` literals are what make 39 and 19, so a port that wrote `0.4`/`0.2` fails here |
| a **crafted** addon carries its payload | `tested` | C: the chamber's `speed_addon_8` output is taken into the hand (count 1) and seated → `speed 9` |
| the smithing recipe (`#c:gears/diamond` + `#c:ingots/netherite`) | `tested` | D: a real smithing table, result `mifa:netherite_gear`, the three inputs consumed, and an iron gear in the base leaves the result empty |
| the 10 carried chamber recipes: match, run, consume | `tested` | E: `recipes 33/33`; each `run_recipe` asserts the matched id, its bar length (200/600/1400/1600), its product in output slot 8, `items 0` and `input … 0 mB`; the first runs its full 200 ticks (9820 → 10000 FE with windowed refills) |
| the parent's own tier-2 craft still exists beside this package's | `tested` | G: the parent's `industrialforegoing:dissolution_chamber/efficiency_addon_tier_2` (two diamond gears, no tier-1) matches and yields the same item this package's cheaper one does |
| a wrong ingredient matches nothing | `tested` | F: one cell wrong → `recipe none`, bar 0, buffer untouched, fluid untouched, no product |
| the creative tab | **carried, not asserted** | no `ctl` reader for creative tabs at this pin; the tab lists exactly the 19 `/give`-proven ids |
| the `Processing` tiers' effect | `blocked(parent)` | B3: the item is refused and stays in the hand, because the parent's reader has no `Processing` |
| 10 blocked recipes | `blocked(symbol)` | the table above |
| advancements | `not ported` | the reason above |

## Upstream observations, and what this port did with them

1. **The jar has no `mifa:` names for 18 of its 19 items.** The parent's `getDescriptionId()`
   builds them from its own keys (`Addon: <Kind> Tier <n>`), so a naive carry renders raw keys.
   This package declares all 19 (`assets/mifa/lang/en_us.json`, generated from `gen_content`'s
   table), and leg A reads each one back from the game's own `Gave 1 [<name>]` line.
2. **`ModRecipeProvider` re-declares the parent's tier-2 recipes, cheaper, under a dotted id.**
   Verified against the shipped parent: its own `efficiency_addon_tier_2` wants `c:dusts/redstone`
   ×2, glass panes ×2, **`c:gears/diamond` ×2**, blaze rods ×2 and no tier-1 addon; mifa's
   `industrialforegoing.efficiency_addon_tier_2` wants the same with **one** diamond gear and the
   parent's `efficiency_addon_tier_1` in the sixth slot. **Both are carried** (efficiency and
   speed; processing's is dropped with its symbol), because both load upstream and the duplicate
   is the fact: leg E matches this package's, leg G matches the parent's, both yielding
   `industrialforegoing:<kind>_addon_tier_2`. The recipe ids are
   `mifa:dissolution_chamber/industrialforegoing.<kind>_addon_tier_2` (see the namespace note).
3. **The tier-4 fluid is a tag, not a fluid id** (`{"amount": 4000, "tag": "c:experience"}`).
   Deliberate upstream for IF's `SizedFluidIngredient`, unreadable by the parent's decoder
   (`fluid_of` takes `fluid`/`id`), and empty at this pin. Recorded as `blocked(c:experience)`; not
   rewritten to a fluid id, because inventing `minecraft:water` there would be a fabricated recipe.

## Adaptations (no upstream defect was found; these are the platform's shape)

- **Namespace.** The pin's fence allows a mod its own namespaces plus `data/c/tags/` and
  `data/minecraft/tags/`; upstream ships `data/industrialforegoing/recipe/…` and
  `data/minecraft/recipe/netherite_gear_smithing.json`, neither of which a package may carry. The
  recipes live at `data/mifa/recipe/…` and their ids are `mifa:…`. The parent's chamber keys on
  the recipe **type**, so it reads them all the same (proved: `recipes 33/33` and each match).
- **`neoforge:conditions` dropped.** A NeoForge loader key; the pin's loader does not know it.
- **Ingredients in the pin's shorthand.** `"minecraft:sculk"` / `"#c:rods/blaze"` instead of the
  jar's `{"item": …}`/`{"tag": …}` objects: the parent's 23 shipped recipes and the pin's own
  files use it, and API 36's reader is documented to read "the usual fields".
- **The 9 convention tags are declared here.** The prepared 26.3 resources ship no `c:` group at
  all, so a recipe naming `c:rods/blaze` would decode to nothing. Values are the convention's
  (`c:ores/netherite_scrap` is `minecraft:ancient_debris`, the ore that drops the scrap;
  `c:player_workstations/furnaces` is furnace/blast furnace/smoker;
  `c:glass_panes/colorless` is the plain pane). `c:gears/{iron,gold,diamond}` are declared by the
  parent with its own items and declared here again as the jar does, with `c:gears/netherite`
  adding this package's gear.
- **No advancements.** See the family table.

## Red → green (the order the work actually went)

1. **Red (in game, first run):** `FAIL: the reply to an unknown id is true, expected false` — the
   unknown-id check read `ctl command`'s exit status, which is `ok:true` even when the game refuses
   the item. Fixed to assert the game's `Unknown item …` line; that is the campaign's own trap.
2. **Red:** `FAIL: mifa:efficiency_addon_4 is named 'Gave 1 [Addon: Efficiency Tier 3]'` — a chat
   line lands a tick or two after the command; fixed by reading the names as a set after all 19.
3. **Red:** `FAIL: tier 4: the speed the seated addon reads is 4, expected 5` — the readout was
   read from the previous position's reply. Root cause found in the SDK rather than guessed:
   `ctl messages` is **newest first** (`agent.rs`: `"order": "newest first"`), so `grep | tail -1`
   took the *oldest* line. Fixed with a position-specific pattern and the newest line
   (`grep -m1`), plus a re-send when a chat command is dropped (two reads back to back).
4. **Red:** `FAIL: the chamber's recipe table … is 33/35` — the delivered package was stale and
   still carried two recipe files the tree had dropped (the cached-package trap). Rebuilt: `107
   entries`, `61,784 B`, `a647e8b3…`; the game then reported `33/33`.
5. **Red:** `FAIL: … the recipe its grid matches is none` — the fluid was never set: Brigadier's
   `word` type has no colon, so `fluid <pos> industrialforegoing:latex 1000` is a parse error and
   the port's own `qualify_fluid` prefixes the namespace. Bare `latex` / `pink_slime` / `ether_gas`
   fixed it.
6. **Red:** `FAIL: the crafted speed tier 8 in the hand is 0` — leg C moved `container.8` assuming
   the last recipe made tier 8; the last recipe was the re-declared tier-2. Reordered and added an
   assertion on the output slot before the move.
7. **Green:** `PASS` + `EXIT:0` (`e2e-default.log`), and the two counterfactuals red
   (`EXIT:1` each).

## Evidence index

`ports/_shared/evidence/mifa/`:

| File | What it measures |
|---|---|
| `resolve-symbols-after-0.2.5.log` | the 61 symbols, one line each, with the 5 still unresolved |
| `gen-content-check.log` | the generator: 84 generated files, 0 drifted |
| `check.log` | `cargo horizon-mod check` on the delivered bytes: sha256, bytes, `no code: content only` |
| `fits-0a875da.log`, `fits-0b14f8a.log` | `fits` exit 2 with the tool's "doesn't apply" line, on two builds |
| `jar-inventory.log`, `recipes-tags.log`, `upstream-source.log`, `if-addon-source.log`, `parent-port.log`, `sdk-surface.log`, `convention-tags.log`, `parent-references.log`, `block-decision.md` | the **first two dispatches'** measurements, kept: the jar inventory, every recipe and tag, the upstream classes, the parent's old surface, the SDK greps, and the 29-of-61 matrix |
| `dependency/{build-1,check-pre,parent-build,refusal,refusal-selftest}.log` | the **0.2.2** dependency slice: the two rebuilds and their lock check, `check` on 0.2.2, `Compiling industrialforegoing (1 of 1)` from the delivered 0.2.5 source, and the loader refusal (+ its counterfactual) |
| `sdk-test.log` | the content package's rule: `gen_content.py --check`, 84 files, 0 drifted (no crate, so `cargo test` does not apply) |

`ports/_shared/evidence/mifa-e2e/`: `e2e-default.log` (PASS + EXIT:0), `e2e-negative.log`
(control: the same game without `--dev-mod`; FAIL + EXIT:1), `e2e-selftest.log`
(`SELFTEST=1`; FAIL + EXIT:1).

## Licence repair (2026-11-21) — the MIT notice inside the package (0.2.1, PR #1644)

Reviewer, verbatim: *"…the submitted `.hmod` contains neither that MIT copyright and permission
notice nor another…"*

**What was wrong.** The archive carried **no licence file at all**. `LICENSE` sat in the port tree
(where a human and the listing's link find it), but a content-only package cannot get a root
`LICENSE` through the builder: `cargo horizon-mod build` packs exactly the files
`horizon_mods::Content::read` lists — `horizon-mod.toml`, `assets/` and `data/` (the pin's
`crates/cargo-horizon-mod/src/main.rs`, `build_in`) — and a content path must be lowercase
(`crates/horizon-mods/src/content.rs::check_path`: `[a-z0-9_.-]` per part), so
`data/mifa/license/LICENSE` is refused and `LICENSE` at the root is never collected. The jar ships
no licence file either (`unzip -l …jar` has only `META-INF/MANIFEST.MF` and
`META-INF/neoforge.mods.toml`, which declares `license = "The MIT License (MIT)"`), so the notice
is the **upstream repository's**.

**What changed.**

1. **`LICENSE`** now carries the upstream notice **verbatim** — `Copyright (c) 2024 Christofmeg`
   and the full MIT permission paragraph, from upstream `LICENSE` at commit
   `5fc3ac843f03397f7a117152a081e42980ee2e52` (tag 2.1.0) — plus this port's own section
   (`Copyright (c) 2026 AdLf0208`, the jar's SHA-256, and the fact that the jar declares MIT in
   `neoforge.mods.toml` but carries no file). The earlier copy paraphrased the copyright line
   (`Copyright (c) 2024 Christofmeg (More Industrial Foregoing Addons)`); the upstream line is now
   exact and the parenthetical moved into the port's section.
2. **`tools/pack_license.py`** — the deterministic post-build step that puts it *inside* the
   archive: it re-writes the built `.hmod` and adds a root `LICENSE` entry, keeping the builder's
   entry order, compression method and `1980-01-01` stamps (the added entry uses the same), and
   `--check` proves the delivered file equals build + `LICENSE`. It is a step, not a hand edit:
   two `cargo horizon-mod build` + `pack_license.py` runs are byte-identical.
3. **Version 0.2.1 in `horizon-mod.toml`** — the only manifest. A content package has no
   `Cargo.toml` (`build_in` refuses one), so there is no second version string; `check` reads the
   bump back: `mifa 0.2.1`.
4. **No `data/mifa/license/` copy was added.** simplylight's shape exists because its content half
   had to carry the text; here the reviewer asked for a `LICENSE` entry and `cargo horizon-mod
   check` accepts the root one (the content reader collects only `assets/`/`data/` entries and
   ignores the rest), so one file is the deliverable. The in-game leg below proves the extra entry
   does not stop the package loading.
5. **`LICENSE-NOTICE.md`** joined the port tree (not the archive — the builder cannot pack it), the
   repository half ARCHITECTURE.md §8 asks for: where the upstream text was read from (the jar's
   `neoforge.mods.toml` and the upstream `LICENSE` at `5fc3ac84`), the jar's SHA-256, and this
   port's own copyright.

**Ladder on the delivered bytes** (`ports/_shared/evidence/mifa/license/`):

| Step | Command | Result |
|---|---|---|
| the content rule | `python3 tools/gen_content.py --check` | `84 generated files, 0 drifted`, exit 0 (`gen-content-check.log`) |
| reproducible package | `rm -f Cargo.lock` + `cargo horizon-mod build` + `tools/pack_license.py`, twice | `cmp`-identical, both `19f1ffcd…` (`license-build-1.log`, `license-build-2.log`, `build-cmp.log`); **no `Cargo.lock`** in the tree after either |
| package check | `cargo horizon-mod check mifa.hmod` | `mifa 0.2.1 (mod, API 0.2, both)`, `62998 bytes, SHA-256 19f1ffcd…`, `no code: content only, nothing to run` — exit **0** (`license-check.log`) |
| `fits` | `cargo horizon-mod fits mifa.hmod --build 0a875da` | exit **2**, `… is a content mod, with no code to check against a build; \`fits\` doesn't apply.` — the tool's "not applicable" (HANDOVER §0g), (`license-fits-0a875da.log`) |
| the in-game leg | `tools/e2e.sh` on the two-mod game (`industrialforegoing` 0.2.5 + `--dev-mod mifa.hmod`) | `PASS` + **`EXIT:0`** (`ports/_shared/evidence/mifa-e2e/e2e-default.log`) |
| the control | `NEGATIVE=1` (the same game without `--dev-mod`) | `FAIL` + **`EXIT:1`** (`e2e-negative.log`) |
| the counterfactual | `SELFTEST=1` | `FAIL` + **`EXIT:1`** (`e2e-selftest.log`) |
| log gate | `python3 ports/tools/check-e2e-logs.py mifa-e2e --strict` | `logs=3 ok=3 missing-exit=0 bad-exit=0`, exit 0 |
| package verifier | `python3 ports/tools/verify-sdk-package.py mifa` | **1/1** (`verify-sdk-package.log`) |

**Receipt, new archive.** `mifa.hmod` **62,998 B**, SHA-256
**`19f1ffcd80f62077197b5561fc07f1c9786369540156300716714bbf5ae7008a`**, **108** entries (the 0.2.0
package was 61,784 B, `a647e8b3…`, 107 entries). `unzip -l mifa.hmod` lists

```
     2170  1980-01-01 00:00   horizon-mod.toml
     1911  1980-01-01 00:00   LICENSE
```

and `unzip -p mifa.hmod LICENSE` is byte-identical to `ports/mifa/LICENSE`
(`cmp <(unzip -p mifa.hmod LICENSE) ports/mifa/LICENSE`). Nothing in game changes: the items,
recipes and readouts the leg asserts are the 0.2.0 ones.

## The dependency (0.2.2, review fix on PR #1644)

Reviewer `NikitaMGrimm`, verbatim: *"Its `horizon-mod.toml` still needs
`industrialforegoing = \">=0.2.5\"` under `[dependencies]`. The add-on uses the parent's registered
`titanium:augments` component and dissolution chamber."*

**What was wrong.** 0.2.1 shipped no `[dependencies]` table; `python3 ports/tools/check-manifest-deps.py mifa`
printed `warn declared=-` and `soft uses industrialforegoing in ['data']`. The pinned resolver reads
**declared dependencies** (`horizon-mod-package/src/dependencies.rs`), not the ids inside `data/`, so
a game with the package but without the parent had no way to say what it needs: the ids it binds are
a component type (`titanium:augments`) and a recipe type (`industrialforegoing:dissolution_chamber`)
that only the parent registers — this port's own 0.2.0 notes record `titanium:augments` failing the
content root when nothing registered it, and the 10 recipes are dead data without the chamber. The
declaration turns that into the loader's named refusal below, before any content is read.

**The floor was checked against what the package uses, not copied from the review.** Two separate
parent surfaces are bound, and they landed in different releases of the parent port:

| Surface this package binds | First parent version with it | Where that is recorded |
|---|---|---|
| `titanium:augments` component type, decoded by the machine's `use_item_on` (all 19 items) | **0.2.3** — slice 3, "adds the `titanium:augments` component and the speed/efficiency arithmetic the parent's machines read" | `ports/industrialforegoing/notes.md` §"Slice 3 — the augment family (0.2.3)"; `fn component_types` |
| `industrialforegoing:dissolution_chamber` block, recipe type and serializer (all 10 carried recipes) | **0.2.5** — slice 5, "the dissolution chamber and its own recipe type" | `ports/industrialforegoing/notes.md` §"Slice 5"; `resolve-symbols-after-0.2.5.log` |

A requirement is satisfied only when **every** surface is present, so the floor is the later one:
**`>=0.2.5`** — the version the reviewer named, and no later version is needed for any symbol this
package names. (0.2.4's `ModuleCore` set and 0.2.6+ add families this package does not touch.)

**What changed.** `horizon-mod.toml`: `version = "0.2.2"` and

```toml
[dependencies]
industrialforegoing = { version = ">=0.2.5", reason = "All 19 items carry industrialforegoing's titanium:augments component and all 10 carried recipes are the parent's dissolution_chamber type; 0.2.3 registered the component and 0.2.5 the chamber and its recipe type, so without >=0.2.5 the items are inert and the recipes are dead data.", url = "https://github.com/AdLf0208/industrialforegoing" }
```

The reason is 282 bytes (the resolver's cap is 512) and the url is `https://`, as the other
dependent ports declare it. `check-manifest-deps.py mifa` now prints
`mifa  ok  declared=['industrialforegoing']`, exit 0.

**The refusal, proved by the loader** (`tools/dependency-refusal.sh`, an unmodded Nightly export —
the two-mod game minus the parent, one variable):

```
Horizon: mod load refused: mifa requires missing mod industrialforegoing (All 19 items carry
industrialforegoing's titanium:augments component and all 10 carried recipes are the parent's
dissolution_chamber type; 0.2.3 registered the component and 0.2.5 the chamber and its recipe type,
so without >=0.2.5 the items are inert and the recipes are dead data.
https://github.com/AdLf0208/industrialforegoing)
```

exit **1**, no `content from` line — the game stops before a world exists
(`ports/_shared/evidence/mifa/dependency/refusal.log`, `PASS` + `EXIT:0`). `SELFTEST=1` asserts the
refusal is **absent** and exits **1**: the grep can fail (`refusal-selftest.log`).

**With the parent installed, both compile and the existing leg passes.** The parent was built from
its **delivered 0.2.5 source** — `~/.cache/horizon-e2e/0a875da/mifa-parent-0.2.5/industrialforegoing`,
copied out of the two-mod export when the parent was 0.2.5 (`version = "0.2.5"`, 23 chamber recipes) —
not from `ports/industrialforegoing`: that tree is another job's in-flight 0.2.12 slice at the time of
this run, and building it would test that slice rather than this package's floor. The launcher
printed `Compiling industrialforegoing (1 of 1)` (2 s, warm SDK cache) and exported
`native-0a875da-2e712ee48d45`; the package itself is a content package, so there is no second
compile unit — `cargo horizon-mod build` builds it (a content package has no `Cargo.toml`;
`build_in` refuses one), and the game loads it with `--dev-mod` (`parent-build.log`). The launcher
says the same thing in one line: `native-build ports/mifa` → `error: There are no mods to build: the
folder has none, or every mod was left out.`, exit 1 (`no-native-unit.log`), so the review trap's
`Compiling mifa (2 of 2)` has no compile to confirm — mifa is not a native build unit at all.

| Gate | Command | Result |
|---|---|---|
| dependency gate | `python3 ports/tools/check-manifest-deps.py mifa` | `ok declared=['industrialforegoing']`, exit 0 |
| the parent compiles | `launcher native-build <0.2.5 source>` | `Compiling industrialforegoing (1 of 1)`, `native-0a875da-2e712ee48d45`, exit 0 |
| the refusal | `tools/dependency-refusal.sh` (no parent, `--dev-mod mifa.hmod`) | the `mod load refused: mifa requires missing mod industrialforegoing (…)` line, exit **1** → `EXIT:0` |
| the refusal can fail | `SELFTEST=1 tools/dependency-refusal.sh` | `EXIT:1` |
| the leg, parent present | `tools/e2e.sh` on the fresh 0.2.5 build + 0.2.2 package | `PASS` + **`EXIT:0`**; chamber table `33/33` (the parent's 23 + this package's 10), unchanged |
| the control | `NEGATIVE=1 tools/e2e.sh` | `FAIL` + **`EXIT:1`** |
| the counterfactual | `SELFTEST=1 tools/e2e.sh` | `FAIL` + **`EXIT:1`** (`tier 3: the speed … is 4, expected 5`) |
| log gate | `python3 ports/tools/check-e2e-logs.py mifa-e2e --strict` | `logs=3 ok=3 missing-exit=0 bad-exit=0` |

The three legs ran on the delivered bytes: the first pack wrote `cb562417…`, the legs ran on that
file, and the two rebuilds after the docs were `cmp`-identical to it (`final-builds.log`), so the
archive the legs exercised is the archive this record describes. Before the parent build, all **26**
`native-*` tags were scanned for one carrying mifa: **0** do (a content package is never a native
build unit), so there was no stale tag to remove (`native-tags.log`).

**The package, rebuilt from the final tree.** `rm -f Cargo.lock` + `cargo horizon-mod build` +
`tools/pack_license.py`, twice: `cmp`-identical, **63,411 B**, SHA-256
**`cb56241774645af99b4135a0fe01668b4bdac47eba40a75945b369f9f7849149`**, **108 entries** (the 0.2.1
archive was 62,998 B, `19f1ffcd…`, the same 108 entries — the manifest grew by the dependency table
and its comment, the content is unchanged). **No `Cargo.lock`**: measured absent in the tree after
both builds and after `check`, and `unzip -l | grep -c Cargo.lock` is 0 in both archives (the probe
lock the verifier warns about does not appear here: the probe is written for a package that has a
`Cargo.toml`, and a content package has none).

The licence entry is untouched: `unzip -p mifa.hmod LICENSE` is byte-identical to `ports/mifa/LICENSE`
(`Copyright (c) 2024 Christofmeg` and the MIT permission paragraph, verbatim).

## Hosted re-verification at `7ec3f5b` (2026-12-16) — audit-close, no bump

**Gate.** The previous Next slice row was pin-gated, so it was re-gated short and a workable row was
taken from the coverage table: the parent re-run the dependency section already owed. Re-gate, with
cites:

| Symbol | Re-gate 2026-12-16 | Verdict |
|---|---|---|
| `c:experience` (fluid tag) | the prepared 26.3 resources carry **no** `c` tag group: `find …/26.3/data -maxdepth 2 -type d -name c` → 0; the parent declares 7 fluid keys (`dissolution.rs:57-69`: latex, pink_slime, ether_gas, meat, essence, sewage, milk) and no tag reader | still absent |
| `industrialforegoing:sludge`, `biofuel` | `grep -rn "sludge\|biofuel" ports/industrialforegoing/{src,data}` → **0** hits | still undeclared |
| `industrialforegoing:processing_addon_tier_1\|2` | `grep -rn processing_addon ports/industrialforegoing/{src,data}` → **0** hits | still not shipped |
| the parent's `Processing` reader | `AugmentType::ALL = [Speed, Efficiency]` (`runtime.rs:55`) and the unit test pins `from_name("Processing") == None` | still unread |
| `titanium:augments` component / `dissolution_chamber` type | registered (`lib.rs:367` `component_types`; the chamber's recipe type) | present |

So every row of the tier-4 chain stays `blocked(parent-surface: …)`: this package can add none of
those recipes or payloads until the parent ships them. What the parent *did* change is its size:
`industrial_foregoing@main` is 0.2.39 at `7ec3f5b` and now carries **25** dissolution-chamber recipes
(23 at 0.2.5) and 7 declared fluids (3 then), so the old in-game total (`33/33`) and the old two-mod
floor pin were stale facts about the parent, not about this package.

**Task-1 gate facts.**

| Gate | Command | Result |
|---|---|---|
| licence | `python3 var/autopilot/licence-gate.py mifa` | `mifa: MIT  status=ported-partial -> dispatchable`, exit 0 |
| dispatch | `python3 var/autopilot/dispatch-gate.py mifa` | `mifa: registry -> OURS on main (status=ported-partial): publish an Update, never an Add`, exit 0 |
| manifest pin | `ports/mifa/horizon-mod.toml` | **no `[native]` block** (content-only), `version = "0.2.2"` — there is no pin identity field to re-cut |
| delivered package | `sha256sum ports/mifa/mifa.hmod` | 63,411 B, `cb56241774645af99b4135a0fe01668b4bdac47eba40a75945b369f9f7849149` (equals `mods/mifa.toml@main`'s 0.2.2 record) |
| merge state | `gh api …/contents/mods/mifa.toml?ref=main`; `gh pr list --state open --search mifa` | 0.2.2 published 2026-11-23, no open PR |
| author repo | `gh repo view AdLf0208/mifa` | public, default `main`; no `test/github-actions-mifa` branch and no runs before this slice |
| route | `gh-slice.sh route mifa --kind full` | `ROUTE_BACKEND=github` (`circle token invalid/suspended`), `GH_CORE_PCT=94` |

**Recut verdict: none.** The package has no pin identity field (content-only), so there is nothing to
re-pin and no version bump: the delivered archive and 0.2.2 stay.

**Pipeline.** `gh-slice.sh prepare mifa --dry-run` refuses the layout
(`ERROR: …/ports/mifa/Cargo.toml missing`), as it does for a content-only port, so the manual
content-only adaptation of the template (the proven `betterdeserttemples` shape) was used: branch
`test/github-actions-mifa` on `AdLf0208/mifa` at `8fd383e`, carrying the exact slice bytes, a
workflow whose e2e job builds the **parent's** author repo at the same pin and launches with
`--dev-mod mifa.hmod`, and the ladder as content checks.

**Hosted run [49782099231](https://github.com/AdLf0208/mifa/actions/runs/49782099231)** (push-triggered,
`conclusion=success`; nightly `nightly-2026-12-13-7ec3f5b`):

- ladder: `gen_content: 84 generated files, 0 drifted` (`EXIT:0`); two builds byte-identical
  `875e910662275764bcec8d8c742dd78e732e7fffa94cfe7dbc3d77721004ad3a`; `check`:
  `mifa 0.2.2 (mod, API 0.2, both) … no code: content only` (`CHECK_EXIT:0`); `FITS_EXIT:2`
  (`… doesn't apply`); `PACK_EXIT:0`.
- e2e: parent `industrialforegoing 0.2.39 at 7ec3f5b…; 25 dissolution-chamber recipe files`,
  `Compiling industrialforegoing (1 of 1)`, `native-7ec3f5b-627321fb9b0d built and selected`;
  the two-mod leg `PASS` + **`EXIT:0`** with the chamber table **35/35** (25 + 10), and every
  earlier headline leg green in the same run (tiers 3-8 read speed 4/5/6/7/8/9 and efficiency
  0.70/0.60/0.50/0.40/0.30/0.20 with bars 70/60/50/**39**/30/**19**; the rate 62→30 over 8 ticks;
  the crafted tier 8 seats at 9; the smithing recipe; the 10 carried chamber recipes; a wrong
  cell matches nothing; the parent's own tier-2 craft).
- SELFTEST inverted leg: `FAIL: tier 3: the speed the seated addon reads is 4, expected 5` →
  **`EXIT:1`**.
- control (`NEGATIVE=1`, the same game without `--dev-mod`): the parent machine places, then
  `FAIL: the control game's count of mifa:speed_addon_3 (the package is off) is 0, expected 1` →
  **`EXIT:1`**.
- no `ctl screenshot` is taken by this harness, so there is no visual claim; the mirror reports no
  `e2e-shots` artifact.
- `check-e2e-logs.py mifa-e2e --strict` → `logs=6 ok=6 missing-exit=0 bad-exit=0` (exit 0);
  `verify-sdk-package.py mifa` → `1/1 package(s) verified`.

**Archive delta, recorded not republished.** The rebuild at this pin is 62,197 B
`875e9106…` raw and **63,522 B** packed with `LICENSE`, against the delivered 0.2.2 archive's
63,411 B `cb562417…`: **108 entries in both**, the tree is the same (`gen_content --check` 84/0), so
the 111 bytes are container-level (the pin's packaging/compression), not content. The brief's rule is
a bump only when product lands; this slice adds none, so the delivered archive and version are kept.

**`check-slice.py` is not applicable here and is recorded, not waived:** `check-slice.py mifa
--strict` exits 1 with `manifest pin is (none), not a campaign pin` and `no evidence dir
repin-7ec3f5b/` — it verifies a re-pinned *native* manifest, and this is a content-only audit-close.

Pin: content-only package (no `[native]` block); the hosted pipeline ran at
`7ec3f5b46c2cd06bff377e8080bffef3e7edff19` + mixins `e59da909…`, parent `industrialforegoing`
0.2.39 at the same pin.

Skills: superpowers/using-superpowers,writing-plans,test-driven-development,systematic-debugging,verification-before-completion; BeautifulRust/rust-best-practices (loaded for the parent-surface read; no Rust change shipped)

## Next slice

**The tier-4/5/6 chain and the Processing payloads, once the parent ships their surface** — the gap
lines are `c:experience -> MISSING`, `industrialforegoing:sludge/biofuel` undeclared and
`AugmentType::ALL` two-wide (the re-gate table above). It fits the tier (`machines`: a chamber
recipe is the product) and needs no code here: one `run_recipe` line per recipe the moment each
symbol exists, plus `processing_addon_3` and the six `Processing` payloads when the parent ships
`processing_addon_tier_1|2` and reads `Processing` (B3 then becomes a positive assertion, its exact
assertion being that seating `mifa:processing_addon_3` leaves the speed at 4 while the readout gains
the processing multiplier). The cheapest next step is still a **parent** slice, not this one:
declare `sludge`/`biofuel`/a liquid-XP fluid and the two processing addons, and this port gains
8 recipes and 6 measurable addons. Any future mifa slice re-runs this hosted pipeline first
(`PARENT_CHAMBER_RECIPES` is read from the parent clone, so a growing parent table does not
invalidate the sum).

Skills: superpowers/using-superpowers,brainstorming,writing-plans,test-driven-development,systematic-debugging,verification-before-completion; BeautifulRust/none (no Rust change — the slice is content-only by measurement; `rust-best-practices` was read for the shape decision and does not apply to a package with no crate)

## Parent-surface re-gate at `7ec3f5b` (2026-12-18) — evidence-only, no bump, no dispatch

**Gate.**

| Gate | Command | Result |
|---|---|---|
| licence | `python3 var/autopilot/licence-gate.py mifa` | `mifa: MIT  status=ported-partial -> dispatchable`, exit 0 |
| dispatch | `python3 var/autopilot/dispatch-gate.py mifa` | `licence -> MIT: ok`; `registry -> OURS on main (status=ported-partial): publish an Update, never an Add`, exit 0 |
| registry head | `gh api repos/horizon-rust/horizon-mods/contents/mods/mifa.toml?ref=main` | head version **0.2.2** (published 2026-11-23), sha `cb562417…`; no later record |
| open PRs | `gh pr list --repo horizon-rust/horizon-mods --state open --search mifa` | none — no open `submit/mifa-*` PR |
| delivered package | `sha256sum ports/mifa/mifa.hmod; stat -c%s ports/mifa/mifa.hmod` | 63,411 B, `cb56241774645af99b4135a0fe01668b4bdac47eba40a75945b369f9f7849149` |
| manifest | `ports/mifa/horizon-mod.toml` | `version = "0.2.2"`, no `[native]` block (content-only: no pin identity field to re-cut) |
| author repo | `gh api repos/AdLf0208/mifa/branches` | `main` + `test/github-actions-mifa` (head `14f8a6c`) |
| route at the gate | `bash ports/tools/gh-slice.sh route mifa --kind full --dry-run` | `ROUTE_BACKEND=sengi`: queue GitHub first but `GH_ACTIVE_JOBS=39 >= 20`, Cloudflare platform-ineligible, Sengi 39/8 vs Groundbox 22/4 → sengi; `GH_CORE_PCT=64` |

**Re-gate of the notes-tail row.** The five symbols, measured against the parent the hosted e2e actually builds: `AdLf0208/industrialforegoing` main, **0.2.39** (tarball read 2026-12-18) — not the in-flight campaign tree (`ports/industrialforegoing` is 0.2.49, unpublished). Evidence: `ports/_shared/evidence/mifa/regate-parent-surface-7ec3f5b.log`.

| Symbol | Measurement 2026-12-18 | Verdict |
|---|---|---|
| `c:experience` (fluid tag) | prepared 26.3 resources: 0 `c` tag dirs; the parent's `fluid_of` reads `fluid`/`id`, never `tag`; 0 `c:experience` hits in the parent 0.2.39 `src`+`data` | still absent (`blocked(c:experience)`) |
| `industrialforegoing:sludge` | 0 hits in the parent 0.2.39 `src`+`data`; `DECLARED_FLUIDS` is 7 (latex, pink_slime, ether_gas, meat, essence, sewage, milk) | still absent |
| `industrialforegoing:biofuel` | 0 hits in 0.2.39 | still absent on the published surface (the in-flight 0.2.49 tree declares it — 123 hits, BioReactor/Biofuel Generator slices — but it is unpublished and not the surface a run builds) |
| `industrialforegoing:processing_addon_tier_1\|2` | 0 hits | still absent |
| the parent's `Processing` reader | `AugmentType::ALL: [Self; 2] = [Self::Speed, Self::Efficiency]`; the unit test pins `from_name("Processing") == None` | still unread |

**Verdict: no symbol landed on the surface this package can bind to.** There is nothing to carry: no recipe line, no payload assertion, no product change. `{efficiency,processing,speed}_addon_4/5/6`, `processing_addon_3`, the processing tier-2 re-declaration and the six `Processing` payload effects stay `blocked(parent-surface: …)`; no coverage row moves to `tested`. The coverage table above is unchanged, re-gated rather than re-written.

**No bump, no dispatch.** The brief's rule is a bump only when product lands, and this slice lands none, so the delivered archive and 0.2.2 stay. A hosted run of the unchanged bytes would re-prove exactly what run [49782099231](https://github.com/AdLf0208/mifa/actions/runs/49782099231) already proves at the same pin and the same parent 0.2.39 (chamber **35/35** = 25 parent + 10 carried, `PASS` + `EXIT:0`, inverted `SELFTEST` `EXIT:1`, control `EXIT:1`), so no pipeline was dispatched; the route at the gate is recorded above. The branch workflow at its current head `14f8a6c` is a generic content prepare that no longer builds the parent into the game (the proven adaptation was `8fd383e`), so a dispatch would have to restore that adaptation first and would then still re-prove the same unchanged state.

Pin: content-only package (no `[native]` block); hosted pin `7ec3f5b46c2cd06bff377e8080bffef3e7edff19` + mixins `e59da9094f0c2fdda6c627fe9eff22dec6a906f0`; parent `industrialforegoing` 0.2.39 at the same pin.

Skills: superpowers/using-superpowers,brainstorming,writing-plans,test-driven-development,systematic-debugging,verification-before-completion; BeautifulRust/rust-best-practices (read for the shape decision; no Rust change shipped)

Visual: headless (the harness does not support screenshot capture - tools/e2e.sh launches --offscreen but never calls ctl screenshot - and this evidence-only slice ran no game leg), no frames, no visual claim

CI: backend=none (blocked at the parent surface: no pipeline dispatched - no CI dispatch for an evidence-only re-gate with no product change; route at the gate ROUTE_BACKEND=sengi, GH saturated at 39 active jobs); single backend: no other backend tried

## Next slice

**The same tier-4/5/6 chain and the Processing payloads, once the parent ships their surface** — the
five gap lines are unchanged (`c:experience` no member, `sludge`/`biofuel` undeclared on the published
parent, `processing_addon_tier_1|2` absent, `AugmentType::ALL` two-wide). The first symbol expected to
land is `industrialforegoing:biofuel` (already declared in the unpublished 0.2.49 parent tree), then
`sludge`, then a liquid-XP fluid member plus a tag-reading `fluid_of`, then the processing addons and a
`Processing` arm. The smallest provable step when the first lands: carry
`{efficiency,processing,speed}_addon_6` and assert one `run_recipe …_addon_6 1200 biofuel 6000` line
per recipe (matched id, product in output slot 8, `items 0`, fluid 0 mB); when the parent reads
`Processing`, B3 turns positive: seating `mifa:processing_addon_3` leaves speed at 4 and the readout
gains the processing multiplier.
