# Assisted Infernape acceptance reference

Updated 22 November 2026. This is an evidence record, not another task board. The phase issues own outstanding work.

## Current qualifying run

- Instance 2 / Switch 1 / English / assisted Chimchar → Infernape.
- Tutorial: 35m 17s, one automatic reset; Main Story: 6h 40m 07s, 15 automatic resets. All observed resets recovered. Combined automated time approximately 7h 15m 24s, excluding HOME/setup.
- Original starter returned at level 100, slot 1, HP 294/294 and PP 15/15/10/15. Shinx occupied Box 1 slot 1 before Main Story.
- Tutorial, HOME handoff, Main Story 01–09 and final save passed with user-confirmed no manual route intervention. Same-build repeat remains open.
- Final save verified 22 November at 04:20:37 local time. Normal program completion followed.
- Executable SHA256: `24ab5f110bdc3f233e3f7c0117063ae088cc72a2fd31f47440c398b1c2a74072`. All 1,681 installed resources matched the archived baseline.

## Scoped audit results

- Normal handoffs: source and completed recording reviewed, including observed automatic recoveries. The 03.03/03.04 handoff was observed outside Mount Coronet on Route 208 west of the bridge. The recording at 01:21:25 shows the player facing east on the cave-exit landing between the Route 208 sign and the bridge. The save log shows 03.04 starting from this landing before expiring Repel. See the [Checkpoint Inventory](BDSP-AutoStory-%E2%80%94-Checkpoint-Inventory#segment-03) for the setup wording.
- Optional trainers: recent recordings cover fought and bypassed paths for the Route 204 Bug Catcher, Skyler, Maria and Lexie. Derek has both fight and local bypass/continuation evidence; the bypass attempt later reset at an unrelated alignment. Justin's return passage is an already-defeated path, not an undefeated first-visit dodge. Unobserved alternatives remain Phase 2 work.
- Ordinary partners/doubles and secondary-Pokémon fainting/redeposit passed. Historical Starly evolution cleanup remains separate supporting evidence; current run used Shinx.
- Accounting: 379 logged PP deductions, 35 restorations and 15 reloads reconcile. This verifies the tracked ledger, not independent OCR of every actual PP value.
- Total observed purchases: 63,000. Wallet changes reconcile. Remaining observed stock: 9 Repels, 13 Super Repels and 1 Escape Rope. Six Full Restores remaining is inferred from ten purchased and four used, not a final visual count.
- League purchase bill: 32,200; wallet 215,736 → 183,536. Three X Attacks and two X Sp. Def used. Full Restores used after Bertha, after Flint and twice during Cynthia.
- Corrected 09.05 Bag behavior passed live; native Bag regression suite previously passed 886/886. These are distinct offline and gameplay results.
- Normal 09.04 waterfall and League handoff passed. The earlier Pelipper encounter predates the escape fix and failed; later reviewed approaches had no encounter. Recovery test is Phase 2.

## Provenance and older evidence

Local evidence directories: `full-run-baseline-20261121-menu-fix`, `tutorial-acceptance-20261121-menu-fix`, `full-run-acceptance-20261122-menu-fix`, `checkpoint-boundary-audit-20261122`, and `assisted-evidence-audit-20261122`. Local directory names are locators for the maintainer, not publicly accessible links. Attach or publish sanitized reports when sharing evidence with reviewers.

Older 18–20 November recordings retain their original configuration, HP, wallet, reset counts and executable provenance. They supplement individual branches and do not constitute the repeat on the current baseline. The power failure was an external interruption, not an AutoStory reset. Do not mix old wallet/HP figures with the current run.

### Preserve the current Infernape policy

| Setting | Current policy and verification scope |
| --- | --- |
| Move slots | 1 Thunder Punch, 2 Flamethrower, 3 Earthquake, 4 Brick Break |
| Starting PP | Full actual PP at Main Story startup; base capacities 15 / 15 / 10 / 15. More actual PP is not an error. Exhausted tracked-budget OCR reconciliation remains a separate Phase 2 test. |
| Shopping | Reach 3 X Attacks, 2 X Sp. Def and 10 Full Restores, buying the deficit. Zero-stock purchases passed; partial/already-sufficient stock remains to test. |
| Aaron | Confirm species; Thunder Punch against Beautifly/Vespiquen, Flamethrower against Dustox/Heracross/Drapion |
| Bertha | One X Attack against Quagsire; one Full Restore against Golem if Infernape is poisoned. Brick Break against Quagsire/Whiscash/Golem/Sudowoodo; Flamethrower against Hippowdon. The conditional poison heal has supporting evidence from an earlier completed run. |
| Flint | Earthquake against Rapidash/Infernape; Brick Break against Lopunny; Flamethrower against Steelix; Thunder Punch against Drifblim |
| Lucian | Earthquake against Mr. Mime; Thunder Punch against Alakazam; Brick Break against Girafarig; Flamethrower against Medicham/Bronzong |
| Cynthia setup | Two X Sp. Def, then two X Attacks against confirmed Spiritomb. Full Restore takes priority below 60% HP; cap four in-battle Full Restores. Normal setup and two in-battle heals passed in the current qualifying run; reaching the cap remains untested. |
| Cynthia attacks | Thunder Punch: Spiritomb/Milotic. Flamethrower: Roserade. Earthquake: Gastrodon/Garchomp. Brick Break: Lucario. |
| PP accounting | Items consume no attack/PP and do not advance the attack sequence. Pressure charges two PP per attack into Spiritomb. Full Restore does not refill PP. |
| Between members | Read exact HP in Bag; Full Restore if HP is missing, then recheck. Full-HP skips and successful heals both passed. |
| In-battle healing | Read stable HP before the item decision and confirm item use. Do not require net HP improvement after the opponent’s subsequent attack; that damage can conceal a successful heal. |
| Champion approach | Doorway fade leads to the automatic introduction; no extra room-approach input |
| Finish | 140-second A sequence → HOME restart/reentry → verified additional save → completion message and standard Program Finished notification; no custom desktop popup |
| Final failure | Restart/save failure stops without retrying Cynthia against the postgame save |

Alternative research plans do not override this frozen configuration. Changes to moves, stats, shopping or battle logic require a coordinated new baseline.
