# Card data changes for the owner to review

The CSVs in this folder started as the hand-off package's `data/` folder. These changes bring them in line with Rules Spec v1.0 (the .docx). Review them and overwrite anything you disagree with.

## 2027-01-01, version 0.98 (ruling 89)
- `rogues.csv`: Forretress "All heroes and villains here" -> "All other heroes and villains here", as the owner said it does not hurt itself.

## 2027-01-01, version 0.97 (ruling 87)
- The owner's changes: 32 grunts, and Forretress in `rogues.csv` (4 HP, "All heroes and villains here lose 1 HP").
- `marks.csv`, the owner's: Dragonite 3* (global chaos) and 2 cards, rarity 8; Machamp 6 HP, 5 attack, rarity 3; Kabutops shield 2; Omastar 3 HP, shield 3; Kangaskhan and Lapras 1 chaos and 1 card; Suicune 3; rarities Ho-Oh and Lugia 10, Mewtwo 9, Alolan Marowak 3.
- `grunts.csv` has a column `Notes` now; the game does not read it.
- Claude only fixed one word: "Reveals Last:" -> "Reveals last:" (Horsea, Shiny Pixel).

## 2026-12-29, version 0.96 (ruling 85)
- `marks.csv`: the owner's rebalance of the heroes and their new texts; Lugia's reward 0+ (was 3).
- `commanders.csv`: the owner's thresholds: Charizard 10, Pikachu 9, Meganium 7, Venusaur 15; Typhlosion strikes the leftmost enemy villain.
- `grunts.csv`: far fewer shields, more strikes: 22 grunts changed by Claude with the owner's yes, and the owner's own changes. Krabby, Cubone, Staryu and Rhyhorn (the ones Claude had proposed to change) stay as they were.
- `rogues.csv`: Piloswine 3/2/5, Skiploom power 2, Golduck power 3.
- `rogues.csv`: the owner's rework of 29 rogues (ruling 86), Dodrio 3/1/2 among them. Claude only fixed the writing: "Reveals First" -> "Reveals first." (Arcanine, Dugtrio, Raichu (Shiny)), "at location" -> "at a location" and "Unexaust" -> "Unexhaust" (Xatu), "Strike to the" -> "Strike the" (Alolan Exeggutor), "All Heroes ... 1hp" -> "All heroes ... 1 HP" (Forretress).
- `rules.csv`: `hero_intervention` is gone.

## 2026-12-29, version 0.95 (ruling 84)
- `marks.csv`: the tutorial's Routes and the landmarks they borrow their picture from have the same health: Route 1 = Pokemart 15 / 8 (Pokemart was 17 / 9), Route 2 = Diglett's Cave 16 / 8 / 4 (were 16 / 8 and 16 / 10 / 4), Route 3 = Mt Moon 13 / 6 (Mt Moon was 16 / 8).
- `marks.csv`: at most four health numbers on a landmark, so the column `hp_5` is gone; Indigo Plateau 25 / 18 / 12 / 6 (was 25 / 20 / 15 / 10 / 5).

## 2026-12-29, version 0.94 (ruling 83)
- `rules.csv`: `mulligan` is now `second_player_mulligan` (1): only the player going second may replace starting cards, and who goes first is random. 0 = that player draws `extra_card_second_player` cards instead.

## 2026-12-28, version 0.94 (ruling 82)
- `rogues.csv`: two ability boxes. `ability_text` always works; `threshold_text` waits for `chaos_threshold`. Most abilities moved to the second box as they were. Always on (Claude's judgement): Croconaw, Haunter, Kadabra, Nidorina, Nidorino, Pupitar's power against civilians, Weepinbell's draw, Dodrio's return, Espeon, Marowak, Scizor, Alakazam, Beedrill, Gengar and Victreebel (Shiny); with no threshold at all: Hisuian Arcanine, Ursaring, Forretress, Crobat (Shiny). Thresholds spread from 6-13 to 5-15 in the same order.
- `commanders.csv`: influence 13 Pikachu; 16 Feraligatr, Meganium, Typhlosion; 18 Blastoise, Charizard, Venusaur. Their ability (`passive_text`) always waits for the threshold; thresholds 6-14. Typhlosion says Strike, without (1).
- `grunts.csv`: Vulpix returns to its street before it is hit at a landmark; Onix (1 power, 2 shield) is 0+ with +1 Power for every villain that attacked before it this round.
- `marks.csv`: new columns `hp_2` to `hp_5` (a landmark's further HP tiers), `reward_chaos`, `reward_cards`, `old_ability` (what a card had before, for the owner to look through). Landmarks have no shield. Heroes have only Defeat abilities (or none), civilians none. Heroes 1 health less, Mew and Mewtwo 3 less, nobody above 10 health + shield; the tutorial's cards unchanged. The columns for chaos on defeat are gone.
- `rules.csv`: `opening_hand` 4, `draw_per_round` 1, `start_locations` 3; new `chaos_per_defeat` 1 and `landmark_tier_chaos` 1; `delayed_reveal_at_wrecks` removed.

## 2026-12-28
- The owner's new abilities in `grunts.csv`, `rogues.csv` and `marks.csv`; the game reads all of them (ruling 81 in docs/PROGRESS.md).
- One way of writing in the texts of `grunts.csv`, `rogues.csv`, `commanders.csv` and `marks.csv` (121 cells): Power, Strike and Shield with a capital, "I am" -> "I'm", a capital after a label and at the start of a sentence. No ability changed. The column `Strike` is now `strike`.
- Typos: Flareon "his" -> "hits"; Sunkern (Pixel) "an location"; Larvitar "Strike(2)"; Golbat "Reveals:" -> "Reveal:"; Jolteon and Typhlosion "Strike to the" / "Strike 1 to the" -> "Strike the" / "Strike (1) the"; "Ditto in disguise".
- `art_manifest.csv`: Ditto's picture now belongs to `hero_ditto`. `rules.csv`: new `ditto_chance_one_in` 151.

## 2026-12-22
- `grunts.csv`, `rogues.csv`: "+N power this round against X" now reads "+N power this round if attacking X" (12 cards). A defence text would say "if defending against X"; none do yet.
- `grunts.csv`: grunt_magneton_2 (Magnemite, Pixel) is After Attacking instead of Before Attacking.
- `rogues.csv`: rogue_charmeleon power 2 -> 3.

## 2026-12-13
- `commanders.csv`: influence 12 -> 13 for all six commanders (the spec's default is now 13).
- `rogue_forms.csv`: rewritten. The Eevee form now depends on where the first Eevee grunt dies: landmark = Flareon, hero = Umbreon, wreck = Jolteon, street = Vaporeon, discarded from hand = Espeon, civilian = no rogue (the grunt is discarded and a later Eevee grunt can still create the rogue). There is no default form any more.
- `marks.csv`: the `theme` column is removed. Landmark themes no longer exist in the spec.
- `rogues.csv`: the notes on the five Eevee rows describe the new place rule.
- Owner review 2026-12-13: Jolteon and Vaporeon swapped (wreck = Jolteon, street = Vaporeon); applied to `rogue_forms.csv` and the `rogues.csv` notes.
- New `rules.csv`: every tunable number from the spec's Tunable values table, one per row.

## 2026-12-14
- New `tokens.csv`: Stinger (power 1, removed after it attacks), Staryu (power 0, returns to its street after attacking), Bellsprout (power 3). Stats come from the old cards. The ability text on each row is what the engine runs.
- The ability text in every file is now what the engine runs. See `docs/ABILITY_TEXT.md` for the phrasings it understands.

- Owner's new roster (hand-off zip, 2026-12-14) copied into `grunts.csv`, `rogues.csv`, `marks.csv` and `art_manifest.csv`: Tangela/Tangrowth and Happiny removed; new lines Chansey > Blissey, Cubone > Marowak, Drowzee > Hypno, Koffing > Weezing and Flaaffy > Ampharos (Shiny); discard abilities on Meowth (Pixel), Psyduck (Pixel), Zubat (Pixel), Alakazam (Shiny), Gengar (Shiny) and Celadon Store. `commanders.csv` and `rogue_forms.csv` were unchanged in content.
- Owner: Ampharos (Shiny) pings 3 to every enemy villain on its mark, not 5.

## 2026-12-15
- Owner document 2 ("more rogues, heroes and civilians", ruling 46 in docs/PROGRESS.md): 17 villain lines (rogues, grunts and art rows), heroes Magmar and Granbull and 22 civilians added. The Alolan Exeggutor line, Alolan Marowak and Alolan Persian were added after the owner confirmed Alolan forms count as different cards. The document's "Armor" is written as Shield (stat column where it was a plain `Armor N`), and its "here" wording as the game's `on this mark` / `my ally on this mark`.

- Ruling 47 (owner): shiny uniques use the base form (shiny) as grunt; new common lines Kadabra, Graveler, Alolan Graveler, Kakuna, Haunter, Weepinbell, Pupitar, Flaaffy; the shiny grunts of 8 commons became Shiny Pixel; new uniques Nidoqueen, Nidoking, Kingdra, Crobat, Jumpluff, Rhyperior, Magnezone, Mamoswine (Shiny); Pikachu line -> unique Raichu (Shiny) with Pichu, Pikachu a commander (10 influence); Feraligatr, Meganium, Typhlosion influence 12; token Bellsprout -> Bell (Weepinbell (Pixel) art).

- Ruling 50 (owner, 2026-12-15): Sandslash reads "Passive: my ally on this mark has +1 power."; "; it attacks again once" became "; it attacks" (Steelix, Onix (Pixel), Fearow, Donphan, Mamoswine (Shiny)).
- Ruling 51 (owner, 2026-12-15): `rules.csv` `mark_flow` 0 -> 1 (marks cycle by default; Settings ▸ Playtest can switch to pushed).
- Ruling 53 (owner, 2026-12-15): `marks.csv` has a new `rarity` column (1-10; owner's values, the rest 1). Moltres "Defend: attacking rogues lose 1 life."; Power Plant "Ongoing: each villain that reveals on this mark takes 1 damage."; new heroes Raikou, Suicune, Entei and civilian Celebi (with `art_manifest.csv` rows). `commanders.csv`: Typhlosion "Round: at the start of each round, ping 1 to the leftmost enemy rogue in the opponent's street." `rules.csv`: new keys `start_locations` 0, `opening_hero_required` 1, `unrevealed_cards` 0.

## 2026-12-17
- Ruling 54 (owner, 2026-12-16): 145 ability texts say "location" for a place in the row (`at this location`, `adjacent locations`; Pokémon Mansion `this landmark`; Alolan Ninetales `a hero, civilian or landmark your villain attacks`). They read exactly as before. `rules.csv`: `defeated_stay_until_round_end` 1 -> 0; new `landmark_ramp_x10` 13, `landmark_skips_mark` 0, `empty_locations_open` 1, `hero_intervention` 0; `landmark_row_deck_landmarks` now means the landmarks held back for the ramp.
- Ruling 55 (owner, 2026-12-17). Personal chaos: a card's chaos threshold now checks the shared chaos plus its owner's personal chaos. New ability wordings `Passive: +N personal chaos.` and `Defeat: grant N temporary personal chaos.` (to the player who defeated the card). Personal chaos is never permanent.
  - Defeated grunts, rogues and commanders now go to a graveyard (a grunt whose rogue already exists too, no longer removed); discarded cards go to the discard pile; tokens are still removed from the game.
  - `rules.csv`: `landmark_ramp_x10` 13 -> 15; new `wrecks_give_personal_chaos` 1, `villains_stay_at_wrecks` 0, `delayed_reveal_at_wrecks` 1, `reveals_first_before_street` 1. A wreck with a hero or civilian still standing on it is a normal location.
  - `grunts.csv`: Bellsprout (Shiny) (`grunt_victreebel_shiny_1`) power 3 -> 1. New abilities (pings and enemy moves) on 18 grunts that had none:
    - Shellder (`grunt_cloyster_1`): Attack: ping 1 to the leftmost enemy villain at this location.
    - Sandshrew (`grunt_sandslash_1`): Defend: ping 1 to the attacker.
    - Alolan Sandshrew (Pixel) (`grunt_alolan_sandslash_2`): Defend: ping 1 to the attacker.
    - Cubone (Pixel) (`grunt_marowak_2`): Defeat: ping 1 to the closest enemy villain.
    - Rhyhorn (`grunt_rhydon_1`): Attack: ping 1 to the strongest enemy villain at this location.
    - Nidoran F (Pixel) (`grunt_nidorina_2`): Attack: ping 1 to the weakest enemy villain at this location.
    - Nidoran M (Pixel) (`grunt_nidorino_2`): Attack: ping 1 to the leftmost enemy villain at an adjacent location.
    - Horsea (Pixel) (`grunt_seadra_2`): Reveal: move the weakest enemy villain at this location to the adjacent location on its right.
    - Squirtle (Pixel) (`grunt_wartortle_2`): Defend: ping 1 to the attacker.
    - Cyndaquil (Pixel) (`grunt_quilava_2`): Attack: ping 1 to the closest enemy villain.
    - Totodile (Pixel) (`grunt_croconaw_2`): Attack: ping 1 to the leftmost enemy villain at this location.
    - Slugma (Pixel) (`grunt_magcargo_2`): Defeat: ping 1 to every enemy villain at this location.
    - Wooper (`grunt_quagsire_1`): Reveal: move the leftmost enemy villain at this location to its owner's street.
    - Phanpy (Pixel) (`grunt_donphan_2`): Attack: after attacking, move the leftmost enemy villain at this location to its owner's street.
    - Abra (Pixel) (`grunt_kadabra_2`): Reveal: move the leftmost enemy villain at an adjacent location to this location.
    - Geodude (Pixel) (`grunt_graveler_2`): Defeat: ping 1 to the closest enemy villain.
    - Larvitar (Pixel) (`grunt_pupitar_2`): Attack: ping 1 to the strongest enemy villain at this location.
    - Mareep (Pixel) (`grunt_flaaffy_2`): Reveal: ping 1 to each face-down enemy villain at this location.
  - `rogues.csv`: Golduck was "Passive: your other rogues in play have a chaos threshold 1 lower.", now "Passive: +1 personal chaos." (temporary; only while it is revealed in play). A ping or enemy move added to 14 rogues (the old text kept):
    - Rhydon (`rogue_rhydon`): + Defend: ping 1 to the attacker.
    - Nidorina (`rogue_nidorina`): + Attack: ping 1 to the leftmost enemy villain at this location.
    - Charmeleon (`rogue_charmeleon`): + Defeat: ping 1 to the closest enemy villain.
    - Croconaw (`rogue_croconaw`): + Defeat: ping 1 to every enemy villain at this location.
    - Kadabra (`rogue_kadabra`): + Reveal: move the leftmost enemy villain at an adjacent location to this location.
    - Pupitar (`rogue_pupitar`): + Defeat: ping 1 to the strongest enemy villain at this location.
    - Weepinbell (`rogue_weepinbell`): + Attack: ping 1 to the weakest enemy villain at this location.
    - Marowak (`rogue_marowak`): + Defeat: ping 2 to the strongest enemy villain at this location.
    - Scizor (`rogue_scizor`): + Attack: ping 1 to the strongest enemy villain at this location.
    - Quagsire (`rogue_quagsire`): + Reveal: move the leftmost enemy villain at this location to its owner's street.
    - Donphan (`rogue_donphan`): + Defeat: ping 1 to every enemy villain at this location.
    - Tyranitar (Shiny) (`rogue_tyranitar_shiny`): + Reveal: move the strongest enemy villain at this location to its owner's street.
    - Beedrill (Shiny) (`rogue_beedrill_shiny`): + Attack: ping 1 to the closest enemy villain.
    - Mamoswine (Shiny) (`rogue_mamoswine_shiny`): + Defeat: ping 2 to every enemy villain at this location.
  - Rogue chaos thresholds spread over 5-13 (owner): 4 at 5, 14 at 6, 16 at 7, 16 at 8, 14 at 9, 12 at 10, 7 at 11, 5 at 12, 2 at 13, keeping the old order (rarity, then power and HP, break ties). Sim: rogue abilities on 57% of the time they are in play (97% before ruling 55), commanders 68%.
    - Common: Rhydon 3->7, Nidorina 3->6, Nidorino 3->6, Seadra 3->6, Magneton 3->6, Golbat 3->5, Bayleef 3->6, Charmeleon 3->5, Wartortle 3->7, Ivysaur 3->6, Quilava 3->6, Croconaw 3->6, Piloswine 3->7, Skiploom 3->6, Kadabra 3->5, Graveler 3->6, Alolan Graveler 3->6, Kakuna 3->7, Haunter 3->6, Weepinbell 3->6, Pupitar 3->6, Flaaffy 3->5.
    - Rare: Arbok 3->7, Arcanine 5->10, Cloyster 4->8, Dodrio 4->8, Alolan Ninetales 5->9, Alolan Sandslash 5->10, Persian 4->9, Sandslash 3->7, Starmie 4->8, Steelix 4->8, Scizor 5->10, Ninetales 5->10, Golduck 4->7, Houndoom 4->9, Blissey 4->8, Marowak 4->9, Hypno 4->9, Weezing 3->7, Flareon 4->8, Jolteon 6->10, Vaporeon 4->9, Espeon 5->9, Umbreon 5->10, Hisuian Arcanine 4->9, Galarian Rapidash 4->9, Fearow 4->8, Venomoth 4->7, Seaking 4->8, Xatu 5->9, Azumarill 4->8, Exeggutor 5->9, Tentacruel 4->8, Magcargo 4->7, Slowbro 4->8, Kingler 4->9, Parasect 4->8, Dugtrio 4->8, Dewgong 4->8, Electrode 4->7, Ledian 3->7, Ariados 4->7, Lanturn 4->8, Sunflora 3->7, Quagsire 3->7, Forretress 4->8, Ursaring 4->9, Octillery 4->7, Donphan 4->9, Alolan Exeggutor 5->10.
    - Unique: Alakazam (Shiny) 6->12, Alolan Golem (Shiny) 5->10, Golem (Shiny) 4->10, Beedrill (Shiny) 5->11, Gengar (Shiny) 4->10, Victreebel (Shiny) 4->10, Tyranitar (Shiny) 6->13, Ampharos (Shiny) 5->11, Gyarados (Shiny) 5->12, Wobbuffet (Shiny) 5->10, Nidoqueen (Shiny) 5->11, Nidoking (Shiny) 5->12, Kingdra (Shiny) 5->11, Crobat (Shiny) 5->11, Jumpluff (Shiny) 5->11, Rhyperior (Shiny) 6->13, Magnezone (Shiny) 5->12, Mamoswine (Shiny) 5->12, Raichu (Shiny) 5->11.
  - `commanders.csv`: chaos thresholds +2 each: Charizard 4->6, Blastoise 4->6, Venusaur 5->7, Typhlosion 5->7, Feraligatr 6->8, Meganium 3->5, Pikachu 2->4. Pikachu then 4 -> 5, the new minimum.
  - `marks.csv`: every hero without an ability got a basic one (heroes that had one keep it); every hero's `chaos_on_defeat` is 1 lower, then (owner) Magmar and Lickitung 0, Hitmonchan and Hitmonlee 1; the heroes at 0 are Electabuzz, Magmar and Lickitung:
    - Dragonite: Ongoing: takes 1 less damage from each villain attack.
    - Electabuzz: Ongoing: each villain that reveals at this location takes 1 damage.
    - Hitmonchan: After I attack, ping 1 to the strongest villain at this location.
    - Hitmonlee: Ongoing: villains that attack this location take 1 damage if their power is 2 or less.
    - Kangaskhan: Ongoing: heroes and civilians at adjacent locations take 1 less damage from villain attacks.
    - Lickitung: Defeat: ping 1 to every villain at this location.
    - Machamp: After I attack, ping 1 to the strongest villain at this location.
    - Lapras: Ongoing: takes 1 less damage from each villain attack.
    - Omastar: Ongoing: each villain that attacks this location takes 1 damage.
    - Primeape: After I attack, ping 1 to the weakest villain at this location.
    - Kabutops: Ongoing: villains that attack this location take 1 damage if their power is 1 or less.
    - Aerodactyl: Defeat: push all villains away, if possible.
    - Pinsir: After I attack, ping 1 to the strongest villain at this location.
    - Tauros: Ongoing: heroes at this location and the locations next to it deal 1 more damage.
    - Ho-Oh: Defeat: ping 2 to every villain at this location.
    - Lugia: Ongoing: takes 1 less damage from each villain attack.
    - Magmar: Ongoing: each villain that attacks this location takes 1 damage.
    - Granbull: Defend: attacking rogues lose 1 life.
    - Alolan Marowak: Defeat: ping 1 to every villain at this location.
    - Alolan Persian: Round: at the end of each round, ping 1 to the strongest villain at this location.
  - `marks.csv`: 12 civilians (mostly the rarer ones) got "Defeat: grant 1 temporary personal chaos.": Jynx, Mr. Mime, Porygon, Togepi, Ditto, Unown, Heracross, Skarmory, Celebi, Snorlax, Clefairy, Miltank (Celebi keeps its ability and adds this).

## 2026-12-18 (ruling 56)
- `grunts.csv`, grunt balance (owner): a grunt is worth about 2.5 on average. Power counts 1, shield 2/3, a conditional stat half (rounded by how hard the condition is), and an ability what it is worth in stats; power + shield + what the ability adds to them is never above 4. The owner's baselines: power 1 with +2 when attacking alone (Charmander), power 1 with +3 on its reveal strike (Magnemite), power 1 with Shield 2, power 1 with a recurring ping 1, power 1 with a ping 2 that fires once. A grunt with no ability (or only Reveals last) is power 1, Shield 2. Each grunt's score is in `Tools/balance_2026_12_18.py`, which made these edits (129 grunts):
- power 1 -> power 2: Growlithe, Doduo, Alolan Sandshrew, Staryu, Psyduck, Psyduck (Pixel), Chansey, Drowzee (Pixel), Koffing, Koffing (Pixel), Rhyhorn (Pixel), Rhyhorn (Shiny Pixel), Magnemite (Pixel), Magnemite (Shiny Pixel), Zubat, Chikorita, Chikorita (Pixel), Charmander (Pixel), Squirtle, Bulbasaur (Shiny), Totodile, Totodile (Shiny), Venonat, Venonat (Pixel), Natu, Natu (Pixel), Marill, Marill (Pixel), Slowpoke, Krabby (Pixel), Swinub, Swinub (Shiny Pixel), Hoppip (Pixel), Paras (Pixel), Diglett, Voltorb, Wooper (Pixel), Remoraid (Pixel), Phanpy, Geodude (Shiny Pixel), Alolan Geodude (Pixel), Weedle (Shiny Pixel), Gastly, Gastly (Shiny Pixel), Bellsprout, Larvitar, Larvitar (Shiny Pixel), Mareep, Mareep (Shiny Pixel), Magnemite (Shiny).
  - power 1 -> power 1, Shield 1: Bellsprout (Shiny), Scyther (Pixel), Vulpix, Galarian Ponyta, Nidoran F, Spearow (Pixel), Goldeen, Goldeen (Pixel), Exeggcute, Tentacool, Tentacool (Pixel), Wobbuffet (Shiny Pixel), Hoppip, Diglett (Pixel), Seel (Pixel), Ledyba, Spinarak, Spinarak (Pixel), Chinchou, Chinchou (Pixel), Sunkern, Teddiursa, Remoraid, Weedle (Pixel), Gastly (Pixel).
  - power 2 -> power 1, Shield 1: Weedle (Shiny), Mareep (Shiny), Shellder (Pixel), Sandshrew (Pixel), Scyther, Vulpix (Pixel), Houndour (Pixel), Eevee (Pixel), Horsea (Shiny Pixel), Charmander (Shiny) (new text), Spearow, Paras, Teddiursa (Pixel), Bellsprout (Shiny Pixel).
  - power 2 -> power 1: Larvitar (Shiny), Growlithe (Pixel), Meowth (Pixel), Onix (Pixel), Magnemite (new text), Exeggcute (Pixel), Krabby, Nidoran F (Shiny), Nidoran M (Shiny), Horsea (Shiny), Zubat (Shiny), Hoppip (Shiny), Pichu.
  - power 1, Shield 1 -> power 1, Shield 2: Chansey (Pixel), Chikorita (Shiny), Squirtle (Shiny), Bulbasaur (Pixel), Swinub (Pixel), Hoppip (Shiny Pixel), Ledyba (Pixel), Sunkern (Pixel), Pineco, Alolan Geodude, Bellsprout (Pixel).
  - power 1, Shield 1 -> power 1: Shellder, Nidoran F (Pixel), Nidoran M (Pixel), Cyndaquil (Pixel), Totodile (Pixel), Slugma (Pixel), Mareep (Pixel).
  - power 2, Shield 1 -> power 1, Shield 1: Alolan Sandshrew (Pixel), Rhyhorn (Shiny).
  - power 1 -> power 1: Charmander (new text), Cyndaquil (new text).
  - power 2 -> power 0: Ekans (Pixel).
  - power 2, Shield 1 -> power 1: Phanpy (Pixel).
  - power 1 -> power 0: Abra (Shiny Pixel).
  - power 1 -> power 1, Shield 2: Alolan Geodude (Shiny Pixel).
  - power 2, Shield 1 -> power 2: Swinub (Shiny).
- New texts: Charmander "Attack: +2 power if alone at its location." (was +1); Magnemite "Reveal: +3 power this strike." (was +2); Charmander (Shiny) "Attack: if this is your only villain at its location, ping 1 ..." (was "if alone", so there could never be an enemy to ping).
- Texts that could never happen (villains are never at a location when a round starts) now happen at the end of the round: Cyndaquil, Quilava, Bayleef, Skiploom (`rogues.csv`, `grunts.csv`), Cerulean Cave, Pokecenter (`marks.csv`). Venomoth moves at the start of each turn.
- `rules.csv`: `delayed_reveal_at_wrecks` 1 -> 0 (owner: off by default).

## 2026-12-18 (ruling 57)
- `grunts.csv`, grunt stats redone for a mix (owner: not a whole bunch of power 1 Shield 2; power 2 Shield 1, power 3 with Reveals last and so on are fine). Same model as ruling 56; the stat line is picked among those that come near 2.5 so the lines spread out (see `docs/GRUNT_BREAKDOWN.md`). This replaces the ruling 56 stats; 55 grunts changed from them:
  - power 2 -> power 1, Shield 2: Alolan Vulpix (Pixel), Staryu (Pixel), Psyduck (Pixel), Chansey, Drowzee (Pixel), Galarian Ponyta (Pixel), Nidoran M (Shiny Pixel), Squirtle, Totodile (Shiny), Venonat (Pixel), Marill (Pixel), Slowpoke (Pixel), Hoppip (Pixel), Gastly (Shiny Pixel), Bellsprout, Larvitar (Shiny Pixel).
  - power 1, Shield 2 -> power 2, Shield 1: Chansey (Pixel), Chikorita (Shiny), Squirtle (Shiny), Bulbasaur (Pixel), Swinub (Pixel), Ledyba (Pixel), Alolan Geodude, Alolan Geodude (Shiny Pixel).
  - power 1, Shield 1 -> power 2: Shellder (Pixel), Alolan Sandshrew (Pixel), Vulpix, Houndour (Pixel), Horsea (Pixel), Spearow (Pixel), Rhyhorn (Shiny).
  - power 1, Shield 1 -> power 0, Shield 2: Sandshrew (Pixel), Scyther (Pixel), Eevee (Pixel), Goldeen (Pixel), Ledyba, Spinarak, Chinchou.
  - power 2 -> power 1, Shield 1: Geodude (Shiny), Doduo (Pixel), Drowzee, Koffing (Pixel), Exeggcute (Shiny Pixel).
  - power 1 -> power 1, Shield 1: Growlithe (Pixel), Meowth (Pixel), Houndour, Hisuian Growlithe, Mareep (Pixel).
  - power 1 -> power 0, Shield 2: Shellder, Totodile (Pixel), Exeggcute (Pixel).
  - power 1 -> power 0, Shield 1: Onix (Pixel), Nidoran F (Shiny).
  - power 1, Shield 1 -> power 1, Shield 2: Sunkern.
  - power 2 -> power 2, Shield 1: Swinub (Shiny).
- Power 3 with Reveals last was not possible: the four Reveals-last grunts belong to rogues with power 2, and a grunt's power may not be above its rogue's. They are power 2, Shield 1.
- `grunts.csv`, `rogues.csv`: `Reveals first.` / `Reveals last.` followed by a reveal ability now take a colon (`Reveals first: ping 1 ...`): 19 grunts, 27 rogues. Scyther and its grunt keep the full stop (an `Attack:` follows).
- `marks.csv`: new `short_text` column, each landmark's ability in a few words, shown on the landmark (the hover shows the full text). Landmark abilities themselves are unchanged.

## 2026-12-18 (ruling 58)
- `grunts.csv`: every grunt rebalanced and most rewritten (owner ruling 58; full list with base and best-case stats in `docs/GRUNT_BREAKDOWN.md`, values in `Tools/grunts_ruling58.py`). Abilities lean on friendly and enemy villains. Shield on 25 grunts (was 88). Base power 3 on 26 grunts, each with a drawback; base power 4 on Magikarp (Shiny) (one use) and Rhyhorn (Shiny) (pings its leftmost ally each round). Pichu and Voltorb swapped abilities and power (owner). Larvitar (Shiny) keeps `Shield 1.` in its text (ruling 32).
- `rogues.csv`: Shield 1 and 2 HP less on Alolan Golem (Shiny), Golem (Shiny), Cloyster, Steelix, Rhydon, Alolan Sandslash, Graveler, Alolan Graveler, Scizor, Magnezone (Shiny).
- A grunt with more power than its rogue is no longer a data problem (a guideline, owner).
- Owner follow-up, same day: Pichu now "Reveals first: move this card to the leftmost location that holds an enemy villain. ..." (a wreck is a location, so "or wreck" is dropped); Voltorb power 2, "Reveal: ping 3 to the closest enemy villain. Attack: after attacking, this card takes 1 damage."

## 2026-12-18 (ruling 59)
- Every `Round: at the start of each round, X` is now `Round Start: X` and every `Round: at the end of each round, X` is `Round End: X` (also two marks that wrote `Ongoing: at the end of each round`). Same abilities.

## 2026-12-18 (ruling 60)
- `marks.csv`: heroes and landmarks use the villains' labels (owner). Answers to the villain attacking them are `Defend:` with "the attacker": Omastar and Magmar "Defend: the attacker takes 1 damage."; Hitmonlee, Kabutops, Victory Road "Defend: if the attacker's power is N or less, it takes 1 damage."; Articuno, Seafoam Islands "Defend: the attacker has -1 power this turn."; Moltres, Granbull "Defend: if the attacker is a rogue, it loses 1 life."; Gary's House "Defend: if the attacker is a rogue, raise chaos by 1."; Pokémart, Celebi "Defend: the first attacker each round makes its owner draw 1 card.". Heroes' "After I attack, X" is "Attack: X" (Hitmonchan, Machamp, Primeape, Pinsir, Mew, Mewtwo, Zapdos; still after the hit). Power Plant, Electabuzz, Bill's House, Lavender Tower, Cycling Road write `Reaction:`; every other `Ongoing:` is `Passive:`. Same abilities, same timing (a 2000-game simulation matches the old texts game for game).
- `tokens.csv`: Stinger and Staryu "Attack: after attacking, ...".

## 2026-12-18 (ruling 62)
- A hero's `Attack:` now happens before the damage, like a villain's (owner). Mewtwo reads "Attack: after attacking, return the villain with the lowest power at this location to its owner's hand." so it still acts after its hit: before the hit it sent every attacker home before it could strike, and games never ended.

## 2026-12-21 (ruling 63)
- Every grunt, rogue and commander: stats and abilities from the owner's rebalance spreadsheet; "mark" corrected to "location" where a place is meant. Marks unchanged.
- Row order: rogues by rarity then name, grunts following their rogues, marks by landmark / hero / civilian then name. The order does not affect play.

## 2026-12-20 (ruling 64)
- "Alone" = your only villain at its location. Feraligatr: +1 power only against landmarks and wrecks. Power: Venusaur 2, Meganium 3, Pikachu 4, Feraligatr 3. Keyword notes say Shield, not Armor.

## 2026-12-20 (ruling 65)
- Rarity 1 civilians: chaos_type temporary (amounts unchanged; only Snorlax actually gave permanent chaos).
- Columns the game never read are gone: status_vs_old, marks old_text_or_flavor and notes, rogues evolution_line, old_source and notes, tokens notes, commanders old_source, notes and through_line. They remain in git history.

## 2026-12-20 (ruling 66)
- marks.csv: `chaos_at_half_hp` and `chaos_type` are gone; `chaos_on_defeat` is permanent chaos, `temp_chaos_on_defeat` temporary. Civilians give chaos by rarity (docs/PROGRESS.md, 66).

## 2026-12-21 (ruling 72)
- All card files: "Attack: before attacking, ..." is now "Before Attacking: ...", "Attack: after attacking, ..." is "After Attacking: ..."; Defend abilities that must work before the hit are "Before Defending: ..." (Articuno, Seafoam Islands, Alolan Geodude (Pixel), Rhyhorn (Pixel), Squirtle (Pixel), Ledian). "Personal chaos" is "temporary chaos" everywhere.
- grunts.csv: Totodile (Pixel) no shield; Charmander (Pixel) "After Attacking: Return me to my street if I'm alone."
- marks.csv: heroes give 1 to 4 chaos, landmarks 2 to 5 by HP (Pokemon Mansion 5), part of it temporary. Civilians give what they gave; the 12 with "Defeat: grant 1 temporary personal chaos" have it in `temp_chaos_on_defeat` instead.

## Still open
- Art: the art manifest still uses three styles; shiny pixel exists now. Art is matched to cards in a later milestone.

## 2026-12-21 (chaos rework "adjusted D", v0.77, not published yet)

- New rule `defeat_chaos_kept` = 1: the personal chaos (temp_chaos_on_defeat) a defeated hero, civilian or landmark gives is kept by that player for the rest of the game. Turf chaos and "this round" chaos from abilities still end with the round.
- Heroes give 1-5 in all, at least 1 shared, tiered by HP + 1.5 x shield + power + 0.5 x rarity: Mew 3+2; Ho-Oh 2+2, Lugia 2+2, Mewtwo 3+1; Articuno, Dragonite, Moltres, Zapdos 2+1; Entei, Raikou, Suicune 1+2; Kangaskhan, Lapras, Machamp, Omastar, Poliwrath 2+0; Alolan Marowak, Primeape 1+1; the other 11 heroes 1+0.
- Landmarks: rarity 4+ give 4 (Cerulean Cave 3+1, Indigo Plateau 2+2), rarity 2-3 give 3, the rest 2 (14+ HP), 1 (12-13 HP) or 0 (under 12 HP).
- Civilians give 1 personal; Unown and Porygon (rarity 5-9) 1+1; Celebi unchanged.
- Chaos thresholds: rogues and commanders at 6-10 go up by 1; nothing below 5 (only Magneton and Meganium at 5); 13 stays the top.
- Measured (4000 games): rogues on 72% of the time from when they are drawn, commanders 38% from the start of the game.
- Owner's own edits afterwards: `commanders.csv` lost the `passive_keywords` note column; Venusaur threshold 12, Meganium threshold 6 and "Heal 2", Pikachu "location each round", Feraligatr "...while attacking Marks if an enemy villain is at their location" (the game reads "Marks" as heroes and civilians); `marks.csv` Mt Moon 0+2, Pokecenter 2+0.
- `marks.csv`: the column `temp_chaos_on_defeat` is now `personal_chaos_on_defeat` (owner). The game still reads the old name in an old file.

## 2026-12-21 (Donphan, v0.76)

- A location with no card in it is still a location: sideways moves go into it. They stop only at the end of the row or when the mover's two spots there are taken.

## 2026-12-21 (Donphan fix, v0.75)

- "Move ... to the adjacent location on its left/right" (Donphan, Phanpy, pushes) now also goes onto wrecks. Before, a wreck stopped it, so late in a game Donphan almost never rolled.

## 2026-12-21 (ruling 73)
- `marks.csv`: chaos back to the first values of ruling 72: heroes 2 to 5, landmarks 3 to 7 by health. Tauros reads "other heroes at this location and the locations next to it deal 1 more damage".
- `grunts.csv`: Natu ends with "; it attacks".
- `rules.csv`: opening_hand 3, draw_per_round 2, wrecks_to_win 3, landmark_ramp_x10 13, pass_gives_final_turn 2.

## 2026-12-21 (ruling 75)
- Owner's edits to `grunts.csv` and `rogues.csv` (Alolan Geodude (Pixel), Magnemite (Pixel), Magnemite (Shiny Pixel), Diglett (Pixel), Psyduck (Pixel), Chinchou, Sandshrew (Pixel), Goldeen (Pixel), Venonat, Natu, Natu (Pixel), Rhyhorn (Shiny), Lanturn), copied from the game's folder into this one.
- `rules.csv`: new `all_grunts_to_rogues` 0.

## 2026-12-21 (ruling 74)
- `rules.csv`: pass_gives_final_turn 2 -> 0 (a pass ends the round after that turn, as before ruling 73); new `priority_swap` 1 and `mulligan` 1; the notes of the wreck rules speak of turf.
