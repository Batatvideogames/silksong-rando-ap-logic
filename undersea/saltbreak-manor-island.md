# Saltbreak Manor Island (Bay_Mansion)

**Game ID:** Bay_Mansion

**Contributors:** Pilky

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | groll nest | ✓ |
| S2 | secret entrance | ✓ |
| S3 | roof main | ✓ |
| S4 | roof right | ✓ |
| S5 | main entrance | ✓ |
| S6 | lower entrance | ✓ |
| S7 | outside paintroom | ✓ |
| S8 | balcony | ✓ |
| S9 | fishing shelter | ✓ |
| S10 | museum shortcut | ✓ |
| S11 | Fishing Spot 1 | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| L | left1 | balcony | [Saltbreak Manor Main Floor (Bay_Mansion_Interior_top)](saltbreak-manor-main-floor.md) | R | none |  | Verified | ✓ |  |
| B | bot1 | roof main | [Saltbreak Manor Main Floor (Bay_Mansion_Interior_top)](saltbreak-manor-main-floor.md) | T | none |  | Verified | ✓ |  |
| R3 | right3 | museum shortcut | [Saltbreak Manor Museum (Bay_Mansion_Interior)](saltbreak-manor-museum.md) | L1 | none |  | Verified | ✓ |  |
| R4 | right4 | lower entrance | [Saltbreak Manor Museum (Bay_Mansion_Interior)](saltbreak-manor-museum.md) | L2 | activate lower door button IN saltbreak manor museum |  | Verified | ✓ |  |
| R1 | right1 | outside paintroom | [Saltbreak Manor Main Floor (Bay_Mansion_Interior_top)](saltbreak-manor-main-floor.md) | L1 | none |  | Verified | ✓ |  |
| R2 | right2 | main entrance | [Saltbreak Manor Main Floor (Bay_Mansion_Interior_top)](saltbreak-manor-main-floor.md) | L2 | none |  | Verified | ✓ |  |
| L2 | left2 | secret entrance | [Saltbreak Manor Museum (Bay_Mansion_Interior)](saltbreak-manor-museum.md) | R | clear L2 plank |  | Verified | ✓ |  |
| SUB | bot_sub | lower entrance | [Seaswimmer Menu (Bay_Submersible)](../fast-travel/seaswimmer-menu.md) | SB | none |  | Verified | ✓ | represents both boatbug and submarine |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| PR | paintroom entrance | roof main | outside paintroom | break wall right |  | Verified | ✓ |  |
| PR | paintroom entrance | outside paintroom | roof main | cling grip right OR easy scuttlebrace OR (faydown AND ((medium bind stall OR easy beast bind stall) AND ledge grab right)) |  | Verified | ✓ |  |
| PD | paintroom drop | outside paintroom | main entrance | none |  | Verified | ✓ |  |
| PD | paintroom drop | main entrance | outside paintroom | faydown AND drifters AND hard damage boost x 7 AND clawline right AND ledge grab right |  | Verified | ✓ | needs more experimentation  How the hell did you find this one - Pyxl |
| UN | up to nest | roof main | groll nest | cling grip either OR easy scuttlebrace OR (faydown AND easy enemy pogo off groll) OR (easy shaman pogo AND medium enemy pogo off groll) |  | Verified | ✓ |  |
| UN | up to nest | groll nest | roof main | none |  | Verified | ✓ |  |
| RH | roof hop | roof right | roof main | easy enemy pogo off groll  OR faydown OR cling grip left OR ledge grab left OR easy [shaman,seafarer] pogo OR easy beast bind stall OR easy beast charge OR easy [plasmium,voltvessels,delvers drill] stall |  | Verified | ✓ |  |
| RH | roof hop | roof main | roof right | none |  | Verified | ✓ |  |
| RD | right drop | roof right | balcony | none |  | Verified | ✓ |  |
| RD | right drop | balcony | roof right | cling grip left OR (easy silk soar cancel AND faydown) OR (medium silk soar cancel AND ledge grab left) |  | Verified | ✓ |  |
| BD | balcony drop | balcony | fishing shelter | drifters OR sprint right OR clawline right OR sharpdart OR easy [hunter,architect,beast] pogo OR (faydown AND (dash right OR flea brew)) OR (flea brew AND (easy flea brew stall OR dash right)) |  | Verified | ✓ |  |
| SP | secret path | fishing shelter | secret entrance | (swim AND ((faydown AND medium scuttlebrace AND (clawline right OR (sharpdart AND medium shaman pogo))) OR ((medium beast bind stall OR faydown) AND cling grip left AND (cling grip right OR easy scuttlebrace OR sharpdart OR clawline right)))) | TODO | Verified | ✓ | should be possible with clawline,flintslate,voltwater |
| SP | secret path | secret entrance | fishing shelter | swim AND (dash left OR clawline left OR sharpdart OR drifters OR easy beast pogo OR (faydown AND (cling grip right OR flea brew OR medium [flintslate,plasmium] stall OR easy voltvessels stall OR easy [hunter,architect] pogo))) | TODO | Verified | ✓ | " |
| FC | first climb | lower entrance | main entrance | Faydown AND cling grip right | TODO | Verified | ✓ | Just passing by. Possible without faydown with seafarer pogo and clawlines. Did whole island yesterday in vanilla without drifters and faydown ;)  Witch pogo is also goated, cling grip right and dash/clawline both is enough   - the problem is that once the door is open you need extra height to reach the wall  - ive already reported the door to the smart people |
| FC | first climb | main entrance | lower entrance | none |  | Verified | ✓ |  |
| MC | museum climb | lower entrance | museum shortcut | clear museum exit plank IN saltbreak manor museum AND (faydown AND ((cling grip right OR easy [shaman] pogo OR (easy scuttlebrace AND clawline left) OR (easy [beast] pogo AND (clawline right OR sharpdart OR easy scuttlebrace)))  OR (cling grip right AND ((easy beast bind stall AND medium beast pogo) OR ((medium bind stall OR medium [plasmium,flea brew,rune rage,pale nails,thread storm,cross stitch] stall OR medium shaman pogo OR (proficient movement AND (clawline right OR sharpdart))) AND (drifters OR clawline left OR dash left)))))) |  | Verified | ✓ |  |
| MC | museum climb | museum shortcut | lower entrance | clear museum exit plank IN saltbreak manor museum |  | Verified | ✓ |  |
| MD | museum drop | main entrance | museum shortcut | clear museum exit plank IN saltbreak manor museum AND (((clawline right OR sharpdart) AND (cling grip right OR medium scuttlebrace OR faydown)) OR (faydown AND (easy shaman pogo OR ledge grab right))) |  | Verified | ✓ |  |
| MD | museum drop | museum shortcut | main entrance | clear museum exit plank IN saltbreak manor museum AND ( Faydown cloak AND ( Clawline left OR sharp dart OR drifters cloak ) ) |  | Verified | ✓ |  |
| F1 | Gone fishing | lower entrance | Fishing Spot 1 | None |  | Verified |  |  |
| F2 | Gone fishing again | fishing shelter | Fishing Spot 1 | None |  | Verified |  |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Saltbreak Manor - Heavy Rosary Necklace | groll nest | none |  | Verified | collectible | ✓ |  |
| 2 | RestBench_Boat | lower entrance | None |  | Verified | bench | ✓ |  |
| 3 | L2 plank | secret entrance | break wall left |  | Verified | blockade | ✓ |  |
| 4 | manor plaque | lower entrance | none |  | Verified | lore | ✓ |  |
| 5 | Rosary/Shard Nest 1 | roof right | none |  | Verified | resource | ✓ | these are small resource nests that contain Rosaries AND Shell shards so idk how they should be dealt with |
| 6 | Rosary/Shard Nest 2 | roof right | none |  | Verified | resource | ✓ | " |
| 7 | Fishing Spot 1 — Bay Mansion | Fishing Spot 1 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |
| 8 | Kuttler 1 | fishing shelter | None |  | Verified | enemy | ✓ |  |
| 9 | Heavy Groll 1 | groll nest | None |  | Verified | enemy | ✓ |  |
| 10 | Groll 1 | roof right | None |  | Verified | enemy | ✓ |  |
| 11 | Groll 2 | roof right | None |  | Verified | enemy | ✓ |  |
| 12 | Groll 3 | roof main | None |  | Verified | enemy | ✓ |  |
| 13 | Kuttler 2 | fishing shelter | None |  | Verified | enemy | ✓ |  |
| 14 | Groll 4 | roof main | None |  | Verified | enemy | ✓ |  |
| 15 | Groll 5 | roof main | None |  | Verified | enemy | ✓ |  |
| 16 | Groll 7 | roof main | None |  | Verified | enemy | ✓ |  |

## Room Images

### Connections

[![Connections for Saltbreak Manor Island (Bay_Mansion)](../00-annotations/undersea/saltbreak-manor-island-connections.png)](../00-annotations/undersea/saltbreak-manor-island-connections.png)

### Checks

[![Checks for Saltbreak Manor Island (Bay_Mansion)](../00-annotations/undersea/saltbreak-manor-island-checks.png)](../00-annotations/undersea/saltbreak-manor-island-checks.png)

### Scene

[![Scene for Saltbreak Manor Island (Bay_Mansion)](../00-annotations/undersea/saltbreak-manor-island-scene.png)](../00-annotations/undersea/saltbreak-manor-island-scene.png)
