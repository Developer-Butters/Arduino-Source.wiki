# BDSP AutoStory — Unassisted Route Research

Related: [Future work / Phase 5](https://github.com/Developer-Butters/Arduino-Source/issues/6).

Consolidated 24 November 2026 from route-planning notes dated 30 October–1 November 2026 and the maintainer's current No Outside Help definition.

## Status and purpose

This page preserves the existing research so collaborators do not need private recordings or earlier conversations to understand the proposed route. It is a research reference, not an implemented route specification or a claim of a completed unassisted run.

**Confirmed contract:** the entire run stays within one copy of BDSP and one save. No HOME, external trades, other saves, external Pokémon/items or save editing may supply progression. In-game NPC trades are eligible. Saving and reloading that same save are eligible. Avoiding the Underground was an earlier routing preference, not part of this definition.

The route inherits shared language handling, starter selection, settings, navigation, detection, menus, logging and checkpoint infrastructure where applicable. New tests cover changed behavior and affected consumers; they do not recreate unchanged shared support.

Evidence labels used here:

- **Historical selection:** a choice recorded in the earlier planning, subject to reconciliation with today's source.
- **Calculated:** a result reported by the archived model, not independently rerun for this consolidation.
- **Historical observation:** a maintainer-reported recording observation. Private recordings are not required to use this page, but the claim is not independently reviewable here.
- **Open:** requires implementation, source reconciliation, fresh measurement or live validation.

Old checkpoint numbers below are historical locators. Match the named event to the current [Checkpoint Inventory](https://github.com/Developer-Butters/Arduino-Source/wiki/BDSP-AutoStory-%E2%80%94-Checkpoint-Inventory) and target source before editing. Old line numbers, navigation-pending comments and 22:00 lighting assumptions are not current requirements.

## Proposed team and overall route

The selected research team was the chosen starter, Starly → Staravia → Staraptor, Intimidate Shinx → Luxio → Luxray, and the NPC-traded Kazza → Kadabra. One Machop was acquired for Roark and then traded for Kazza; a second Machop was not selected. No external Alakazam evolution was assumed. Later legendary use was undecided.

Retain common navigation and branch at the checkpoint owning each acquisition, preparation or training action. Rejoin a verified position and facing afterward. A low-level team needs appropriate behavior for ordinary trainers and wild encounters, not merely new Gym scripts.

| Route event | Historical proposal | Remaining work |
|---|---|---|
| After the catching tutorial, Route 202 (00.04) | Replace generic filler catch with Starly and Intimidate Shinx, in either order | Bounded searches, species/ability verification, capture cleanup and return alignment |
| Jubilife PC tutorial endpoint | Keep the team; no HOME deposit or level-100 preparation | Define mode-specific completion/start handoff using shared navigation |
| Oreburgh before Mine training (01.02) | Catch Machop on Route 207, then train in the Mine and obtain X Defense | Record branch, recovery and exact rejoin |
| Oreburgh Gym (01.03) | Include Jonathon and Darius, then Machop versus Roark | Ordinary trainer readiness and live boss test |
| After Roark (02.01) | Trade Machop for Kazza; buy travel stock | Verify trade state and avoid repeating completed acquisition |
| Floaroma house visit | Collect Pluck and teach Starly/Staravia, retaining Quick Attack | Verify gift, teaching and rejoin |
| Eterna Forest (02.04) | Extra training with Cheryl; temporarily box Kazza | Verify interior Box access, partner healing, training loop and restoration |
| After Cycling Road/Dawn-Lukas stop, before Route 207 trainers (03.02) | Deposit Kazza for obedience control | Reconcile actual EXP and any extra cyclist |
| Veilstone before Gym entry (historical 03.06) | Shopping, Metronome, withdraw Kazza and prepare moves | Record store/gift paths and current checkpoint ownership |
| After Maylene, existing recovery (04.01) | Deposit Kazza again | Confirm actual party/Box state |
| Pastoria recovery before Gym (04.04) | Withdraw Kazza; prepare Luxray; select Switch style | Stat/EXP checks and menu handling |
| After Wake | Keep Kazza in party; restore normal Set style | Recalculate later team progression and plans |

The historical map stops short of a validated plan through the Champion. Its later source-gap notes are obsolete as descriptions of assisted navigation; they do not establish today's unassisted implementation status.

## Targeted captures and early supplies

Historical selection: one shared pool of 20 gift Poké Balls, with no additional ball purchase. Verify actual stock; do not first spend balls on an unnecessary generic filler catch.

- Route 202 allowance: up to 12 balls across the two accepted targets, preserving at least eight for Machop.
- Soft planning allocations: four for Starly, four for accepted Intimidate Shinx, six for Machop, six shared contingency. These were budget assumptions, not guarantees.
- Accept targets in either order and skip already-owned acceptable targets.
- The proposed Shinx policy required positive Intimidate evidence before throwing. Unknown ability must not be treated as confirmed; reliable recognition remains open.
- Use an adequately prepared capture lead and validate target/lead levels, HP and escape behavior. The earlier capture model assumed no under-level penalty.
- Preserve required moves and handle capture receipts, evolutions and move-learning screens before resuming movement.

The earlier independent-throw model estimated 7.66 balls on average and 99.50% success within an unrestricted shared 20-ball pool. **This is not an automated-route success rate.** It excluded staged reserves, search limits, damage, recognition errors and cleanup failures; it should not justify an acceptance target.

Historical medicine allowance: up to two early Potions, with at most 600 spent on their deficit, plus up to four from the later free gift for Machop acquisition. The gift was after the first targeted capture block in the reviewed source, so it could not fund earlier healing. Free Center recovery was preferred. Actual consumption by intervening battles must be reconciled.

## Roark: Machop research

The later plan superseded a Revenge-first strategy with **Low Sweep**, avoiding reliance on the opponent damaging Machop on that turn. Training stops on measured readiness rather than a fixed encounter count or assumed nature/IVs.

Calculated practical gates:

| Machop level | Minimum Attack |
|---|---:|
| 13–15 | 27 |
| 16–17 | 24 |

Additional assumptions: maximum HP at least 40, raw Defense at least 18, raw Speed at least 11, healthy status, Low Sweep at least 10 PP, and one X Defense. Recalculate outside these level brackets.

Historical sequence: use one X Defense against Geodude, then Low Sweep while keeping Machop in battle. At level 13/Attack 27, the model reported 20–26 against Geodude before Defense Curl, 14–20 against Onix, and 42–50 against Cranidos's modeled 42 HP.

The 40-HP entry gate included a modeled Defense Curl/Rollout branch. At Defense 18, the model gave maximum critical Headbutt damage of 34, requiring at least 35 current HP before Cranidos with no additional residual damage. The defensive boost does not protect against that critical calculation. Bind, flinches, status and altered stages need feedback and bounded recovery; this is not a guaranteed blind sequence.

Optional stricter tier: Speed at least 24 plus the Attack gate, intended to KO Cranidos before it acts. Its additional training cost was not selected as the default.

Mine training must occur after acquiring Machop. Use a bounded encounter strip, free Center recovery via normal walking, and return to the original interior anchor. Do not reuse a one-time town-tour sequence as a recovery path. Do not consume the normal final Escape Rope on each training trip or replay the Roark conversation. The free Mine X Defense pickup and its return path still need confirmation.

## Gardenia: Staravia and Cheryl training

Historical practical plan: Intimidate Staravia, Pluck and Quick Attack, healthy and full at entry, at least three Pluck PP and one Quick Attack PP.

| Staravia level | Practical minimum Attack | Strict three-Pluck minimum Attack |
|---|---:|---:|
| 20–22 | 47 | 61 |
| 23–24 | 43 | 55 |
| 25–27 | 39 | 51 |
| 28 | 36 | 47 |

Practical additional gates: Defense 20, Special Defense 24, Speed 20. The model requires at least 39 current HP at Roserade entry for one modeled maximum critical damaging move, with residual/status handled separately.

Sequence: Pluck Cherubi, Pluck Turtwig, Pluck Roserade, then Quick Attack if needed. Calculated minimum damage was 66/50/48 respectively, with Quick Attack at least 16. This superseded the older Reflect-stalling proposal because the first two opponents were projected to be KOed before acting.

Stun Spore/full paralysis remains a real branch. Confirm whether Pluck actually occurred before advancing to Quick Attack; bounded cures, healing and checkpoint retry are required. The strict tier adds Speed 54 to avoid Roserade's turn and was optional extra training, not the default gate.

Preferred training design:

1. Enter Forest, complete Cheryl's introduction once and establish a static interior anchor before the original trainers.
2. Verify Box access with Cheryl present; deposit Kazza and record his identity/EXP.
3. Train Starly/Staravia in a bounded nearby grass loop with Cheryl still present. Verify post-battle HP/PP restoration and handle doubles, moves and evolution.
4. Stop on actual stats or a conservative projection through the remaining planned trainers.
5. Retrieve Kazza with unchanged EXP from the extra-training block, restore lead/Repel state, and rejoin after the consumed introduction.

Interior Box access was the preferred historical selection but **not live-verified in these notes**. Only if it fails, investigate a south-entrance deposit/retrieval fallback and confirm Cheryl rejoins. Do not cross her final departure trigger and assume training can continue with free healing.

Historical estimates of roughly 17–22 extra doubles for selected middle-stat cases, or 20–30 as a broader typical workload, were approximate and changed with EXP allocation. They are not encounter-count limits or guaranteed training requirements. Kody/Rachael were optional alternatives, not income to credit automatically.

## Kazza: EXP allocation and obedience

Selected historical schedule:

- Passive EXP through Gardenia, Jupiter and Cycling Road; exclude extra Forest training.
- Deposit after the Cycling Road/Dawn-Lukas stop, before Anthony/Lauren/Justin.
- Remain boxed through the intervening route; withdraw outside Veilstone Gym before entry.
- Passive EXP from four Maylene Gym trainers; active against Maylene's three Pokémon.
- Deposit at the existing post-Maylene recovery; withdraw at Pastoria recovery before Gym entry.
- Passive EXP from four Pastoria Gym trainers and Wake's Gyarados/Floatzel; active against Quagsire.
- Remain in party after Wake.

Do not depend on Box access inside Gym puzzles. Ordinary party changes and healing are different operations.

The 1 November paired-route recalculation superseded the older 20,553/22,927 post-Wake EXP totals:

| Historical event | Normal model total EXP/level | Friendship-stress model total EXP/level |
|---|---|---|
| First deposit, after Cycling Road | 8,529 / 22 | 8,914 / 23 |
| After Maylene | 16,385 / 27 | 18,077 / 28 |
| After Wake | 20,669 / 29 | 23,030 / 30 |

The model used level 31 at 24,294 EXP, leaving a stress margin of 1,264. It assumed the selected participation schedule, three cyclists, approximate rounding and a 1.2 friendship stress factor only after Gardenia. It did not cover possible earlier boosts, an extra cyclist or arbitrary extra captures/battles. Actual EXP and current game data control; this is not a universal obedience guarantee.

Historical planning guards were at most 9,000 EXP before Veilstone entry and 18,500 before Pastoria entry, subject to the modeled future awards and actual battle stat gates. Recompute rather than using these as unexplained constants.

## Maylene: calculated setup proposal

Selected plan: lead Intimidate Staravia, switch to healthy Kazza/Kadabra, then use Metronome and three consecutive Psychics. Lower modeled entry gate: level 25, HP at least 62, Defense 23, Special Attack 75; Speed was projected at 59 and needs verification. Have at least three Psychic PP, preferably full.

Required setup was +2 Defense, +4 Special Attack and +2 Speed. Track Meditite's Attack: one Bulk Up after Intimidate returns it to neutral; a second was an explicit retry condition. Heal before another setup action whenever the current critical-hit safety gate is not met. X Defense does not replace that check.

Guard Spec prevents new accuracy drops while active but does not repair existing Flash drops. The proposal requires nonnegative accuracy, timer handling, sufficient HP and confirmed boosts before attacking. Exhausted healing/turn budgets require checkpoint reload.

Calculated Psychic minima through Light Screen were 104 versus Meditite's 59 HP, 203 versus Machoke's 86 HP and 97 versus Lucario's 82 HP. Those results assumed consecutive Psychic uses with Metronome multipliers 1.0/1.2/1.4; inserting another move or switching invalidates that chain.

Historical reserve: one X Defense, two X Sp. Atks, one X Speed, up to six X Accuracies, five Guard Specs and ten Hyper Potions. These are reserves, not mandatory consumption. The status/stage readers, AI branches and actual route remain to be validated.

## Wake: Luxray/Kadabra proposal

The selected plan rejected a direct Kadabra sweep and starter-specific sacrificial Taunt setup. Use Intimidate Luxray for Gyarados and Floatzel, and a free Switch-style handoff to Kadabra for immediate Grass Knot on Quagsire.

Historical readiness: Luxray level 30+, Intimidate, Thunderbolt with at least two PP, preferably full. The conservative modeled raw stats were HP 88, Defense 46, Special Defense 46, Special Attack 55, Speed 42. Rivalry is not interchangeable with Intimidate. Thunderbolt belongs to Luxray, not Kadabra.

The EXP allocation targeted Luxio at least level 27/16,383 total EXP after Maylene, then active participation in the Galactic pair, Abigail and all four Pastoria Gym trainers. This allocation and those ordinary battles still need validation.

- **Gyarados:** Intimidate, Guard Spec as needed, one X Defense, two X Speeds; heal/cure within the modeled safety policy, then Thunderbolt. Calculated minimum damage 124 versus 95 HP.
- **Quagsire:** use the free Switch prompt for Kadabra, then immediately Grass Knot. The normal model gave 148+ versus 95 HP at level 28. Do not substitute a normal-turn switch or spend a setup/heal turn that allows Haze/Rain Dance.
- **Floatzel:** free Switch back to Luxray. Reapply boosts lost on switching: one X Defense, one X Sp. Def and two X Speeds. Heal/cure before attacking. Calculated Thunderbolt minimum 102 versus 91 HP.

The modeled Luxray policy healed below 55 HP; status, critical damage, priority and renewed boosts were explicitly included. This does not make a blind item sequence safe. Historical Wake reserve: two X Defenses, one X Sp. Def, four X Speeds, three Guard Specs, eight Hyper Potions and six Full Heals. Restore normal Set style afterward.

## Trainer crossings with a fuller party

Historical selection: deliberately include Justin, the mapped Route 208 hikers Robert/Jonathan, and Kirby; keep the support team rather than repeatedly boxing to imitate a solo assisted route. Reconfirm identities and current approaches.

The 1 November geometry audit used solo recordings to predict additional pair triggers:

| Pair/location | Historical finding | Modeled additional prize |
|---|---|---:|
| Liv/Liz, Route 204 | Crossed frontage; Kazza passive | 1,152 |
| Emma/Lil, Route 209 | Crossed frontage; Kazza boxed | 1,672 |
| Mike/Nat, Lost Tower | Crossed frontage; Kazza boxed | 5,320 |
| Ava/Matt, Route 210 south | Crossed frontage; Kazza boxed | 5,208 |

These were **predicted full-party encounters, not four observed unassisted victories**. The reviewed line bypassed Sue/Ty, Beth/Bob and Teri/Tia. Jen/Zac on northern Route 210 and Pat/Jo and Al/Kay in Victory Road remained unresolved.

Verify party eligibility, actual triggers, opponents, prizes, EXP/PP costs and post-battle position on the target route. Count already-planned pairs and story-partner battles once. Extra fights cost resources; their income is not free margin by assumption.

## Shopping, sales and Repels

Latest historical selections:

- Oreburgh: 32 regular Repels, modeled cost 11,200.
- Eterna: three Escape Ropes, modeled cost 1,650; no default Repel top-up.
- Veilstone: eight additional regular Repels, modeled cost 2,800, during the selected store visit.
- Snowpoint: 31 Super Repels, modeled cost 15,500 from the later wallet.

The added Canalave Mart detour was superseded by the Snowpoint plan. The Canalave-to-Snowpoint consumption and the changed expiry behavior with Super Repels were not established by the earlier ledger. Quantities remain planning selections, not proven whole-route sufficiency.

Veilstone zero-stock battle/medicine basket:

| Item | Historical target |
|---|---:|
| Psychic TM | 1 |
| Thunderbolt TM | 1 |
| X Defense | 3 |
| X Sp. Atk | 2 |
| X Speed | 5 |
| X Accuracy | 6 |
| X Sp. Def | 1 |
| Guard Spec | 8 |
| Hyper Potion | 18 |
| Full Heal | 6 |

This basket was modeled at 46,950. Eight extra regular Repels raised it to 49,750; the later selected Dazzling Gleam purchase added 3,000, giving **52,750**. Dazzling Gleam's teaching/replacement timing was not finalized and must not overwrite Grass Knot needed for Wake.

Selected surplus TM sale model: Stealth Rock five copies (5,000), Strength three (3,000), Grass Knot four (6,000), Rock Smash three (3,000), Cut three (3,000): **20,000** total. Confirm actual unused stock. One Grass Knot is allocated to Kazza; if already taught, do not reserve a second unnecessarily. Confirm the Strength reward rather than confusing it with Cleanse Tag. No Payback income was required.

The latest paired-route model used an adjusted Eterna anchor of 22,490, added 26,820 post-Eterna prizes and 20,000 TM sales, then subtracted 52,750: **16,560 remaining**. Without its conditional 2,450 Repel-saving credit, the result was **14,110**. It retained capture/Roark/Gardenia reserves of 600/1,200/2,200, but excluded additional travel-healing expenditure beyond those assumptions.

The anchor combined a historical assisted wallet observation with modeled unassisted adjustments. It is not an observed unassisted wallet or guaranteed minimum. Earlier remainders of 3,208 and other lower totals belong to superseded encounter/basket scenarios and must not be mixed into this one.

Buy target deficits for ordinary supplies, distinguish the explicitly additional eight Repels, verify receipts, and clear new-item flags. A reload restores saved cash/stock; retries must not duplicate modeled income or completed purchases.

## Veilstone detour and optional pickups

The proposed store/Metronome branch occurs **before Gym entry**, then returns to the same fine city-passage alignment and facing before Dawn's stairs/dialogue. The historical endpoint was already inside the Gym, so shopping cannot simply be appended there.

Proposed store order: attacking TMs/sales on 3F, battle items on 2F, medicine and travel stock on 1F, then the outdoor Metronome gift and return. Exact navigation, clerk interaction, floor verification and gift approach need recording. Withdraw Kazza and prepare outside the Gym.

Additional researched pickup candidates, not universal requirements:

- Route 215 Shock Wave for Kadabra; retain required boss move slots.
- Route 210 north Shadow Ball for a later battle plan.
- Heart Scale/Move Reminder and retained Bulldoze/Surf teaching options when a selected teammate/matchup requires them.
- Ether/Elixir and PP Up reserves after establishing the PP ledger.
- Calcium, Revives and Rare Candies only when their benefit and detour cost are justified.
- Roost, Aerial Ace, Dig, Nasty Plot and starter-specific store TMs as conditional choices.
- Time-dependent Celestic held-item gifts only with an explicit lighting/time policy; do not change the established route clock merely to obtain a proposal.

Historical candy policy held Kazza's candies until after Wake to avoid consuming obedience margin. Later boss calculations and a complete item-by-item pickup route remain open.

## Reuse candidates and missing integration

The historical source audit identified these existing BDSP components as inspection starting points, not verified current APIs:

- `PokemonBDSP_BasicCatcher`: ball selection and catch outcomes; the reviewed version excluded evolution/blackout handling and could decline moves.
- `StandardEncounterDetection`: wild species recognition and encounter filters; do not fabricate unrelated shiny data just to satisfy an interface.
- `PokemonBDSP_OverworldTrigger`: encounter triggering; it does not supply route entry/return landmarks.
- `run_from_battle`: the reviewed interface required the cursor already on Run and returned an exit result. Weak-lead escape/trapping/retry behavior needs caller handling.
- `SummaryReader`: the reviewed interface exposed stats/nature/gender, not complete identity, ability, level, EXP and move verification.
- Tutorial `catch_1_pokemon`: useful cleanup patterns, but it caught the first encounter and was not a targeted-team acquisition system.

Recheck target-source declarations and consumers before reuse. The smallest proposed new layer was bounded multi-target acquisition, one NPC-trade routine, verified party/Box preparation, and per-Pokémon battle/PP ownership. Do not duplicate the entire navigation tree for each starter or mode.

## Recovery and implementation priorities

1. Reconcile historical event boundaries with current source and shared contracts.
2. Implement and validate targeted acquisition and actual party identity/stat/move inspection.
3. Record Mine/Forest training loops and recovery paths; verify Cheryl/Box behavior.
4. Recompute trainer crossings, EXP/EVs, money and supplies using the selected route.
5. Validate early bosses and ordinary intervening battles with feedback, not blind sequences.
6. Implement and test the Maylene/Wake preparation and switching plans.
7. Design and validate remaining bosses, League team handling and final-save behavior.

Each acquisition or detour belongs to an explicit checkpoint retry boundary. Inspect reloaded game state instead of trusting stale runtime flags. Avoid new mid-detour saves unless their recovery contract is designed. A checkpoint reload loses unsaved training; deliberate blackouts were not the default training method.

Direct starts must establish their team, EXP, moves, stock and money requirements. Endpoints must verify position/facing, closed menus, lead, HP/PP, Box state and appropriate Repel state. A fade alone does not establish location or successful acquisition.

## Provenance and superseded assumptions

This consolidation used the following archived research titles. They are provenance identifiers, not files collaborators are required to possess. Calculations and recordings are not attached to this wiki page; numerical claims above remain historical model outputs until reproduced or published with their inputs.

| Research | Date | Contribution |
|---|---|---|
| Selected early-Gym plan; Final stat gates and pickup plan | 30 October 2026 | Low Sweep/Pluck gates, replacing Revenge-first and Reflect-stalling proposals |
| Mine and Forest training loop map | 30 October 2026 | Machop before Mine training; interior Forest boxing preferred, south exit fallback only |
| Final Maylene, Wake and boxing plan | 30 October 2026 | Selected Metronome/Kadabra and Luxray handoff models |
| No Outside Help checkpoint map; capture wrapper/supply and Veilstone detour plans | 30 October–1 November 2026 | Shared-route insertion points, capture budget and source reuse candidates |
| Repel shopping through Snowpoint | 31 October 2026 | Eight Veilstone Repels and Snowpoint resupply replace proposed Canalave shop |
| Fuller default and multi-Pokémon encounters | 1 November 2026 | Fuller trainer selection and Dazzling Gleam budget |
| Paired crossings, EXP and budget | 1 November 2026 | Later 20,669/23,030 EXP and 16,560/14,110 wallet projections |
| Team optimization detours by checkpoint | 1 November 2026 | Candidate pickup catalogue, with later update headers taking precedence |

The archived combat research reports use of `@smogon/calc` 0.12.0 with Gen 8 assumptions, local trainer/personal data, and NPC trade data from PKHeX. Fixed stats, abilities, moves, rounding and BDSP-specific mechanics must be checked when reproducing it. No new damage calculation or live gameplay test was performed for this consolidation.

Public references recorded by that research (starting points, not endorsements of every calculation above):

- [Smogon damage calculator source](https://github.com/smogon/damage-calc)
- [PKHeX BDSP encounter data](https://github.com/kwsch/PKHeX/blob/master/PKHeX.Core/Legality/Encounters/Data/Gen8/Encounters8b.cs)
- [BDSP in-game trades](https://bulbapedia.bulbagarden.net/wiki/List_of_in-game_trade_Pok%C3%A9mon_in_Pok%C3%A9mon_Brilliant_Diamond_and_Shining_Pearl)
- [Oreburgh Mine](https://bulbapedia.bulbagarden.net/wiki/Oreburgh_Mine)
- [Floaroma walkthrough](https://www.thonky.com/pokemon-brilliant-diamond-shining-pearl/floaroma-town)
- [Eterna Forest](https://bulbapedia.bulbagarden.net/wiki/Eterna_Forest)
- [Veilstone Department Store](https://bulbapedia.bulbagarden.net/wiki/Veilstone_Department_Store)
- [Veilstone city walkthrough](https://www.thonky.com/pokemon-brilliant-diamond-shining-pearl/veilstone-city)
- [Route 215 walkthrough](https://www.thonky.com/pokemon-brilliant-diamond-shining-pearl/route-215)

Future implementation issues should link this page, identify the proposal they adopt, and publish the inputs/tests needed to promote a historical calculation or hypothesis to validated behavior. Update this page when a design is accepted or superseded; keep outstanding tasks in linked issues rather than a second competing release checklist.
