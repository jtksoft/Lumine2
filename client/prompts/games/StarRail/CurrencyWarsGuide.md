# Honkai: Star Rail Version 4.7 — Currency Wars: Voyage Into the Canvas Guide

**Currency Wars: Voyage Into the Canvas** (known in Japanese as *マネーウォーズ・キャンバスアドベンチャー*) is the Version 4.7 Season 2 overhaul of *Honkai: Star Rail*'s permanent auto-chess-inspired combat mode, launched on November 11, 2026. Rather than deploying a conventional four-character endgame party, you manage a **Gold Coin** economy across **3 Planes (23 Nodes)**, recruit and merge a roster of up to **10 characters** split between **4 manually controlled On-Field fighters** and **6 automated Off-Field supports**, activate team-wide **Bonds**, synthesize equipment, and adapt to two new seasonal mechanics—**Escapade** and **Plot Armor**—to defeat three escalating Plane Bosses.

This document serves as a standalone English Markdown reference for both **first-time human players** and **AI agents** parsing game state, UI operations, or run strategy. Every mechanic uses canonical English in-game terminology paired with operational rules, numerical breakpoints, and decision heuristics. Because Version 4.7 replaced Season 1 (*Zero-Sum Game*) with a complete reset of characters, costs, Bonds, and equipment synthesis recipes, returning players should treat all prior patch muscle memory as obsolete. Where complete public English tables for individual Voyage Companions, all 82 Plot Armors, or several minor Bonds are not yet externally documented, those gaps are flagged explicitly so you can consult the in-game **Data Bank**, **Plot Armor Index**, and **Strategy Compendium**.

| Specification | Version 4.7 Value / Rule |
| :--- | :--- |
| Official English Title | Currency Wars: Voyage Into the Canvas (Season 2) |
| Japanese Title Reference | マネーウォーズ・キャンバスアドベンチャー (Season 1 *Zero-Sum Game* = ゼロサムゲーム) |
| Launch Date & Availability | November 11, 2026 (permanent seasonal mode; no end date announced) |
| Unlock Requirement | Trailblaze Level ≥ 21 (advance access available via Finality's Vision) |
| Recommended Story Progress | Trailblaze Mission: *Penacony — Stranger in a Strange Land* |
| Roster & Synergy Scope | 60 reworked employees; 29 new Bonds (classified by community guides as 12 Faction, 11 School, 6 Independent) |
| Core Seasonal Mechanics | **Escapade** (11 Voyage Companions + Backstage Tea Break) and **Plot Armor** (82 perks per player reports) |
| Headline Season Rewards | 4,000 Stellar Jade, 3 Tracks of Destiny, 2 Variable Dice, 2 Self-Modeling Resin |

---

## Unlocking, Game Modes, and Reward Cadence

To unlock Currency Wars for the first time, reach **Trailblaze Level 21** and complete the introductory **Currency Wars Adventure Mission**, which guides you through a tutorial match. Historically, the base unlock begins by accepting the Currency Wars mission and speaking with Jade in the Parlor Car of the Astral Express; Version 4.7 also introduces a short seasonal Adventure Mission titled *Currency Wars: Voyage Into the Canvas* in Penacony's **Dewlight Pavilion**, where Pearl asks the Trailblazer to adapt the Phantasmoon Games into a comic and walks you into your first Season 2 run. Once unlocked, you can enter Currency Wars from the **Interastral Peace Guide** (under Cosmic Strife) or directly via the Dewlight Pavilion map marker. Crucially, you never need to own characters on your main account to play them: unowned recruits automatically use fully playable **Trial builds**, while owned characters inherit your account build (with under-built units boosted to a minimum floor and Off-Field Eidolons/Light Cones receiving mode-specific enhancements).

Currency Wars offers two run formats depending on whether you are pushing rank difficulties or clearing weekly points efficiently:

| Mode | Unlock Condition | Run Length & Pacing | Rank Progression | Primary Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **Standard Gambit** | Available after tutorial | Full 3-Plane run (23 Nodes) | **Yes** — clearing your highest unlocked difficulty awards +1 to +3 ranks based on remaining Squad HP; losing **never** lowers rank | Climbing Rank Tiers, unlocking higher difficulties, claiming one-time Rank and Ascension rewards |
| **Overclock Gambit** | Complete 1 Standard Gambit run | Condensed run with fewer combat nodes and faster resource gain | **No** — freely select any unlocked difficulty, but rank cannot increase | Fast weekly point farming and targeted Bond Link / challenge grinding |

Community guides document the ranking ladder progressing from **A0 Black Iron**, **A1 Viridian Bronze**, **A2 Jade Steel**, **A3 Cobalt Silver**, **A4 Ice Titanium**, and **A5 Amethyst Gold** into the endgame tiers of **A6 Investment Master**, **A7 Monarch of Capital**, and **A8 Wealth Creator**. Season 2 community endgame guides currently benchmark maximum difficulty at **A8 Wealth Creator 20** (a lower ceiling than late Season 1 expansions). Per official Version 4.7 announcements, weekly point rewards reset every **Monday at 04:00 (Server Time)**, sharing weekly progression cadence with Divergent Universe / Cosmic Strife, and your first weekly clear of either Standard Gambit or Overclock Gambit grants bonus Ascension Points.

With Season 2's launch, **Rank**, **Ascension Level** (reset to **80 levels** at 800 points each, totaling 64,000 points), **Bond Link** challenges, and the **Seasonal Advantage Layout** reset, whereas your **Startup Guide** and **Permanent Advantage Layout** progress carry over. As you play, collect **Phantasmal Orbs** to unlock Seasonal Advantage Layout perks—such as *Basic Armament* (60 Orbs, awarding 1 random Basic Equipment after clearing Plane 1 or Plane 2 Bosses) and *Bonus Supply* (60 Orbs, adding 1 extra option during Supply Phases)—which meaningfully lower run variance at higher difficulties.

---

## Controls and User Interface Operations

Between every combat encounter, the game returns you to the **Management (Preparation) Screen**, where you recruit units, manage bench space, position your squad, and synthesize gear. Mastering the screen layout and drag-and-drop interactions prevents costly misclicks for beginners and provides a deterministic action map for AI agents analyzing preparation states.



Every character card displays a **Positioning Icon** in its top-right corner and a **Star Rating** (1 to 3 stars) along its bottom edge. A top-filled square denotes a strictly **On-Field** unit (manually controlled, attacks and takes hits normally); a bottom-filled square denotes a strictly **Off-Field** unit (acts automatically, cannot be targeted); and a dual-filled square indicates a flexible **On/Off-Field** unit. Always read each unit's **Character Empowerment** tooltip—flagged with a **"New"** tag in the Character Index—before finalizing placement, because On-Field and Off-Field empowerments often grant completely different mode-exclusive mechanics.

The reference table below summarizes every core preparation-screen control, equipment tool, and consumable:

| UI Control / Tool | Screen Location | Operation / Input | Functional Effect |
| :--- | :--- | :--- | :--- |
| **Store** | Bottom-Right | Click to buy units; click **Refresh** or **Lock** | Recruits 1- to 5-cost units; auto-refreshes once per Node unless locked; manual refresh spends Gold Coins |
| **Experience Level** | Bottom-Left | Click to spend Gold Coins on EXP | Starts at Lv. 3; raises max deployable squad size (up to 10) and improves Store odds for high-cost units |
| **Waiting Area** | Bottom-Center | Drag units to/from board; click chests | Holds benched/unassigned characters and unopened Equipment chests |
| **Sell Character** | Bottom-Left & Bottom-Right (context-sensitive) | Click, hold, and drag character card onto either **Sell** button | Converts unneeded units back into Gold Coins to recover funds or reach interest thresholds |
| **Equipment Equip & Synthesis** | Top-Right | Drag item onto a unit (max 3 slots); drag one Basic Equipment onto another and confirm | Equips gear or fuses two Basic Equipment items into one Advanced Equipment item |
| **Disassembly Wrench (Golden Wrench)** | Top-Right | Drag and drop onto an equipped unit/item | Freely unequips and reassigns gear so you can move items onto stronger carries as your board evolves |
| **Smelting Furnace** (Consumable) | Top-Right (Consumables) | Drag onto 1 equipment piece, or drag onto a unit | Randomly rerolls 1 item into another of the same quality, or rerolls **all** equipment worn by that character |
| **Good Fortune Token** (Consumable) | Top-Right (Consumables) | Drag onto a character | Lets you pick 1 of 4 pieces of Advanced Equipment from that character's recommended list |
| **Staff Projector** (Consumable) | Top-Right (Consumables) | Drag onto a character | Creates a 1-Star duplicate copy of the target unit to speed up 2-Star or 3-Star merges (an *Intern Projector* variant is also granted by the *Intern Development Plan* strategy) |
| **Special Privilege Card** (Consumable) | Top-Right (Consumables) | Apply to Advanced Equipment | Upgrades fused Advanced Equipment into **Privileged Equipment** with enhanced stats and stronger unique effects |
| **Red Gem & Blue Gem** (Rare Gear) | Top-Right | Synthesize with compatible gear/gems | Synthesizes **Bond Emblems** (adds a Bond to the wearer) or **Wealth Gems** (increases max deployable team size) |
| **Strategy Compendium** (Book + Star) | Left of Home Screen / Top-Right in-run | Browse community builds and click **Apply Strategy** in-run | Automatically highlights recommended characters and equipment whenever they appear in the Store or loot boxes |

---

## Core Match Loop, Combat Rules, and Economy Mechanics

A Standard Gambit match progresses through **3 Planes** comprising **23 Nodes**. During pre-match setup, you preview all three randomly rolled Plane Bosses and pick an **Investment Environment** (a run-wide buff whose three options refresh together). Immediately upon starting Plane 1, Season 2's **Escapade** reveals your run-long Voyage Companion. On each Plane, **Strategy Nodes** present three **Investment Strategies** that can be refreshed individually—keep in mind that selecting a **Gold** strategy raises enemy difficulty by **+3 levels**, while a **Prismatic** strategy raises it by **+6 levels**.



### Combat Rules: Why Tempo Outweighs Pure Survival

Combat inside Currency Wars reverses conventional *Honkai: Star Rail* attrition logic. Every run begins with **100 Squad HP**; failing to clear a stage reduces Squad HP, hitting **0 Squad HP** ends the match immediately, and your remaining Squad HP determines your final grade (**C to SSS**) and rank climb. Every battle enforces a strict **Action Value / turn limit**, and Boss stages additionally display a **minimum progress threshold** line on the top progress bar—missing that threshold inflicts extra Squad HP loss. Because of these timers, a slow defensive squad that never dies still loses runs if it lacks damage output.

Equally important are the **Near-Death Rules**: characters **cannot be permanently knocked out** in combat. Whenever a unit's HP hits 0, they automatically heal back a portion of their HP—**at the cost of shrinking your remaining turn limit for that fight**. Healers and shielders therefore function primarily as *turn-budget insurance* rather than traditional wipe prevention, protecting your Action Value so your carries can beat the clock.

### Economy, Interest, Star Merging, and Rank Breakpoints

**Gold Coins** govern your entire scaling curve. Income flows from battle clears, **Win Streaks** (consecutive victories increase payout bonuses), Reward Nodes, selling unwanted units, and **Interest**. At the end of each combat, you earn **+1 Gold Coin for every 10 unspent Gold Coins** saved, capped normally at **+5 Gold Coins per battle at 50 Gold**. *(While one older third-party overview cites a +3 cap, the official in-game Interest tutorial and high-rank guides confirm the standard +5 cap at 50 Gold, and specific Version 4.7 Economy Plot Armors can raise the cap to +8 Gold.)* Across a 23-node run, reaching 50 Gold within the first 4 to 6 nodes leaves 16 to 18 nodes generating +5 Interest each—roughly **80 to 90 additional Gold Coins** compared to spending down to zero every round.



Unit progression interacts directly with your Store level and rank climb. Recruiting **3 identical 1-Star copies** automatically merges them into a **2-Star** unit, and **3 identical 2-Star copies (9 copies total)** create a **3-Star** carry. Higher Experience Levels expand both your deployable squad slots and the Store's drop rate for 4- and 5-cost units, though a 3-Star low-cost unit often outperforms an unmerged 1-Star high-cost unit—particularly when wearing star-scaling gear like the reworked **Codex of Combat**. Meanwhile, when clearing your highest unlocked Standard Gambit difficulty, finishing with **70–100 Squad HP** grants **+3 ranks**, **40–69 HP** grants **+2 ranks**, and **1–39 HP** grants **+1 rank**, while failing at **0 HP** causes zero rank loss. This asymmetric risk structure makes disciplined Plane 1 saving safe even if you absorb minor early HP chips.

---

## What Changed in Version 4.7: Voyage Into the Canvas

Version 4.7 represents a ground-up seasonal reboot rather than a light balance adjustment. Whereas Season 1 rewarded forcing one item-stacked hypercarry every game (such as 1-cost Aglaea), Season 2 rewards adapting dynamically to three run-defining inputs: your opening **Escapade** companion, the **29 reworked Bonds** offered by the Store, and the **Plot Armor** opportunities before Planes 1 and 2 bosses.



### Seasonal Mechanic 1: Escapade and Backstage Tea Break

At match start, **Escapade** reveals one random **Voyage Companion** from the *Fluffy Across the Blue* comic pool—11 companions in total, as reported from the official season notice—whose passive buff lasts the entire run. Companions fall into three specialties: **Gear companions** (aiding equipment synthesis for item-hungry carries), **Resource companions** (fueling greedy economy, levels, and refreshes), and **Node companions** (altering run events or ally transformations, such as Pearliefin or Welt's black-hole ally swap). Escapade also introduces **Backstage Tea Break** stops between fights that trigger companion-themed occurrences and bonus rewards. Because a Resource companion favors slow, greedy saving while a Gear companion rewards committing to an item-dependent carry, read your Voyage Companion *before* deciding your Plane 1 direction.

### Seasonal Mechanic 2: Plot Armor ("Protagonist" System)

Immediately before the **Plane 1 Boss** and **Plane 2 Boss**, you designate one **On-Field** employee as that battle's **Protagonist** and assign them a **Plot Armor** perk (from a pool of 82 Plot Armors viewable in the in-game Plot Armor Index, per community reports). Standard runs allow **2 Plot Armor characters** total, expandable to 3 through the Phantasmoon Games *Roll-Call* rule. Certain Plot Armors also form dedicated **Plot Armor Bonds** or raise enemy difficulty (such as +8 difficulty) in exchange for high-ceiling power:

| Plot Armor Category | Confirmed Examples | Optimal Timing & Usage |
| :--- | :--- | :--- |
| **Character / Combat Buffs** | *Patricide Prince* (+35% Lucky Strike DMG, +35% extra in Encounter/Boss nodes); SPD boosters (*Walking with Wings*, *Speed Expert*, *Endfire*, *Black Hole Gravity*, *Symbiotic Battlesuit*) | Strongest before **Plane 2 Boss** (when enemy damage escalates) on your permanent carry or a SPD-driven engine like Yao Guang, Dahlia, Hanya, or Hyacine |
| **Bond Buffs** | *Destined Protagonist* (double Bonds); *Invitation* (grants 1 random Emblem matching the wearer's Bonds) | Best when 1 member short of a major Bond threshold—**warning:** rerolling *Invitation* afterward removes the granted Emblem |
| **Resource / Economy Buffs** | *Full-Attendance Base* (+2 Gold each new Node if the unit fought last battle); EXP grants; Interest cap raised to 8 Gold | Best before **Plane 1 Boss** when your board already clears safely, letting you snowball economy across Plane 2 |

Two operational constraints are easy to violate on a first run. First, **never place Plot Armor on a temporary filler unit**—selling that character immediately deletes its Plot Armor effect. Second, exercise restraint when spending Gold to refresh Plot Armor choices; veteran players rarely exceed ~5 refreshes unless rich, and the Gold-tier **Refresh Chain** Investment Strategy (3 free Plot Armor refreshes + 1 free Store refresh per Plot Armor refresh) is a strong way to fish for ideal rolls. Community reports also advise against giving **Aeon ★ Aha** Bond-granting Plot Armors, and HoYoverse deployed early bug fixes for abnormal Plot Armor behavior when Aha ascends in cost.

### Full Roster Overhaul: The 29 Bonds and Headline Reworks

Version 4.7 rebuilt all **60 employees**—reassigning costs, Bonds, On/Off-Field roles, and Empowerments—around **29 new Bonds**. Community Bond compendiums divide these into **12 Faction Bonds** (group/region teams), **11 School Bonds** (playstyle archetypes), and **6 Independent Bonds** (single-character unique traits). While full English tooltips for a handful of minor Faction Bonds (including *The Grand Restaurant*, *Girl Band*, and *Little Giant*) and remaining School Bonds are best verified in the in-game Data Bank, the primary Season 2 Bonds are confirmed as follows:

| Bond Name | Category | Confirmed Core Mechanic & Strategic Notes |
| :--- | :--- | :--- |
| **Astropolis Merchant Guild** | Faction (Economy) | Scales with **3-Star** Guild members (guides advise hitting 3× 3-Star before mid-Plane 2). Store refreshes grant EXP, each Node awards 1 free refresh, and higher tiers unlock the Treasury and VIP Special Privilege Card. Once all Guild members reach 3-Star, Store units roll random star upgrades at **1-Star prices**. Weak early; field cheap fillers to protect HP. |
| **Phantasmoon Games** | Faction (Rule-Changer) | 7 members (Sparxie, Pearl, Sunday, Evanescia, Silver Wolf LV. 999, Mortenax Blade, Ashveil). Rolls one of three match rules: **Wishpower** (post-combat ore/anomalies, bonus on Perfect Clear), **Experience** (EXP/Node + Strength/Store Lv.; at 9 members jumps Store to **Lv. 11** + large Gold payout), or **Roll-Call** (+30% Strength to strongest unit at 3, free *Imagenae: Plot Armor* at 5, +100% Strength to all Plot Armor units at 7). Primary route to 7-cost Aha. |
| **Trailblaze Silver Rail** | Faction (Economy/Summon) | Earns **Trailblaze Power** for a special store selling rare 5-cost units and high-tier equipment boxes; 4 members unlock Himeko in the Store, and spending 500 Trailblaze Power unlocks 5-cost **King Pom-Pom**. Community feedback notes its base combat damage feels weaker early than DoT. |
| **Xianzhou Fleet** | Faction (Equipment) | Upgrades members' Basic Equipment into Advanced Equipment before combat plus flat DMG Amp. Community analysis notes that at 6 members (requiring mostly low-cost units: two 1-cost, one 2-cost, two 3-cost, one 4-cost), matching basic components upgrade into the wearer's *recommended* Advanced Equipment—rewarding players who deliberately keep ≥6 basic components unmerged. |
| **Intertwined Dreamscapes** | Faction (Duo Carry) | Two chosen members perform a *Dance of Two* and attack together. Notable synergy: placing the Intertwined Dreamscape Emblem on **Anaxa** alongside **Sparkle** creates continuous SP generation and Action Advance loops. |
| **High-Cloud Quintet** | Faction (AoE) | Summons a **Quintet Joint** that strikes all enemies, providing reliable AoE damage outside individual character stats. |
| **Beast Garden** | Faction (Summon) | Builds Chimera Energy each Node to recruit character-exclusive Chimeras (fuse two to raise star level). *Caveat:* One detailed community tier review grades it C- for slow scaling and Chimera-shop RNG unless you hit early Emblems, though its roster includes strong carries like Anaxa, Hyacine, and Aglaea. |
| **Elation** | School | Season 2's intended headline archetype; pairs directly with **Aeon ★ Aha**, who empowers Off-Field Elation allies (note: Sparkle is *not* in the Elation Bond). |
| **Combo** | School | Creates a Combo tile amplifying Basic/Skill DMG and Lucky Strike; strong low-cost starter Bond (e.g., 1-cost Anaxa + Cerydra). |
| **DoT** | School | Activates at 3 members; community players report consistent, high-difficulty scaling independent of single-unit hypercarry luck. |
| **Follow-Up ATK** | School | Stacks **KO Value** on enemies and **instantly executes** them once KO Value reaches current HP—effective against high-HP bosses and high-frequency teams (including Acheron variants). |
| **Counter** | School | Designates the Counter member wearing the most equipment as **Counter King** to draw enemy attacks. |

All **6 Independent Bonds** belong to single high-impact units whose mechanics bend standard shop or team rules:

| Independent Unit | Cost Tier | Confirmed Unique Mechanic & Usage Guidance |
| :--- | :--- | :--- |
| **Aeon ★ Aha** | 4-Cost → 5-Cost → 7-Cost | *Honkai: Star Rail*'s first playable Aeon. Buying copies and building **Phantasmoon Power** ascends Aha to 5-Cost and ultimately a **7-Cost Aeon card** via Elation / Phantasmoon Games, transforming the Store into Elation-modified offerings and empowering Off-Field Elation allies with exclusive **Aha Equipment**. Commit only when copies appear naturally or Phantasmoon Games is already active; forcing Aha from behind drains Gold and HP. |
| **Jade** | 5-Cost *(was 1-Cost)* | Opens a **Black Market Store** selling rotating gear and a repeatable signature item; at 3-Star, players note she can effectively supply any Bond Emblem needed. |
| **Dan Heng • Imbibitor Lunae** | High-Flex Core | Adds a missing Bond on demand to save stalled compositions and automatically brings **Permansor Terrae** as a package unit (confirmed in community breakdowns and post-launch challenge guides). |
| **Phainon** | High-Cost Carry | Absorbs/sacrifices allied characters (preferring Chrysos Heirs) to gain massive scaling power. |
| **Ashveil** | Phantasmoon / Flex | Assigns the **Galaxy Ranger** Bond to an On-Field ally. |
| **Clara** | 5-Cost | Modifies and upgrades Svarog across the match. |

Several headline roster cost migrations also reshape early drafting: Season 1's ubiquitous 1-cost carry **Aglaea** moved up to **5-Cost** (eliminating cheap early reroll dominance), **Castor** dropped from 4-Cost to **2-Cost**, and **Xueyi** and **King Pom-Pom** enter at **5-Cost**.

### Equipment Synthesis Reset and Key Version 4.7 Items

Because Version 4.7 reset Advanced Equipment recipes, **never synthesize from Season 1 memory**—always check the confirmation preview and match items to the wearer's **Position**, **Path**, **Star Rating**, and **Attack Cadence**. Community equipment guides highlight five pivotal Season 2 pieces:

| Equipment Name | Version 4.7 Effect | Best Users & Strategic Nuance |
| :--- | :--- | :--- |
| **Anti-Spiral Step** | Stacking DMG Amplification each time the wearer uses a Basic ATK or Skill | Rapid-acting carries taking frequent turns |
| **Starfaring Boots** *(Unique)* | Substantial SPD Amplification + regenerates fixed **10% Max Energy** at the start of each turn | Ultimate-reliant carries and Energy/turn engines (such as Yao Guang fueling Aha cycles) |
| **Uncalled Mask** | Scales by **Path** rather than position: **Remembrance** gains +80% On/Off-Field Strength for wearer *and* memosprite; **Elation** gains +40% Elation and +40% Elation DMG Amp | Remembrance and Elation units in either On-Field or Off-Field slots |
| **Codex of Combat** *(Reworked)* | Base +7% SPD Amp and +7% DMG Amp; scales **3× (21%) at 2-Star** and **6× (42%) at 3-Star** | Evaluate strictly alongside Star Rating—prioritize on 2-Star and 3-Star carries |
| **Colossal Imaginated Armor** | Stacking On/Off-Field Strength whenever the wearer is attacked or spends HP (once per action) | Frontline tanks, HP-draining units, and Counter Kings |

New **Investment Strategies** also reinforce flexible play: **Equipment Liquidation** enables selling unwanted equipment, Emblems, and Wealth Gems while granting 2 Basic Weapon Boxes immediately plus 1 random basic item per Plane; **Refresh Chain** awards 3 free Plot Armor refreshes and 1 free Store refresh per Plot Armor refresh; and **Intern Development Plan** grants 1 Intern Projector (plus 2 more after 4 new Nodes) and +8% On/Off-Field Strength to 1-cost allies.

---

## Strategic Considerations, Pitfalls, and Decision Playbook

Consistent clears in *Voyage Into the Canvas*—particularly above A5 Amethyst Gold and into A8 Wealth Creator—rely on pairing disciplined auto-chess macro economy with Season 2-specific tactical awareness.

### Plane-by-Plane Execution Playbook

1. **Plane 1 (Nodes 1–9) — Read Escapade, Stabilize Cheaply, Reach 50 Gold:** Inspect your Voyage Companion before touching the Store. **Avoid spending Gold on manual Store refreshes** in Plane 1. Assemble cheap 1- and 2-cost starter Bonds that appear naturally—such as Combo (Anaxa + Cerydra), DoT, or an opening Phantasmoon Games trio (1-cost Pearl + Sparxie + 2-cost Sunday or Evanescia)—and craft usable early equipment to protect HP without rolling. Sell unused bench cards whenever doing so crosses a 10-Gold interest threshold (e.g., 19→20 or 49→50). Before the **Plane 1 Boss**, take an **Economy Plot Armor** if your squad clears comfortably so you snowball through Plane 2.
2. **Plane 2 (Nodes 10–16) — Hold 50 Gold, Pivot Into Your Core Carry:** Spend excess Gold *above* 50 on Experience Levels and measured refreshes to complete your core Bond and 2-Star/3-Star carry. If playing **Astropolis Merchant Guild**, prioritize reaching 3× 3-Star Guild members before mid-Plane 2 so the economy loop activates in time. Before the **Plane 2 Boss**—where enemy damage rises sharply—pivot to a **Combat or Bond-completing Plot Armor** on your permanent carry or key support.
3. **Plane 3 (Nodes 17–23) — Cash Out and Finalize Equipment:** Push to Level 8–10, spend saved Gold at the final Reward/Supply nodes to cap out 3-Star carries and 5-cost/7-cost pieces, and use **Disassembly Wrenches** to move every best-in-slot item onto your endgame core. If chasing a 3-Star 5-cost like **Jade**, hold unopened **5-Cost Employment Contracts** until searching for your last copy—community testing notes that contract selection ignores owned-copy pool dilution that slows down regular Store refreshes.

### Critical Pitfalls and Enemy Affix Traps

The fastest way to lose a Season 2 run is forcing a predetermined team—such as chasing Aha or a Season 1 archetype—against an incompatible Voyage Companion and hostile shop RNG, which bleeds Gold and Squad HP long before late-game scaling arrives. Build dynamically from what Planes 1 and 2 offer, and always pivot out of greed if your **Squad HP drops near 30**, at which point rolling down immediately to stabilize takes priority over preserving Interest.

Equally dangerous is overlooking **Enemy Affixes** and difficulty stacking. For instance, the **Rapid Cooling** modifier introduces a chance to **Freeze** your active character whenever 1 Skill Point is consumed—shutting down SP-spamming loops like Anaxa + Sparkle. High-difficulty Season 2 stages also feature punishing HP-draining and continuous corrosion affixes (such as Flame Reaver), which trigger Near-Death turn-limit penalties if your board lacks real sustain. Before stacking multiple **Prismatic Investment Strategies (+6 difficulty each)** or a **+8 difficulty Plot Armor**, verify that your damage scaling can still beat Boss progress thresholds.

Finally, manage Plot Armor and Basic Equipment deliberately. Never assign Plot Armor to a throwaway unit you intend to sell, and never reroll the *Invitation* Plot Armor if you want to keep its granted Bond Emblem. While slamming early Advanced Equipment generally preserves HP and Gold, **Xianzhou Fleet** is the major exception: leaving at least 6 matching Basic Equipment components unmerged across Xianzhou units is required to unlock the Bond's massive pre-combat upgrade payoff.

### Compact Decision Checklist for Beginners and AI Agents

During any Preparation Phase, evaluate the board in this strict priority order:

1. **Assess Survival State:** Check whether `Squad_HP ≤ 30` or the next node is a Plane 2/3 Boss. If yes, prioritize immediate combat power (merges, level-up deployment slot, item synthesis, Combat Plot Armor) over Gold Interest.
2. **Optimize Interest Breakpoint:** If `Squad_HP` is healthy and `Gold < 50`, check whether selling an unneeded bench card reaches the next multiple of 10 (`10, 20, 30, 40, 50`) without breaking active Bonds.
3. **Audit Positioning & Empowerments:** Verify every deployed unit obeys its **Positioning Icon** (On-Field max 4 vs. Off-Field max 6) and that flexible units occupy the zone matching their desired Character Empowerment.
4. **Audit Equipment Fit:** Confirm no On-Field gear sits wasted on an Off-Field unit, **Codex of Combat** is equipped on a 2-Star/3-Star carry, **Uncalled Mask** is placed on a Remembrance or Elation unit, and synthesis previews match Version 4.7 recipes (or stay unmerged if running 6 Xianzhou Fleet).
5. **Verify Boss & Affix Counterplay:** Inspect the upcoming Boss, its minimum progress threshold, and active Enemy Affixes (such as *Rapid Cooling*) before locking Emblems, Plot Armor, or Prismatic Investment Strategies.
6. **Leverage In-Game Tracking:** While learning the 60 reworked employees and 29 Bonds, open the **Strategy Compendium** (top-right) and click **Apply Strategy** on a build aligned with your opening recruits so the interface automatically flags target units and equipment.
