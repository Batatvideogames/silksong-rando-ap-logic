# Sharpshoal Reef (Bay_Island_Test)

**Game ID:** Bay_Island_Test

**Contributors:** Pyxl

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Submarine | ✓ |
| S2 | The first squib | ✓ |
| S3 | Top of the landward isle | ✓ |
| S4 | Bell 1 | ✓ |
| S5 | Some saltspores | ✓ |
| S6 | Bottom of the steps | ✓ |
| S7 | Coral island 1 | ✓ |
| S8 | Squibiest jiggiest | ✓ |
| S9 | Coral island 2 | ✓ |
| S10 | Bell 2 | ✓ |
| S11 | Crustiest nut | ✓ |
| S12 | Middle nut | ✓ |
| S13 | Right Nut | ✓ |
| S14 | Shard Bundle Nut | ✓ |
| S15 | Coral island 3 | ✓ |
| S16 | Coral island 4 | ✓ |
| S17 | Hornet learns to read | ✓ |
| S18 | Bell 3 | ✓ |
| S19 | Seagul reef | ✓ |
| S20 | Halfway up the spikes | ✓ |
| S21 | Fishing Spot 1 | ✓ |
| S22 | Fishing Spot 2 | ✓ |
| S23 | Fishing Spot 3 | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SUB | bot_sub | Submarine | [Seaswimmer Menu (Bay_Submersible)](../fast-travel/seaswimmer-menu.md) | SR | none |  | Verified | ✓ | represents both boatbug and submarine |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TW | Tall wall | Submarine | The first squib | ( silk soar  AND ( cling grip right OR ledge grab right OR faydown cloak OR Easy scuttlebrace ) ) OR ( Hard scuttlebrace AND clawline left AND faydown cloak ) OR ( Cling grip right AND ( Faydown cloak OR Medium Flea Brew Stall OR Rosary Cannon Pogo OR   (Elite Ball Knowledge AND CBT damage boost off squib AND cling grip right AND Easy [Curveclaw,Pimpillo,Cogfly] use ) ) ) |  | Verified | ✓ | probably some bullshit stall logic to avoid faydown here  exactly. grogo is easier than heal/rune stall 0_0 I'm not adding those lol  FIRST COGFLY SKIP IN SYNTAX HOLY DISCOVERY (easier than rune stall) |
| TW | Tall wall | The first squib | Submarine | None |  | Verified | ✓ |  |
| LI | Landward Isle | The first squib | Top of the landward isle | cling grip right OR easy silk soar cancel OR ( faydown cloak AND ledge grab right AND ( easy pale nails stall x 1 OR easy thread storm stall x 1 OR easy rune rage stall x 1 OR easy flea brew stall x 1 ) ) |  | Verified | ✓ |  |
| LI | Landward Isle | Top of the landward isle | The first squib | None |  | Verified | ✓ |  |
| B1 | Bell 1 | Top of the landward isle | Bell 1 | easy silk soar cancel OR faydown cloak OR ( intended [hunter,wanderer,reaper,architect,shaman,witch,seafarer] pogo AND ( Ledge grab right OR cling grip right ) AND ( Dash left OR clawline left OR sprint left OR sharpdart ) ) |  | Verified | ✓ |  |
| B1 | Bell 1 | Bell 1 | Top of the landward isle | None |  | Verified | ✓ |  |
| S1 | Step 1 | Top of the landward isle | Some saltspores | None |  | Verified | ✓ |  |
| S1 | Step 1 | Some saltspores | Top of the landward isle | Ledge grab left OR cling grip either OR scuttlebrace OR faydown cloak OR ( easy damage boost off saltspore x 1 AND easy drill crystal pogo AND ( easy delvers drill stall OR ledge grab left ) ) |  | Verified | ✓ |  |
| S2 | Step 2 | Some saltspores | Bottom of the steps | None |  | Verified | ✓ |  |
| S2 | Step 2 | Bottom of the steps | Some saltspores | Cling grip left OR ledge grab left OR scuttlebrace OR faydown cloak OR easy delvers drill stall OR easy seafarer pogo OR easy shaman pogo OR easy beast charge OR easy plasmium stall OR easy voltvessels stall x 1 OR easy beast crest heal stall |  | Verified | ✓ |  |
| FLY | I believe i can fly | Bell 1 | Bell 3 | Clawline right x 14 AND drifters cloak AND ( easy shaman pogo OR faydown cloak OR easy pogo off heavy groll OR easy wanderer pogo OR easy seafarer pogo OR easy reaper pogo ) |  | Verified | ✓ |  |
| SQ1 | Squibing it | Bottom of the steps | Squibiest jiggiest | ( Swim AND ( ledge grab left OR cling grip left OR faydown cloak OR easy damage boost off saltspore OR easy pogo Off saltspore OR easy [hunter,wanderer] voltvessels water pogo OR easy [seafarer,shaman] pogo OR easy delver's drill stall ) ) OR ( hard damage boost off saltspore 2 AND hard shaman pogo AND drifters AND clawline left 2 AND ( ledge grab left OR cling grip left ) ) |  | Verified | ✓ | Cant really test more methods here cause cant despawn saltspores who just force you up  Added some of them |
| SQ2 | Jigging it | Coral island 1 | Squibiest jiggiest | ( Swim AND ( ledge grab left OR cling grip left OR faydown cloak OR easy damage boost off saltspore OR easy pogo Off saltspore OR easy [hunter,wanderer,seafarer] voltvessels water pogo ) ) OR ( hard damage boost off saltspore 2 AND hard shaman pogo AND drifters AND clawline left 2 AND ( ledge grab left OR cling grip left ) ) |  | Verified | ✓ |  |
| SQ2 | Jigging it | Squibiest jiggiest | Coral island 1 | swim AND ( cling grip right OR ( Faydown cloak AND Ledge grab right ) OR scuttlebrace ) |  | Verified | ✓ |  |
| SQ1 | Squibing it | Squibiest jiggiest | Bottom of the steps | Swim AND hard shaman pogo AND medium pogo off saltspore |  | Verified | ✓ |  |
| C1 | Coral 1 | Bottom of the steps | Coral island 1 | sprint right OR dash right OR ( swim AND cling grip right ) OR clawline right OR faydown cloak OR drifters cloak OR sharpdart |  | Verified | ✓ |  |
| C1 | Coral 1 | Coral island 1 | Bottom of the steps | ( Faydown AND ( Drifters cloak OR clawline left OR sprint left OR dash left OR sharpdart ) ) OR ( cling grip left AND ( Clawline left OR ( Faydown cloak AND easy pogo off saltspore ) OR drifters cloak ) ) |  | Verified | ✓ |  |
| C2 | Coral 2 | Coral island 1 | Coral island 2 | None |  | Verified | ✓ |  |
| C2 | Coral 2 | Coral island 2 | Coral island 1 | ledge grab either OR cling grip either OR faydown cloak OR easy silk soar cancel OR sprint left OR dash left OR clawline left OR sharpdart OR drifters cloak OR medium cross stitch stall x 3 OR easy beast pogo OR easy voltvessels stall x 1 OR easy plasmium stall x 2 |  | Verified | ✓ |  |
| C3 | Coral 3 | Coral island 2 | Crustiest nut | clawline right OR sharpdart OR ( sprint right AND ( Dash right OR faydown cloak OR drifters cloak OR ( medium air bind stall AND ( medium hunter pogo OR easy architect pogo ) ) OR ( ( medium wanderer charge OR easy reaper charge ) AND medium air bind stall AND ledge grab right ) OR easy beast pogo OR easy seafarer charge ) ) OR ( Faydown cloak AND ( Drifters cloak OR dash right ) ) |  | Verified | ✓ | definately a tonne more combos for this one will back to it after christmas |
| C3 | Coral 3 | Crustiest nut | Coral island 2 | ( Swim AND ( ledge grab left OR cling grip left OR  faydown cloak ) ) OR easy shaman scuttle slide OR drifters cloak OR clawline left OR sharpdart OR sprint left OR ( easy beast crest bind stall AND easy beast crest pogo ) |  | Verified | ✓ |  |
| F1 | Fishin | Submarine | Fishing Spot 1 | None |  | Verified | ✓ |  |
| F2 | Fishin 2 | Squibiest jiggiest | Fishing Spot 2 | None |  | Verified | ✓ |  |
| F3 | Fishin 3 | Coral island 1 | Fishing Spot 2 | None |  | Verified | ✓ |  |
| F4 | Fishin 4 | Coral island 2 | Fishing Spot 2 | None |  | Verified | ✓ |  |
| F5 | Fishin 5 | Crustiest nut | Fishing Spot 2 | None |  | Verified | ✓ |  |
| F6 | Fishin  6 | Coral island 3 | Fishing Spot 2 | None |  | Verified | ✓ |  |
| F7 | Fishin 7 | Coral island 4 | Fishing Spot 2 | None |  | Verified | ✓ |  |
| F8 | Fishin 8 | Hornet learns to read | Fishing Spot 2 | None |  | Verified | ✓ |  |
| F9 | Fishin 9 | Bottom of the steps | Fishing Spot 2 | None |  | Verified | ✓ |  |
| F10 | Fishin 10 | Seagul reef | Fishing Spot 3 | None |  | Verified | ✓ |  |
| B2 | Bell 2 | Crustiest nut | Bell 2 | Faydown cloak  OR ( ( Sharpdart x 2 OR Clawline left x 2 OR ( Medium beast pogo AND medium beast bind stall ) ) AND ( Ledge grab left OR cling grip left OR easy shaman pogo OR ( wanderer longclaw down AND medium wanderer pogo AND easy air bind stall ) OR medium reaper pogo OR easy seafarer pogo OR easy delvers drill stall OR hard voltvessels stall OR hard plasmium stall ) ) OR ( Medium beast pogo AND medium beast bind stall AND hard reserve bind stall ) OR  Medium shaman scuttle slide |  | Verified | ✓ |  |
| B2 | Bell 2 | Bell 2 | Crustiest nut | None |  | Verified | ✓ |  |
| B22 | Bell 2 2 | Coral island 1 | Bell 2 | easy reaper pogo OR easy shaman pogo OR  ( Faydown cloak AND ( easy damage boost x 1 OR clawline right x 1 OR spike pogo ) )  OR ( easy damage boost x 1 AND ( ( easy drill crystal pogo AND easy delvers drill stall x 3 ) OR easy wanderer pogo OR easy beast pogo OR medium architect pogo ) ) |  | Verified | ✓ | spike pogo doable with all crests |
| B22 | Bell 2 2 | Bell 2 | Coral island 1 | None |  | Verified | ✓ |  |
| MN | Middle nut | Crustiest nut | Middle nut | clawline right OR sprint right OR sharpdart OR easy beast pogo OR easy voltvessels stall x 3 OR easy flea brew stall x 3 OR easy plasmium stall x 4 OR drifters OR faydown OR ( ledge grab right AND ( Dash right ) )  OR easy shaman scuttle slide |  | Verified | ✓ |  |
| MN | Middle nut | Middle nut | Crustiest nut | sprint left OR dash left OR drifters OR faydown OR clawline left OR sharpdart OR ( easy rune rage stall AND medium shaman pogo ) OR  easy hunter pogo OR ( ( easy rune rage stall OR easy heal stall ) AND ( easy wanderer charge OR easy reaper charge OR easy witch charge ) ) OR easy beast pogo OR easy architect pogo OR easy shaman scuttle slide OR easy plasmium stall x 2 OR  flea brew OR easy voltvessels stall x 2 OR easy flintslate stall x 3 |  | Verified | ✓ |  |
| C4 | Coral island 3 | Crustiest nut | Coral island 3 | sprint right OR dash right OR drifters OR faydown OR clawline right OR sharpdart OR ( easy rune rage stall AND medium shaman pogo ) OR  easy hunter pogo OR ( ( easy rune rage stall OR easy heal stall ) AND ( easy wanderer charge OR easy reaper charge OR easy witch charge ) ) OR easy beast pogo OR easy architect pogo OR easy shaman scuttle slide OR easy plasmium stall x 2 OR  flea brew OR easy voltvessels stall x 2 OR easy flintslate stall x 3 OR swim |  | Verified | ✓ |  |
| C4 | Coral island 3 | Coral island 3 | Crustiest nut | ( ( medium shaman pogo OR ledge grab left OR easy seafarer pogo OR easy delvers drill stall OR easy plasmium stall OR easy voltvessels stall ) AND ( sprint left OR drifters ) ) OR faydown OR clawline left OR sharpdart OR easy shaman scuttle slide |  | Verified | ✓ | Id say from this transition i got lazy and sick of this fuckass room, if anyone wants to add logic all the transitions below this were kind of rushed |
| NUT | Nut drop | Middle nut | Coral island 3 | None |  | Verified | ✓ |  |
| NUT | Nut drop | Coral island 3 | Middle nut | ( Faydown AND ( ledge grab either OR easy shaman pogo OR clawline either ) ) |  | Verified | ✓ | kind of a useless transtion but has a couple things but not gonna put the effort in here |
| RN | Right Nut | Middle nut | Right Nut | Sprint right OR ( ledge grab right AND Dash right ) OR clawline right OR sharpdart OR faydown cloak OR Easy beast pogo OR drifters OR easy plasmium stall x 4 OR medium flea brew stall x 4 |  | Verified | ✓ | still not sure these are spikes cause you can naked them |
| RN | Right Nut | Right Nut | Middle nut | sprint left OR dash left OR drifters OR faydown OR clawline left OR sharpdart OR ( easy rune rage stall AND medium shaman pogo ) OR  easy hunter pogo OR ( ( easy rune rage stall OR easy heal stall ) AND ( easy wanderer charge OR easy reaper charge OR easy witch charge ) ) OR easy beast pogo OR easy architect pogo OR easy shaman scuttle slide OR easy plasmium stall x 2 OR  flea brew OR easy voltvessels stall x 2 OR easy flintslate stall x 3 |  | Verified | ✓ |  |
| C5 | Coral island 4 | Coral island 3 | Coral island 4 | ( swim AND ( ledge grab right OR Cling grip right ) )  OR Sprint right OR Drifters cloak OR clawline right OR sharpdart OR easy shaman scuttle slide OR easy [hunter,wanderer,seafarer] voltwater pogo |  | Verified | ✓ | ( ( swim storage AND ( damage boost x 2 AND hard drill crystal pogo AND easy seafarer bind stall ) ) ) incase swim storage i found i gets added |
| C5 | Coral island 4 | Coral island 4 | Coral island 3 | Swim OR dash left OR sprint left OR drifters OR faydown OR clawline left OR sharpdart OR easy shaman scuttle slide OR easy [hunter,wanderer,seafarer] voltwater pogo |  | Verified | ✓ |  |
| RNN | Right nut nut | Right Nut | Shard Bundle Nut | ledge grab right OR cling grip right OR easy delvers drill stall OR faydown OR clawline right x 2 OR sharpdart x 2 OR drifters OR easy shaman pogo OR medium plasmium stall |  | Verified | ✓ |  |
| RNN | Right nut nut | Shard Bundle Nut | Right Nut | sprint left OR clawline left OR sharpdart OR faydown OR drifters OR ( ledge grab left AND dash left ) OR easy beast pogo OR easy shaman scuttle slide |  | Verified | ✓ |  |
| CN1 | Coral nut 1 | Right Nut | Coral island 4 | None |  | Verified | ✓ |  |
| CN1 | Coral nut 1 | Coral island 4 | Right Nut | faydown cloak OR ( ( ledge grab either OR cling grip either ) AND ( sprint left OR clawline left OR sharpdart OR faydown OR drifters OR ( ledge grab left AND dash left ) OR easy beast pogo OR easy shaman scuttle slide ) ) |  | Verified | ✓ |  |
| CN2 | Coral nut 2 | Coral island 4 | Shard Bundle Nut | faydown cloak OR ( ( ledge grab either OR cling grip either ) AND ( ledge grab right OR cling grip right OR easy delvers drill stall OR faydown OR clawline right x 2 OR sharpdart x 2 OR drifters OR easy shaman pogo OR medium plasmium stall ) ) |  | Verified | ✓ |  |
| CN2 | Coral nut 2 | Shard Bundle Nut | Coral island 4 | None |  | Verified | ✓ |  |
| HCR | Hornet can read | Coral island 4 | Hornet learns to read | medium pogo off winged hermit OR faydown cloak |  | Verified | ✓ |  |
| HCR | Hornet can read | Hornet learns to read | Coral island 4 | None |  | Verified | ✓ |  |
| HCN | Hornet can nut | Shard Bundle Nut | Hornet learns to read | None |  | Verified | ✓ |  |
| HCN | Hornet can nut | Hornet learns to read | Shard Bundle Nut | None |  | Verified | ✓ | ( if someone disagrees and thinks this is proficient movement lmk and ill add some more option ) |
| DRP | Drop | Bell 3 | Hornet learns to read | None |  | Verified | ✓ |  |
| DR2 | Drop 2 | Bell 3 | Shard Bundle Nut | sprint left OR dash left OR drifters OR faydown OR clawline left OR sharpdart OR easy hunter pogo OR easy reaper pogo OR easy wanderer pogo OR easy beast pogo OR easy witch pogo OR easy architect pogo OR easy seafarer pogo OR easy shaman pogo OR easy rune rage stall OR easy thread storm stall OR easy cross stitch stall OR easy pale nails stall OR easy flea brew stall OR easy plasmium stall OR easy delvers drill stall OR easy flintslate stall OR easy voltvessels stall OR easy air bind stall |  | Verified | ✓ |  |
| SWM | Swimmin | Coral island 4 | Seagul reef | ( Swim OR ( Clawline Right x 4 AND drifters cloak AND proficient movement ) ) AND ( Cling grip both OR medium scuttlebrace OR ( cling grip right AND faydown cloak ) ) |  | Verified | ✓ |  |
| SWM | Swimmin | Seagul reef | Coral island 4 | Swim AND ( faydown cloak OR cling grip left OR ledge grab left OR easy [hunter,wanderer,seafarer] voltwater pogo ) |  | Verified | ✓ |  |
| SW2 | Swimmin 2 | Hornet learns to read | Seagul reef | ( Swim OR ( Clawline Right x 3 AND drifters cloak AND proficient movement ) ) AND ( Cling grip both OR medium scuttlebrace OR ( cling grip right AND faydown cloak ) ) |  | Verified | ✓ |  |
| SPT | Spike steps | Seagul reef | Halfway up the spikes | Faydown cloak AND  ( clawline left x 1 OR sharpdart x 1 ) AND ( cling grip left OR ( clawline left x 1 OR sharpdart x 1 ) ) |  | Verified | ✓ | not sure if this works the way i think it does,  does the 2 instances of x 1 in an AND add them up to an x 2? - Pyxl 1/1/27 |
| SPT | Spike steps | Halfway up the spikes | Seagul reef | clawline right OR sharpdart OR drifters OR easy shaman scuttle slide OR ( Faydown AND cling grip left ) OR ( sprint right AND faydown cloak AND dash right ) |  | Verified | ✓ |  |
| GP2 | spike stpes 2 | Bell 3 | Halfway up the spikes | None |  | Verified | ✓ |  |
| GP2 | spike stpes 2 | Halfway up the spikes | Bell 3 | Faydown cloak AND ( cling grip left OR easy scuttlebrace ) |  | Verified | ✓ |  |
| DR3 | Drop 3 | Bell 3 | Coral island 4 | None |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Brig Key | Seagul reef | prereq Scourer Fight |  | Verified | collectible | ✓ |  |
| 2 | Sharpshoal Reef Shard Bundle | Shard Bundle Nut | None |  | Verified | collectible | ✓ |  |
| 3 | Sharpshoal reef squib jig | Squibiest jiggiest | None |  | Verified | collectible | ✓ |  |
| 4 | Sub Bench | Submarine | None |  | Verified | bench | ✓ |  |
| 5 | Use Sharpshoal Reef Telescope | Seagul reef | prereq Bell 1 AND prereq Bell 2 AND prereq Bell 3 AND prereq Bell 4 AND ( elite ball knowledge OR prereq puzzle instructions ) |  | Verified | event | ✓ | discovers scourer's fort |
| 6 | Puzzle instructions | Hornet learns to read | None |  | Verified | lore | ✓ |  |
| 7 | Bell 1 | Bell 1 | None |  | Verified | event | ✓ |  |
| 8 | Bell 2 | Bell 2 | None |  | Verified | event | ✓ |  |
| 9 | Bell 3 | Bell 3 | None |  | Verified | event | ✓ |  |
| 10 | Bell 4 | Seagul reef | None |  | Verified | event | ✓ |  |
| 11 | Fishing Spot 1 — Bay Reef Left | Fishing Spot 1 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |
| 12 | Fishing Spot 2 — Bay Reef Mid | Fishing Spot 2 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |
| 13 | Fishing Spot 3 — Bay Reef Right | Fishing Spot 3 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |
| 14 | Groll 1 | Seagul reef | None |  | Verified | enemy | ✓ |  |
| 15 | Groll 2 | Seagul reef | None |  | Verified | enemy | ✓ |  |
| 16 | Groll 3 | Seagul reef | None |  | Verified | enemy | ✓ |  |
| 17 | Scourer Cannoneer 1 | Seagul reef | prereq Captain Blueblood Boss Fight IN hatchery rock AND prereq Abersham the Insatiable Salty Shell Boss Fight IN the salty shell island |  | Verified | enemy | ✓ | Spawn conditions: upgradedSeafarerCrest=true, bayHugeGullChasedFromTavern=true |
| 18 | Scourer Rigfly 1 | Seagul reef | prereq Captain Blueblood Boss Fight IN hatchery rock AND prereq Abersham the Insatiable Salty Shell Boss Fight IN the salty shell island |  | Verified | enemy | ✓ | Spawn conditions: upgradedSeafarerCrest=true, bayHugeGullChasedFromTavern=true |
| 19 | Scourer Breacher 1 | Seagul reef | prereq Captain Blueblood Boss Fight IN hatchery rock AND prereq Abersham the Insatiable Salty Shell Boss Fight IN the salty shell island |  | Verified | enemy | ✓ | Spawn conditions: upgradedSeafarerCrest=true, bayHugeGullChasedFromTavern=true |
| 20 | Scourer Breacher 2 | Seagul reef | prereq Captain Blueblood Boss Fight IN hatchery rock AND prereq Abersham the Insatiable Salty Shell Boss Fight IN the salty shell island |  | Verified | enemy | ✓ | Spawn conditions: upgradedSeafarerCrest=true, bayHugeGullChasedFromTavern=true |
| 21 | Scourer Breacher 3 | Seagul reef | prereq Captain Blueblood Boss Fight IN hatchery rock AND prereq Abersham the Insatiable Salty Shell Boss Fight IN the salty shell island |  | Verified | enemy | ✓ | Spawn conditions: upgradedSeafarerCrest=true, bayHugeGullChasedFromTavern=true |
| 22 | Scourer Pinchclaw 1 | Seagul reef | prereq Captain Blueblood Boss Fight IN hatchery rock AND prereq Abersham the Insatiable Salty Shell Boss Fight IN the salty shell island |  | Verified | enemy | ✓ | Spawn conditions: upgradedSeafarerCrest=true, bayHugeGullChasedFromTavern=true |
| 23 | Scourer Pinchclaw 2 | Seagul reef | prereq Captain Blueblood Boss Fight IN hatchery rock AND prereq Abersham the Insatiable Salty Shell Boss Fight IN the salty shell island |  | Verified | enemy | ✓ | Spawn conditions: upgradedSeafarerCrest=true, bayHugeGullChasedFromTavern=true |
| 24 | Scourer Rigfly 2 | Seagul reef | prereq Captain Blueblood Boss Fight IN hatchery rock AND prereq Abersham the Insatiable Salty Shell Boss Fight IN the salty shell island |  | Verified | enemy | ✓ | Spawn conditions: upgradedSeafarerCrest=true, bayHugeGullChasedFromTavern=true |
| 25 | Scourer Rigfly 3 | Seagul reef | prereq Captain Blueblood Boss Fight IN hatchery rock AND prereq Abersham the Insatiable Salty Shell Boss Fight IN the salty shell island |  | Verified | enemy | ✓ | Spawn conditions: upgradedSeafarerCrest=true, bayHugeGullChasedFromTavern=true |
| 26 | Scourer Cannoneer 2 | Seagul reef | prereq Captain Blueblood Boss Fight IN hatchery rock AND prereq Abersham the Insatiable Salty Shell Boss Fight IN the salty shell island |  | Verified | enemy | ✓ | Spawn conditions: upgradedSeafarerCrest=true, bayHugeGullChasedFromTavern=true |
| 27 | Harpoon Hermit 1 | Coral island 4 | None |  | Verified | enemy | ✓ |  |
| 28 | Winged Hermit 1 | Bell 2 | None |  | Verified | enemy | ✓ |  |
| 29 | Harpoon Hermit 2 | Coral island 1 | None |  | Verified | enemy | ✓ |  |
| 30 | Heavy Groll 1 | Bell 3 | None |  | Verified | enemy | ✓ |  |
| 31 | Hook Hermit 1 | Coral island 4 | None |  | Verified | enemy | ✓ |  |
| 32 | Winged Hermit 2 | Coral island 3 | None |  | Verified | enemy | ✓ |  |
| 33 | Groll 4 | Bell 1 | None |  | Verified | enemy | ✓ |  |
| 34 | Hook Hermit 2 | Coral island 3 | None |  | Verified | enemy | ✓ |  |
| 35 | Squib 1 | The first squib | None |  | Verified | enemy | ✓ |  |
| 36 | Hook Hermit 3 | Coral island 2 | None |  | Verified | enemy | ✓ |  |
| 37 | Hook Hermit 4 | Coral island 2 | None |  | Verified | enemy | ✓ |  |
| 38 | Heavy Groll 2 | Bell 1 | None |  | Verified | enemy | ✓ |  |
| 39 | Hook Hermit 5 | Hornet learns to read | None |  | Verified | enemy | ✓ |  |
| 40 | Groll 5 | Seagul reef | None |  | Verified | enemy | ✓ |  |
| 41 | Groll 6 | Seagul reef | None |  | Verified | enemy | ✓ |  |
| 42 | Groll 7 | Seagul reef | None |  | Verified | enemy | ✓ |  |
| 43 | Saltspore 1 | Some saltspores | None |  | Verified | enemy | ✓ |  |
| 44 | Saltspore 2 | Some saltspores | None |  | Verified | enemy | ✓ |  |
| 45 | Saltspore 3 | Squibiest jiggiest | None |  | Verified | enemy | ✓ |  |
| 46 | Saltspore 4 | Squibiest jiggiest | None |  | Verified | enemy | ✓ |  |
| 47 | Saltspore 5 | Coral island 1 | None |  | Verified | enemy | ✓ |  |
| 48 | Saltspore 6 | Coral island 1 | None |  | Verified | enemy | ✓ |  |
| 49 | Saltspore 7 | Coral island 1 | None |  | Verified | enemy | ✓ |  |
| 50 | Scourer Fight | Seagul reef | prereq THE Captain Blueblood Boss Fight AND prereq THE Abersham the Insatiable Salty Shell Boss Fight AND Combat Requirements |  | Verified | gauntlet |  |  |

## Room Images

### Connections

[![Connections for Sharpshoal Reef (Bay_Island_Test)](../00-annotations/undersea/sharpshoal-reef-connections.png)](../00-annotations/undersea/sharpshoal-reef-connections.png)

### Checks

[![Checks for Sharpshoal Reef (Bay_Island_Test)](../00-annotations/undersea/sharpshoal-reef-checks.png)](../00-annotations/undersea/sharpshoal-reef-checks.png)

### Scene

[![Scene for Sharpshoal Reef (Bay_Island_Test)](../00-annotations/undersea/sharpshoal-reef-scene.png)](../00-annotations/undersea/sharpshoal-reef-scene.png)
