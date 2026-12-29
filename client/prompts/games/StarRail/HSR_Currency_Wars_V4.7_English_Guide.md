# Honkai: Star Rail — Currency Wars: Voyage Into the Canvas

## Version 4.7 beginner's handbook and AI gameplay reference

**Scope:** English-language client, Version 4.7 season introduced November 11, 2026.  
**Research date:** December 29, 2026.  
**Audience:** First-time players, players returning from Zero-Sum Game, and AI agents analyzing screenshots or recorded gameplay.

This is an independent practical guide, not an official game manual. It distinguishes established mechanics from recommended tactics. The current in-game tooltip, character index, and displayed probabilities always take precedence over a guide, especially after patches or when a match has special rules.

## 1. Quick start

Currency Wars combines auto-chess-style team building and economy management with Honkai: Star Rail's turn-based combat. You recruit employees (characters) during a match, combine duplicates to upgrade them, and activate team synergies called **Bonds**.

Your objective is to survive three **Planes** and their bosses while preserving **Squad HP**. You do not need to own every character in the regular game: trial versions are available.

If you remember only seven rules, remember these:

1. Field a functional team using the characters you actually receive.
2. Keep one effective damage dealer (carry) and sufficient protection/healing on the On-Field team.
3. Put employees in their intended On-Field or Off-Field position.
4. Activate useful Bond breakpoints; do not collect an arbitrary number of related characters without checking the next threshold.
5. In Standard Gambit, aim for 50 Gold Coins for full ordinary interest, unless spending is necessary to survive.
6. Buy Experience or refresh the Store according to your target character's cost tier.
7. Read the match's Escapade, Plot Armor, Investment Environment, Investment Strategies and enemy affixes. Adapt your lineup when they change the best plan.

### What's new in Version 4.7?

The season **Voyage Into the Canvas** replaces Zero-Sum Game. [1][2]

- **Escapade:** a voyage companion offers a randomized match-specific benefit.
- **Plot Armor:** before the first two Plane bosses, select a protagonist and give that employee a special effect.
- Employee costs, Bonds, positioning and Character Empowerments have been reworked.
- Equipment, advanced-item recipes, Investment Environments, Investment Strategies and enemy affixes have also changed.
- The Seasonal Advantage Layout resets; the permanent Advantage Layout is retained.

Old Zero-Sum Game team lists and regular-game character tier lists cannot be used unchanged. Even familiar characters may have new costs, roles, damage types or support abilities.

## 2. Unlocking the mode and selecting a match

1. Reach Trailblaze Level 21.
2. Open Currency Wars through the applicable adventure mission or the Interastral Peace Guide. Follow the tutorial and quest prompts. HoYoverse recommends completing Penacony's *Stranger in a Strange Land* first; Finality's Vision may allow access earlier.
3. Select the game mode and an available rank/difficulty.
4. Inspect the bosses, enemy affixes and any difficulty modifiers shown.
5. Select an Investment Environment and inspect the voyage companion's actual effect when revealed.
6. Recruit and deploy the opening team. The match begins with a small roster rather than a complete endgame lineup.

| Mode | Standard Gambit | Overclock Gambit |
|---|---|---|
| Progression | Full-length match | Fewer Nodes per Plane |
| Rank advancement | Available when clearing the eligible highest rank | Not the rank-climbing mode |
| Economy | Normal income and interest | More automatic Gold Coins/Experience; no ordinary interest |
| Main reason to play | Learn the full system, unlock higher ranks | Shorter runs, collect rewards, practice |
| Spending policy | Maintain interest when safe | Spend to improve the board; do not hoard merely for interest |

Start with Standard Gambit if learning match management or ranking up. [1][3][4]

## 3. Match progression and combat

A match progresses through three Planes. Each Plane contains several Nodes, ending with a Boss Node.

```text
Setup → Plane 1 Nodes → Plot Armor → Boss 1
      → Plane 2 Nodes → Plot Armor → Boss 2
      → Plane 3 Nodes → Final Boss → Settlement/rewards
```

### Node categories

| Node | What happens | What to consider |
|---|---|---|
| Reward | Easier fight or reward opportunity | Collect resources; check available equipment and rewards |
| Battle | Fight enemies under an action-value countdown | Current damage output, speed, survivability |
| Supply | Choose or collect characters/equipment/resources | Pick the reward that solves the team's biggest problem |
| Encounter | May offer selectable difficulty and scaling rewards | Choose the risk you can actually handle |
| Boss | End-of-Plane challenge | Strengthen the board before starting; check progress requirements |

Special companion effects and seasonal mechanics can alter Nodes. Not every Node type must appear at every rank.

### Squad HP is NOT character HP

- Squad HP represents the health of the entire run. A normal run starts with up to 100, but rank modifiers and affixes may reduce the starting value.
- Individual combatants have their own HP, shields, healing and defeat/revival mechanics.
- A fight is won by clearing its objective within the countdown. Failing a combat Node costs Squad HP.
- Some Encounter and Boss Nodes have minimum progress requirements; falling short can impose additional losses or affect rewards.
- The run ends at zero Squad HP unless an explicitly applicable protection mechanic intervenes.
- Character knockouts can impose action-value/time penalties even if the character returns. Read the current combat rules and rank effects.

A party that can survive indefinitely but cannot clear enemies before the counter expires is not strong enough for this mode.

The remaining Squad HP is relevant to rank advancement. For a successful Standard Gambit clear at the applicable highest rank, the normal advancement thresholds are:

| Remaining Squad HP | Rank increase |
|---|---:|
| 70 or more | +3 |
| 40–69 | +2 |
| 1–39 | +1 |

Failing a challenge does not lower the current rank. Follow the UI if a rank cap or additional condition applies. [5]

### Combat controls

On-Field employees use normal HSR combat controls: Basic ATK, Skill, Ultimate, target selection, and other available character-specific actions. Auto-Battle can be used when the stage allows it.

Off-Field employees generally act or support automatically through their special mechanics. Their exact behavior depends on Character Empowerment.

For beginners, use Auto-Battle to learn how the team works, but check whether auto wastes resources, attacks an unhelpful target, uses important Ultimates at the wrong time, or fails to handle boss mechanics. Manual play may improve difficult fights.

After a battle, inspect clear time/remaining action value, progress, damage contribution, character knockouts, and Squad HP changes before spending more resources.

## 4. Preparation screen and controls

The preparation phase is where most important decisions occur. Exact button positions depend on resolution, device and UI version.

| Screen region / interface | Information or action |
|---|---|
| Status panel | Squad HP, Plane/Node, rank, and current modifiers |
| Gold and Level/Experience | Available currency, current level, XP progress |
| Bond list | Count for each active or potential Bond; inspect tooltip for breakpoints |
| On-Field Area | Units actively fighting on the normal battlefield |
| Off-Field Area | Units providing their off-field actions/effects |
| Waiting Area (bench) | Owned but not currently deployed employees and sometimes reward objects |
| Store | Available recruits, cost, refresh, lock |
| Equipment inventory | Unequipped items, consumables, crafting options |
| Strategy Compendium | Recommended or shared lineup plans and associated items |
| Battle button | Commit the prepared team and begin the fight |

### Common PC mouse operations

| Operation | Procedure | Verification |
|---|---|---|
| Recruit employee | Open Store and click the desired card | Check gold and roster; automatic merging may occur |
| Deploy | Drag a card from Waiting Area into a vacant position | Check available slots, positioning and Bond changes |
| Move or swap | Drag the employee between legal slots or back to Waiting Area | Check the final board |
| Sell | Drag an unwanted employee to the Sell target displayed while dragging | Confirm correct employee and gold gained |
| Refresh Store (reroll) | Click Refresh; consumes the displayed cost or a free refresh | Read all new offers and remaining gold |
| Lock Store | Toggle Lock to keep the offered recruits for the next Node | Verify lock indicator |
| Gain Experience | Use the Experience purchase control | Check XP, level, slots and new Store odds |
| Inspect employee | Select the card or its detail indicator | Read stars, cost, Bonds, role and Character Empowerment |
| Inspect equipment | Select/hover an item; open recipe list if needed | Check exact stats, triggers, effect and eligible targets |
| Equip | Drag an item onto the intended employee | Verify slot and item effect |
| Synthesize | Combine compatible basic equipment; read preview and confirm when prompted | Verify recipe and target before irreversible action |
| Remove equipment | Apply the available Disassembly Wrench to the employee | Check whether it is reusable or consumed |
| Use consumable | Click or drag onto the eligible target, depending on tooltip | Check effect, remaining quantity, capacity |
| Apply strategy | Open Strategy Compendium, select a suitable plan, use Apply Strategy | Desired recruits/equipment are highlighted |
| Start battle | Click Battle when preparation is complete | Check no pending reward, selection or required deployment |

The Store normally updates when the next preparation phase begins. Manual refresh costs **2 Gold Coins** under ordinary rules; special effects can grant free or discounted refreshes. Locking prevents the normal next-Node refresh. [6]

If the Waiting Area is full, you may be unable to buy another card unless it immediately merges or the game allows another exception. Sell or deploy genuinely expendable units rather than discarding a key pair by mistake.

## 5. Employees: cost, stars, ownership, position

Do not confuse these three independent concepts.

| Attribute | Meaning |
|---|---|
| Cost tier (1–5) | Recruitment price and Store availability in Currency Wars |
| Star rating (typically 1–3) | Upgrade level within this match |
| Normal account rarity, Eidolons and build | Regular HSR progression, distinct from Currency Wars star rating |

The mode provides trial characters if you do not own them. Account builds can matter; use actual character statistics and empowerment details rather than assuming identical performance across accounts.

### Upgrading stars

Three identical employees at the same star rating normally merge automatically into the next star rating.

```text
3 × 1-star → 1 × 2-star
3 × 2-star → 1 × 3-star
9 × 1-star equivalents → 1 × 3-star
```

| Cost per copy | Direct purchase total for 2-star | Direct purchase total for 3-star |
|---:|---:|---:|
| 1 | 3 | 9 |
| 2 | 6 | 18 |
| 3 | 9 | 27 |
| 4 | 12 | 36 |
| 5 | 15 | 45 |

These totals exclude refresh costs and ignore free copies, special effects and exceptional upgrade rules. Some employees have unusual mechanics or higher star limits. Read their details.

A pair (two copies) is a valuable opportunity for a near-term upgrade. A three-star cheap carry can outperform an undeveloped expensive recruit. Do not insist on upgrading every support to three stars.

### Positioning

- **On-Field:** generally fights directly and can be targeted by enemies. A normal formation supports up to four.
- **Off-Field:** normally provides passive or automatic support/actions from a separate area; generally not directly targeted. A normal level-10 board supports six Off-Field employees.
- **On/Off-Field:** can use intended abilities in either position; the effects may differ.

The active lineup size normally follows the Store/Experience Level, with special effects able to grant extra capacity. Character Empowerment is position-dependent; moving a unit to the wrong area can disable its key contribution even if its Bond still counts.

The Waiting Area is not the deployed team. Do not count waiting units as active Bond members unless an explicit special effect says otherwise. [3][7]

## 6. Gold Coins, income, and interest

Gold Coins are match-local resources. Spend them on recruitment, Store refreshes, Experience, Plot Armor refreshes and applicable special shops.

Ordinary income comes from Nodes, rewards, win streaks, selling units and certain Investment Strategies or Bonds. Inspect the reward breakdown to learn what generated your income.

### Standard Gambit: interest

Under ordinary rules, every 10 unspent Gold Coins grants 1 interest coin per qualifying Node, capped at 5.

```python
standard_interest = min(5, gold_at_interest_settlement // 10)
```

| Gold held | Ordinary interest |
|---:|---:|
| 0–9 | 0 |
| 10–19 | 1 |
| 20–29 | 2 |
| 30–39 | 3 |
| 40–49 | 4 |
| 50+ | 5 |

An Investment Strategy or other special rule can modify the interest cap, trigger or even disable it. Overclock Gambit normally does not pay interest. Check the actual rule rather than applying the formula universally.

### Spending policy

- Early: buy useful units and pairs, avoid unnecessary paid refreshes, and aim for 50 Gold Coins when the board is stable.
- Midgame: use surplus above 50 to level or strengthen your carry. Preserve immediate win streaks and Squad HP where possible.
- Late: spend down savings when a meaningful upgrade is available or the final fight is near.
- Emergency: if the next fight threatens the run, spend for actual power now. A perfect interest balance is worthless after elimination.

Example: At 53 gold, a 4-cost purchase leaves 49. It costs one ordinary interest coin on the next qualifying settlement versus holding 50. If the purchase completes a two-star carry or a critical Bond, that immediate gain may justify it. Conversely, buying an irrelevant unit just because it is cheap may not.

The secondary benefit of winning early is maintaining income and conserving Squad HP. Do not deliberately lose only to preserve an arbitrary gold target. [3][8]

## 7. Experience, Store levels and probability

Levels determine both deployment capacity and the mix of costs available in the Store. Experience comes from progression and purchases.

The following base probability table is documented in English community references for the season. Percentages are for a **single Store slot's cost tier**, not a guaranteed chance to obtain a particular employee. The 4.7 release tutorial confirms higher costs become more common as level increases. The table is corroborated by a later same-season 4.8 guide; verify on the actual 4.7 board before relying on it programmatically. [9][10][11]

| Level | Cost 1 | Cost 2 | Cost 3 | Cost 4 | Cost 5 |
|---:|---:|---:|---:|---:|---:|
| 3 | 100% | 0% | 0% | 0% | 0% |
| 4 | 65% | 25% | 10% | 0% | 0% |
| 5 | 45% | 33% | 20% | 2% | 0% |
| 6 | 30% | 40% | 25% | 5% | 0% |
| 7 | 19% | 30% | 40% | 10% | 1% |
| 8 | 18% | 25% | 32% | 22% | 3% |
| 9 | 15% | 20% | 25% | 30% | 10% |
| 10 | 5% | 10% | 20% | 40% | 25% |

### When to refresh versus level

| Carry cost | Practical target level for paid refreshes | Why |
|---|---|---|
| 1 | Early levels, often 4–5 | Many low-cost offers while still having enough team slots |
| 2 | 6 | 40% two-cost rate |
| 3 | 7 | 40% three-cost rate |
| 4 | 8 or 9; 10 if affordable | Faster access at 8; higher odds at 9–10 |
| 5 | 9–10 | Very rare below 9 |

Aiming for the most probable level is not the same as automatically staying there forever. Consider the time left, missing copies, gold reserves, XP cost, available team slots and immediate power.

- A low-cost reroll lineup deliberately delays leveling to finish its carry.
- A high-cost lineup uses a cheap temporary carry and levels sooner.
- A flexible plan can switch carries if the expected upgrade becomes too expensive or the Store delivers a better opportunity.

### Probability for AI planning

Do not interpret a 25% five-cost rate as a 25% chance of rolling Jade. Several employees share the tier, and availability can depend on the remaining pool and modifiers.

If a hypothetical independent slot has target-specific probability p, then the approximate chance of at least one copy over n slots is:

```text
1 - (1 - p)^n
```

This is only an approximation. A real Store can draw from a changing finite pool, so use observed probabilities and inventory where known. Do not assume independence, exact pool sizes, or uniform distribution without verification.

Before spending, compute a maximum budget. For example, 67 gold with a 50 reserve gives 17 spendable gold; reserving 4 for a target employee leaves 13 for up to six ordinary paid refreshes, not counting free refreshes or income.

## 8. Bonds and lineup design

A Bond is a team trait activated by deploying enough eligible employees or satisfying its special condition.

- **Faction Bonds:** affiliations such as Xianzhou Fleet, Trailblaze Silver Rail and Astropolis Merchant Guild.
- **School Bonds:** playstyles such as DoT, Combo, AoE ATK, Follow-up ATK, Break, Heal, Counter, Summon, Energy and Elation.
- **Independent Bonds:** special employee-specific mechanics, such as Jade's Black Market Manager.

An employee can belong to several Bonds. Check the complete tooltip: some Bonds use unconventional thresholds, special shops, items, summons or match-specific rules, not simply a linear damage bonus.

### Beginner example: Xianzhou Fleet + DoT

Here are five employees from the Canvas season, using English names and cost tiers. [12]

| Employee | Cost | Suggested position for this example | Relevant Bonds |
|---|---:|---|---|
| Guinaifen | 1 | On-Field | Xianzhou Fleet, DoT |
| Lingsha | 1 | On-Field | Xianzhou Fleet, Heal, AoE ATK |
| Yunli | 2 | On-Field | Xianzhou Fleet, Counter |
| Hysilens | 2 | On-Field or Off-Field as appropriate | DoT |
| Natasha | 2 | Off-Field | DoT, Heal |

If all five are deployed, the examples give a basic Xianzhou Fleet breakpoint (3 members toward the next 4-member tier) and the first DoT breakpoint (3 members). Guinaifen connects the two. Heal may additionally contribute depending on the displayed Bond rules. This example is illustrative, not a compulsory final composition. Check the positioning icons and actual Character Empowerments.

For a smaller board, use Lingsha + Guinaifen for the first Fleet breakpoint, or Guinaifen + Black Swan + Hysilens/Natasha for a cheap DoT opening. Fill in enough active battle roles.

### Common Canvas directions

| Bond or build | Example employees | What to evaluate |
|---|---|---|
| Xianzhou Fleet | Guinaifen (1), Lingsha (1), Yunli (2), Feixiao (3), Xueyi (5) | Number and type of equipped items, Fleet effects, sustained damage |
| DoT | Black Swan (1), Guinaifen (1), Hysilens (2), Natasha (2), Jiaoqiu (3), Serval (4), Kafka (5) | DoT application, detonation, current breakpoints and survival |
| Combo | Anaxa (1), Cerydra (1), Sunday (2), Bailu (2), Jingliu (3), Aglaea (5) | Action frequency, repeated attacks, carry-specific effects |
| Trailblaze Silver Rail | Welt (1), March 7th (The Hunt) (1), Sunday (2), Trailblazer (3), Himeko • Nova (4) | Special resources/shop purchases, long-term growth |
| AoE ATK | Welt (1), Lingsha (1), The Herta (2), Acheron (4), Mortenax Blade (4), Jade (5) | Damage against groups, carry scaling, ability triggers |
| Elation | Sparxie (1), Sparkle (2), Yao Guang (3), Silver Wolf LV.999 (3), Aeon ★ Aha | Elation-specific mechanics and Aha equipment; read the variable rules |
| Break | Boothill (1), Fugue (1), Firefly (2), Rappa (3), The Dahlia (3), Xueyi (5) | Toughness damage, weakness handling, enemy delays |

These are starter and transition ideas, not complete rosters. They are based on the Canvas-season English Bond summaries and early-game guide. Verify position, tier, names, thresholds and exact effects in the game before spending. [12][13]

### Special Bonds and shops

Some Bonds supply resources instead of, or in addition to, direct combat effects. For example, **Astropolis Merchant Guild** rewards certain upgraded employees, **Trailblaze Silver Rail** has its own resource/shop, and **Phantasmoon Games** may operate differently from match to match. A high-cost employee such as Jade may unlock a special shop through an Independent Bond.

An AI agent should recognize special shop buttons, balances, available inventory, and any restrictions. Do not assume all purchases use ordinary Gold Coins.

### Vertical versus horizontal Bonds

- Vertical: concentrate on one Bond, reach its high breakpoint, and exploit the main carry.
- Horizontal: activate several smaller Bonds whose combined effects support the whole lineup.

Neither is always superior. Compare the actual additional effect of the next breakpoint, the strength of employees occupying slots, and whether you need sustain.

**Emblems** can add a Bond to an employee who does not normally belong to it, allowing unusual combinations or high breakpoints. Many recipes involve a Red Gem or Blue Gem and basic equipment. Use the current recipe list rather than remembering an old season's recipe. [14]

Do not assume two deployed copies of the same employee add two distinct Bond members. Inspect the updated Bond count after deployment, and use Emblems/Plot Armor only when their current text actually changes the count.

## 9. Equipment and consumables

Currency Wars equipment is a separate match-local system from the normal Relic and Light Cone setup.

- Basic equipment provides stats.
- Combining two basic items normally creates an advanced item with an additional effect.
- A character ordinarily has three equipment slots.
- Special equipment and employee mechanics can alter normal rules.

### How to choose equipment

1. Identify your current damage carry and likely final carry.
2. Read the character's positioning and Character Empowerment.
3. Read the equipment trigger and its actual recipient (holder, allies, summons, or enemy).
4. Use the in-game recommended equipment and crafting previews as starting points.
5. Equip impactful items early if they prevent loss; transfer them later when removal is possible.
6. Protect key components for a needed recipe, but do not let usable items sit idle for many fights.

| Carry type | Effects worth looking for |
|---|---|
| Repeated-action / Combo | Speed, action advance, repeated-attack scaling |
| Ultimate-focused | Energy/Ultimate frequency and compatible damage buffs |
| DoT | Application, detonation and DoT amplification |
| Break | Break effects and toughness reduction |
| HP / Counter | HP scaling, healing, getting hit or reflecting damage |
| Sustain/support | Healing/shielding, action frequency, and teamwide utility |

Aim for a well-equipped main carry before polishing every other character. Exceptions exist for equipment-sharing or Bond mechanics that specifically reward widely distributed items.

### Inventory rules

- **Disassembly Wrench:** removes equipment for reassignment. Check whether it is consumable or reusable and whether an item is locked.
- **Staff Projector:** creates a one-star duplicate of an eligible employee. The ordinary version may have a cost-tier restriction; read the tooltip.
- A more powerful duplicate item may allow higher-cost targets. Do not use it on a cheap unit without a compelling immediate reason.
- **Emblem:** adds a Bond to an eligible employee. Inspect before crafting or equipping.
- Capacity-increasing items may let you exceed the normal team size. Verify the resulting capacity shown.
- Special equipment boxes, recipe items and upgrade consumables have separate effects.

A duplicate item is especially valuable when one missing copy completes a major star upgrade. It is not a method for directly setting an arbitrary star rating.

## 10. Seasonal mechanic: Escapade

At the beginning of a match a voyage companion from *Fluffy Across the Blue* is randomly revealed. Its associated effect can change the run's resources, equipment access or Node behavior. [1]

For a human or AI:

- Record both the companion name **and the exact effect**.
- Read subsequent event choices; do not identify the effect by portrait alone.
- Resource-heavy benefits can favor leveling and expansion.
- Equipment-heavy benefits can favor carries with strong item scaling.
- A changed Node rule can affect the planning timeline.
- Some choices may trade one resource for another; inspect the cost.

A companion is a planning input, not necessarily a reason to force a particular lineup from the first Node.

## 11. Seasonal mechanic: Plot Armor

Before the bosses of Planes 1 and 2, a protagonist is selected from eligible deployed employees. Plot Armor gives a powerful match-specific effect. Normally there are two such opportunities; special rules may provide additional ones. [1]

The choices may include:

- improving an employee's damage, speed, repeated actions, or ability triggers;
- improving the Bond count or granting equipment/Emblems;
- offering Gold Coins, temporary equipment, or another economic benefit.

### Selecting a good protagonist

1. Read both candidates, including requirements, limitations and enemy difficulty increases.
2. Identify the eligible employee who actually benefits: an Energy effect may be wasted on a unit using another resource system.
3. Prefer a carry or support you expect to keep, unless the effect is useful immediately or clearly designed for a transition.
4. Evaluate the impending boss, not just the long-term theoretical reward.
5. Refresh only if the expected improvement warrants losing the Gold Coins. Respect the displayed refresh price.
6. Confirm and recheck the affected employee, new stats, Bond count and enemy difficulty.

Do not repeatedly refresh in pursuit of a perfect option if an adequate one lets you survive. If an effect raises enemy difficulty substantially, the extra power may not compensate.

If the Advantage Layout or special items provide a way to reselect or reassign Plot Armor, inspect its exact rules and use it strategically. Never assume the buff automatically transfers when selling a protagonist.

## 12. Investment Environment, Investment Strategies and Advantage Layout

| System | Scope | Decision |
|---|---|---|
| Investment Environment | Selected at match start; whole-run rule | Choose one that fits risk tolerance, available resources and early lineup |
| Investment Strategy | Additional options presented during a run | Choose the strongest *relevant* effect, factoring in difficulty |
| Escapade | Seasonal companion effect | Read actual benefit and adapt |
| Plot Armor | Protagonist-focused seasonal buff | Select recipient, evaluate trade-offs and possible refresh |
| Advantage Layout | Progress across matches | Unlock useful persistent and seasonal bonuses |

Evaluate early income/Experience/free refreshes separately from immediate combat strength. A benefit that grants 2 coins over each of the next 10 Nodes yields 20 future coins if its condition is fulfilled; the same benefit with two Nodes remaining yields only 4.

At higher ranks, some powerful Investment Strategies and Plot Armor choices increase enemy difficulty. Inspect the actual increase and decide if your board can compensate.

Permanent Advantage Layout unlocks persist between seasons; the Seasonal Advantage Layout is reset and replenished using the new season's resources. [1]

## 13. Practical match plan

This is a flexible **high-level carry** baseline for Standard Gambit, not a script to follow blindly.

| Stage | Main objectives | Typical actions |
|---|---|---|
| Plane 1 | Survive, establish economy, find carry direction | Buy cheap useful pairs; activate early Bonds; prioritize usable equipment; avoid excessive rerolls; work toward 50 gold; select first Plot Armor |
| Plane 2 | Establish core lineup | Approach levels 7–8 if pursuing costly units; upgrade carry; unlock meaningful Bond breakpoints; improve protection and select second Plot Armor |
| Plane 3 | Complete final board | Approach levels 9–10 if useful; obtain higher-cost support/carry; spend on upgrades; use relevant consumables; prepare for final boss |

For cheap reroll carries, finish the relevant star upgrade at a suitable Store level before rushing higher. For expensive carries, use a temporary unit equipped for the transition.

**When to pivot:**
- The intended carry has not appeared, but a different compatible carry has several copies.
- The available equipment fits a different damage type.
- An Emblem, Investment Strategy, Escapade effect or Plot Armor makes another Bond much stronger.
- An enemy affix severely counters the intended lineup.
- The current board cannot survive the required transition.

Preserve shared support units, valuable pairs and equipment continuity. Avoid selling a strong temporary carry before its replacement is ready.

### Enemy affixes and difficulty

Inspect affixes before each run and major fight. Examples of English names discussed in the 4.7 early-game guide include **Squad Life Assassin**, **Time Assassin**, **Heavy Footfall**, and **Corrosion: Follower Enhancement**. [13]

Read effects directly: some threaten Squad HP, consume limited action value, interfere with turn frequency, or introduce enemies that demand a specific response. Determine whether the solution is more damage, a different damage type, speed, protection, manual targeting, a lower Encounter difficulty or a different lineup.

Do not recommend a harder Encounter merely because its reward is bigger. Estimate survival and the remaining Squad HP budget first.

### Before pressing Battle

- All intended employees are actually deployed; available slots are filled when useful.
- On-Field carries and sustain are in legal positions; Off-Field support is properly placed.
- Relevant Bond thresholds are active.
- Items are allocated or deliberately reserved.
- Necessary consumables/rewards have been used or consciously saved.
- Gold balance and next interest are acceptable for the mode.
- Boss/Encounter rules and current enemy affixes have been checked.
- The Store is locked only if preserving its current offers is valuable.
- Necessary Plot Armor/Investment selections are confirmed.

## 14. Troubleshooting and common errors

| Symptom | Possible cause | What to inspect |
|---|---|---|
| Many surviving characters, but timeout | Low damage per action or insufficient action frequency | Remaining action value, carry upgrades, item triggers |
| Front line collapses | Missing/weak sustain, unsuitable position, enemy pressure | Healer/shielder, stars, targeting, defense |
| Strong roster displayed, weak fight result | Wrong positions or untriggered Character Empowerments | Employee detail and position icons |
| Cannot find carry | Store level does not favor its cost; pool/availability; poor luck | Cost odds, existing copies, remaining gold and refreshes |
| Gold runs out | Excessive refreshes, unnecessary purchases, lost interest | Income breakdown, gold threshold, unused bench |
| Cannot activate highest Bond | Insufficient distinct eligible members or capacity | Emblems, extra slots, special Bond conditions |
| Item not useful | Trigger does not fit normal attack/Skill/Ultimate or the carry's damage type | Exact tooltip and holder |
| Sudden difficulty spike | High-quality strategy penalty, affix, tougher Plane or Encounter | Enemy difficulty modifiers |
| No interest in shortened mode | Overclock Gambit | Spend for combat, not interest |
| Old guide says a unit is cheap | Wrong season | Current Canvas employee details |

## 15. AI agent reference: state representation

For an agent that reads screenshots, video frames, game tooltips or user-provided state, the most important step is **reliable observation before decision-making**.

Record the following fields each time the board changes. This is an example of a minimal machine-readable state, not an actual match snapshot.

```json
{
  "version": "4.7",
  "season": "Voyage Into the Canvas",
  "mode": "Standard Gambit",
  "plane": 2,
  "node": "unknown",
  "phase": "preparation",
  "rank": null,
  "squad_hp": 83,
  "gold": 63,
  "level": 7,
  "xp_current": null,
  "xp_next": null,
  "interest_cap": 5,
  "free_refreshes": null,
  "store_locked": false,
  "capacity": {"total": 7, "on_field_max": 4, "off_field_max": 6},
  "employees": [
    {
      "id": "owned_example_1",
      "name": "Acheron",
      "cost": 4,
      "stars": 1,
      "position": "on_field",
      "equipment": [],
      "bonds": ["AoE ATK", "Intertwined Dreamscapes"]
    },
    {
      "id": "owned_example_2",
      "name": "Acheron",
      "cost": 4,
      "stars": 1,
      "position": "waiting_area",
      "equipment": [],
      "bonds": ["AoE ATK", "Intertwined Dreamscapes"]
    }
  ],
  "store": [
    {"slot": 0, "name": "Acheron", "cost": 4, "stars": 1}
  ],
  "observations_complete": false,
  "bonds": [],
  "equipment_inventory": [],
  "consumables": [],
  "investment_environment": null,
  "investment_strategies": [],
  "escapade": {"companion": null, "effect_text": null},
  "plot_armor": [],
  "enemy_affixes": [],
  "enemy_difficulty": null,
  "next_node_type": null,
  "last_battle": null,
  "uncertainties": ["Other employees and store slots not captured"]
}
```

Use stable IDs for individual cards where possible. Two cards with the same character name are different owned objects; after an automatic merge, their old IDs cease to represent separate cards.

Track observed copies by one-star equivalents (1, 3, 9 under the standard merge system). Distinguish account Eidolons, cost tier, and star rating.

For each observed value, optionally store source frame/time, confidence and tooltip text. Null means unknown, not zero. Empty arrays in a partial observation do not prove that no items exist. Never invent an unseen Store offer or missing tooltip.

### State transitions

Recognize these screen states rather than treating every frame as the same shop screen:

```text
HOME / MODE_SELECT / RANK_SELECT
→ MATCH_SETUP / ENVIRONMENT_SELECT / ESCAPADE_REVEAL
→ PREPARATION / STORE / CHARACTER_DETAIL / EQUIPMENT_DETAIL
→ SUPPLY_SELECT / REWARD_SELECT / INVESTMENT_SELECT / PLOT_ARMOR_SELECT
→ COMBAT / COMBAT_RESULT
→ NEXT_NODE / PREPARATION ... → MATCH_SETTLEMENT
```

Modal dialogs can appear within any phase. A selected or dimmed button may not mean the action succeeded. Wait for the new UI state, then update the model.

## 16. AI decision policy

Primary goal: complete the match with the highest practical Squad HP for the selected objective. Secondary goals: rank advancement, resource efficiency, rewards, or a user-specified Bond challenge. A rank push is different from farming an easy weekly clear; choose the policy accordingly.

### Per-Node planning loop

```text
OBSERVE and validate UI state
  → inspect current objectives, rank, affixes and imminent Node
  → evaluate immediate combat risk
  → choose next power target (star / Bond / slot / equipment / sustain)
  → enumerate legal candidate actions
  → compute costs, balance, expected interest and resulting board
  → prioritize the most valuable immediate or long-term upgrades
  → take one action (or a verified batch with no uncertain transitions)
  → observe again and reconcile automatic merges, rewards and costs
  → repeat until the preparation checklist passes
  → battle; analyze result; update strategy
```

### Candidate action types

| Action | Preconditions to verify | Expected postcondition |
|---|---|---|
| Buy | Card present; sufficient gold; bench space/merge | Gold reduced, card acquired or merged |
| Sell | Correct owned card; not essential; understand equipment consequence | Card removed and gold increased |
| Deploy/move | Legal target position/capacity | Actual slot and activation updated |
| Refresh | Correct phase; free refresh or sufficient gold | New Store offers; spend recorded |
| Lock | Useful offer worth holding | Lock status changed |
| Buy XP | Affordable; desired level/capacity increase | XP/level updated; check new odds |
| Equip | Compatible item and available slot | Item assigned to intended holder |
| Craft | Confirmed recipe, desired effect, sufficient ingredients | Correct advanced item produced |
| Use consumable | Eligible item/target and capacity | Observed effect and reduced quantity as appropriate |
| Select reward/Plot Armor/strategy | Exact effect and cost/offered choices known | Chosen option applied; difficulty/board/other state updated |
| Start battle | Board ready; no unresolved modal or required choice | Combat phase begins |

Prefer reversible actions and cheap observations first. Confirm expensive or irreversible choices, especially selling a starred carry, crafting a rare component, using an irreplaceable duplicator, or replacing Plot Armor.

### Priority logic

1. Avoid imminent elimination.
2. Secure powerful immediate upgrades (especially a completed carry star, essential Bond breakpoint, or missing sustain).
3. Keep healthy economy in Standard Gambit when safe.
4. Build toward a feasible carry and final board, not a predetermined perfect build.
5. Evaluate special match rules and item opportunities.
6. At the final fight, prioritize combat value rather than unneeded future interest.

Score alternatives by marginal team benefit rather than displayed character power alone. Useful factors include per-action damage, action count, survival, ally buffs, Bond effects, slot opportunity cost, probability of finishing a star upgrade, future income, and the next enemy's mechanics.

### Example decision

State: Standard Gambit, Plane 2, level 7, 63 gold, two one-star copies of Acheron already owned, a third 4-cost copy visible.

Recommended: buy Acheron for 4 gold. If the ownership data is correct and the normal merge rule applies, this completes a two-star Acheron and leaves 59 gold. Ordinary maximum interest is retained. Re-observe the merge, verify On-Field positioning and equipment, then evaluate additional actions. No refresh is needed to find the third copy because it is already visible.

Alternative: if Acheron is incompatible with your present build and the two copies were being held speculatively, evaluate the cost of the pivot before purchasing. The example illustrates a strong immediate upgrade, not an obligation to buy every pair.

### Action output format for a human-supervised agent

```yaml
objective: "Survive the next Node and preserve income"
observed_state:
  plane: 2
  mode: Standard Gambit
  gold: 63
  level: 7
  squad_hp: 83
recommended_actions:
  - action: buy
    target: "Acheron"
    cost: 4
    expected_result: "Merge to 2-star, remaining gold 59"
    reason: "Major immediate upgrade; retain ordinary maximum interest"
  - action: inspect
    target: "Acheron's position, equipment and updated Bond list"
stop_conditions:
  - "If the offer is no longer visible"
  - "If the purchase cost or ownership is different"
  - "If automatic merge did not happen"
uncertainty: "Other board and enemy details are not yet captured"
```

When information is missing, request the relevant screenshot or tooltip rather than claiming a guaranteed outcome. This policy is for analysis or human-supervised advice; automated input and third-party software may be restricted by game rules. Check the game's terms before automating gameplay, and do not bypass protections.

## 17. Recording gameplay for AI analysis

A combat-only recording is insufficient to diagnose most Currency Wars mistakes. Capture the entire preparation-to-result loop, preferably at a resolution where English text is legible. Use the following checklist if recording with OBS Studio or another capture method:

- [ ] Mode, rank, starting enemy affixes and Investment Environment.
- [ ] Escapade reveal and its complete tooltip, including later companion events.
- [ ] Each Node's preparation board, gold, XP/level, Squad HP and Store.
- [ ] Each employee's identity, star rating and position.
- [ ] Relevant Bond breakpoints and detailed Character Empowerments.
- [ ] Equipment inventory, crafting previews and confirmed allocations.
- [ ] Store transactions, purchases, refreshes and automatic star upgrades.
- [ ] Investment Strategy and Plot Armor candidate tooltips before selection.
- [ ] Encounter difficulty choice and boss requirements.
- [ ] Combat progress/countdown, results and damage contributions when available.

Pause briefly on important tooltips. Record enough frames after each action to confirm its effect. Avoid obscuring the UI with overlays. A still image of the preparation board plus separate detail screenshots can be sufficient for step-by-step advice.

To analyze a loss, trace backward: was it caused by combat execution, bad positioning, weak carry, inactive Bond, lack of equipment, unsuitable affix matchup, poor leveling timing, or earlier overspending? The last combat frame alone rarely answers this.

## 18. Data that a more advanced AI should maintain

For a game-specific knowledge base, separate relatively static data from observed run state.

| Data table | Suggested fields |
|---|---|
| Employees | Season, canonical English name, cost, positioning, Bonds, Character Empowerment, special upgrade rules |
| Bonds | Type, members, thresholds, effect text, special resources/shop, exceptions |
| Equipment | Name, basic/advanced/special, ingredients, stats, triggers, eligibility, effect |
| Consumables | Name, eligible targets, effects, quantity/consumption, restrictions |
| Escapade | Companion, possible distinct effects, event choices, timing |
| Plot Armor | Effect, eligible recipient, costs, penalties, unlock/timing, transfer rules |
| Investment Environment/Strategy | Effect, trigger, duration, enemy difficulty changes |
| Opponents/affixes | Exact English text, effects, applicable rank, counters |
| Progression | Level odds, XP costs, rank rules, Node schedules, mode-specific income |

Use version and season keys. Preserve exact in-game names and descriptions separately from normalized tags such as `damage_over_time` or `on_field`. Do not silently combine the Zero-Sum Game and Canvas employee data.

For optimization, record runs and compare decisions against outcomes. Avoid learning a universally fixed build solely from one unusually lucky winning run.

## 19. Rewards and ongoing progression

Currency Wars awards weekly points, Ascension Points/Level rewards, rank milestones, Bond Link challenges, collection rewards, Startup Guide and Expected Profit mission rewards. The season announcement specifies a weekly reset on Mondays at 04:00 server time. [1]

Check the reward panel to choose your objective. Rank challenges, Bond achievements and weekly reward collection may need different lineups or modes. Permanent Advantage Layout bonuses can make subsequent runs easier, while seasonal unlocks may need to be earned again.

## 20. English terminology reference

| In-game English term | Meaning for a player/agent |
|---|---|
| Currency Wars: Voyage Into the Canvas | Current season title introduced in 4.7 |
| Standard Gambit / Overclock Gambit | Full/shorter match modes |
| Plane / Node | Major stage / individual segment |
| Squad HP | Run-level survival resource |
| Gold Coins | Match currency |
| Store / Refresh / Lock | Recruitment interface / reroll / retain offers |
| Experience / Level | Capacity and Store progression |
| Employee / Character Empowerment | Recruitable character / mode-specific ability |
| On-Field / Off-Field / On/Off-Field | Active battlefield / back-area role / dual-position employee |
| Waiting Area | Undeployed cards (bench) |
| Bond / Bond Tracking | Team synergy / highlight desired trait |
| Emblem | Equipment that grants an additional Bond |
| Escapade / voyage companion | Seasonal companion and special effect |
| Plot Armor / protagonist | Seasonal targeted character buff |
| Investment Environment / Investment Strategy | Match-wide starting rule / selected run perk |
| Advantage Layout / Seasonal Advantage Layout | Persistent and seasonal account progression |
| Strategy Compendium / Apply Strategy | Lineup reference and highlighting feature |
| Enemy affix | Enemy rule/modifier |
| Ascension Points / Bond Link / Expected Profit | Progression and challenge rewards |

## 21. Sources and verification notes

Sources were researched in English. The first two are official HoYoverse publications. Gachabase is an independent mirror of game tutorial text; community guides supply practical advice, not official guarantees. Some core mechanics predate Version 4.7; they are included where corroborated by Canvas-season sources. Later same-season references are labeled accordingly.

1. [HoYoLAB — A brand-new season of "Currency Wars: Voyage Into the Canvas" is here!](https://www.hoyolab.com/article/47271769?lang=en-us) — official 4.7 introduction, new mechanics, eligibility, seasonal reset, rewards.
2. [HoYoLAB — Version 4.7 "Now, Lay Laughter to All Stars" Update Details](https://www.hoyolab.com/article/47394097?lang=en-us) — official patch scope.
3. [Prydwen — Currency Wars guide](https://www.prydwen.gg/star-rail/guides/currency-wars) — general UI, team management, Store, economy and controls; portions predate the Canvas season (do not use its obsolete biweekly reward schedule).
4. [Gachabase — Overclock Gambit: Rules](https://hsr.gachabase.net/tutorials/currency-wars/100060/overclock-gambit-rules/release/4.2.0/14809204) — accelerated mode and no interest.
5. [Gachabase — Rank: Ascension Rules, 4.7 release](https://hsr.gachabase.net/tutorials/currency-wars/100057/rank-ascension-rules/release/4.7.0/17377843?lang=en) — HP thresholds.
6. [Gachabase — Store, 4.7 release](https://hsr.gachabase.net/tutorials/currency-wars/100033/store/release) — refresh and lock.
7. [Gachabase — Form Team](https://hsr.gachabase.net/tutorials/currency-wars/100011/form-team/release/4.3.0/15333800) — generic star, position, Bond and XP concepts.
8. [Gamer Guide Books — Currency Wars Guide: Bonds, Coins and Rank](https://gamerguidebooks.com/blog/honkai-star-rail-currency-wars/) — December 22, 2026, Canvas-season economy and controls.
9. [Gachabase — Level: Drop Rate in Store, 4.7 release](https://hsr.gachabase.net/tutorials/currency-wars/100035/level-drop-rate-in-store/release) — level/cost relationship.
10. [Gachabase — Ascension Tips: How to Locate Character](https://hsr.gachabase.net/tutorials/currency-wars/100065/ascension-tips-how-to-locate-character/release?lang=en) — targeting appropriate levels.
11. [GachaCalculator — Currency Wars Guide](https://gachacalculator.com/games/honkai-star-rail/guides/currency-wars) and [AllThingsHow — HSR Currency Wars Guide](https://allthings.how/honkai-star-rail-currency-wars/) — numerical Store probability table; December 2026, including later 4.8 same-season reference. Confirm against the target client.
12. [BitTopup — Currency Wars Bonds to Build This Season](https://bittopup.com/article/currency-wars-bonds-voyage-into-the-canvas-bond-link) — English Canvas roster and Bond examples, community source; not a definitive complete data index.
13. [AlpacaDeck — Tips, Bonds, and Affixes: An In-Depth Guide On Currency Wars' Early Game! (4.7)](https://www.youtube.com/watch?v=KjOxm6qPFGM) — English 4.7 early-game strategy and affix topics.
14. [Gachabase — Rare Equipment: Emblem](https://hsr.gachabase.net/tutorials/currency-wars/100048/rare-equipment-emblem/release/4.0.0/14101151?lang=en) — generic Emblem mechanism; use 4.7 for specific recipes.
15. [Gachabase — Combat: Win Rules, 4.7 release](https://hsr.gachabase.net/tutorials/currency-wars/100003/combat-win-rules/release/4.7.0/17128178?lang=en) — countdown and combat loss.

**Limitations:** This guide has not been validated by operating a live 4.7 client. It is not a complete database of all employees, Bond variants, equipment recipes, affixes or seasonal modifiers. UI positions and community-reported details can vary. Treat numerical estimates as baseline rules, and verify exact names, prices, legal targets and tooltips in-game. The AI decision rules and example state are original illustrative recommendations, not a claim of an optimal or automated winning algorithm.
