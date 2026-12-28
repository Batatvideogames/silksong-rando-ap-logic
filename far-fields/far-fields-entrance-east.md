# Far Fields Entrance East (Bone_East_02)

**Game ID:** Bone_East_02

**Contributors:** herounit, hutyrix, Cry

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | deep docks platform | ✓ |
| S2 | main pathway | ✓ |
| S3 | ceiling exit platform | ✓ |
| S4 | main platforms | ✓ |
| S5 | Fishing Spot 1 | ✓ |

## Explanations

| Name | Reference | Notes |
| --- | --- | --- |
| [Cling Grip Right Climb](https://youtu.be/U3jN-lnbabc) | Cling Grip Right Climb | Demonstrates the wall jump with cling grip right alone to reach the ceiling exit platforms&#46; |
| [Exit Ledge Jump](https://youtu.be/U3jN-lnbabc?t=7) | Exit Ledge Jump | Shows the ledge jump usable to cling grip the exit ceiling&#39;s right wall&#46; |
| [Exit Step Jump](https://youtu.be/U3jN-lnbabc?t=18) | Exit Step Jump | Shows a stepjump used to reach and cling grip off the exit ceiling&#39;s right wall&#46; |
| [Max Height Jump Exit](https://youtu.be/U3jN-lnbabc?t=29) | Max Height Jump Exit | Demonstrates it is possible to reach the right wall with just a precise max height ground jump&#46; |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C | top1 | ceiling exit platform | [Far Fields Deep Docks Loopback (Bone_East_15)](far-fields-deep-docks-loopback.md) | F | silk soar OR faydown cloak OR cling grip left OR &#40;cling grip right AND &#40;&#40;Elite Ball Knowledge AND ledge grab left (see [Exit Ledge Jump](https://youtu.be/U3jN-lnbabc?t=7))&#41; OR &#40;&#40;proficient movement (see [Max Height Jump Exit](https://youtu.be/U3jN-lnbabc?t=29))&#41; OR &#40;easy stepjump either (see [Exit Step Jump](https://youtu.be/U3jN-lnbabc?t=18))&#41;&#41;&#41;&#41; OR easy scuttlebrace |  | Verified | ✓ | car barely make it up with faydown cloak |
| L | left1 | deep docks platform | [Deep Docks Bellshrine (Bellshrine_05)](../deep-docks/deep-docks-bellshrine.md) | R | ( bellshrinesanity off AND activate deep docks bellshrine switch IN deep docks bellshrine )  OR ( bellshrinesanity on AND have bell deep docks ) |  | Verified | ✓ | must keep in sync with other side |
| R | right1 | main pathway | [Far Fields Entrance West (Bone_East_02b)](far-fields-entrance-west.md) | L | none |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RJ | running jump | deep docks platform | main pathway | run right OR faydown cloak  OR sharpdart  OR clawline right OR ( silk soar AND (drifters OR easy [hunter,beast,architect] pogo)) OR ( ( ledge grab right OR cling grip right OR medium beast pogo ) AND ( dash right OR drifter's cloak OR flea brew ) ) OR (easy shaman pogo AND drifters)  OR ( cling grip right AND (medium [voltvessels,plasmium] stall OR medium [parry,pale nails] stall 2 ) ) OR (easy beast pogo AND easy [air bind,thread storm,parry,rune rage,pale nails,flintslate,flea brew,plasmium] stall) OR (medium beast pogo AND ledge grab left AND medium voltvessels stall) OR (proficient movement AND cling grip both AND (easy [beast,shaman] pogo OR easy architect needle strike OR easy beast charge OR architect hit right OR medium [air bind,thread storm,parry,rune rage,pale nails] stall OR medium naked pogo)) OR (proficient movement AND medium naked heal stall AND cling grip right) OR (proficient movement AND cling grip left AND hard heal stall AND ledge grab right) OR (cbt hunter heal stall AND cling grip right) OR (cbt hunter pogo AND cling grip both (don't overcommit horizontal movement, you can't hit right wall)) |  | Verified | ✓ | couldn't get beast crest pogo to work, but might be possible  beast crest pogo works with something extra, like flintslate, or ledge grab left and volt |
| RJ | running jump | main pathway | deep docks platform | ledge grab left  OR run left OR dash left  OR easy [hunter, reaper, beast, witch, architect, seafarer, shaman, naked] pogo OR easy [wanderer, beast, architect] needle strike  OR architect slash left OR flea brew OR sharpdart OR faydown OR drifters OR easy [air bind,thread storm,parry,rune rage,pale nails,delvers drill,voltvessels,flintslate,plasmium] stall |  | Verified | ✓ | Always possible unless wanderer |
| V1 | vertical 1 | main pathway | ceiling exit platform | silk soar  OR &#40;faydown cloak AND &#40;cling grip right OR &#40;ledge grab right AND dash right AND &#40;clawline right OR easy architect needle strike OR easy beast needle strike&#41;&#41; OR clawline right x 2 &#41;&#41; OR &#40;proficient movement AND cling grip right (see [Cling Grip Right Climb](https://youtu.be/U3jN-lnbabc))&#41; |  | Verified | ✓ |  |
| V1 | vertical 1 | ceiling exit platform | main pathway | none (falling) |  | Verified | ✓ |  |
| V2 | vertical 2 | main pathway | main platforms | faydown cloak  OR (proficient movement AND scuttlebrace)  OR cling grip either OR easy beast needle strike  OR (easy shaman pogo AND easy pogo off Flapping Fertid) OR (ledge grab either AND (run OR dash right)) OR (drifters AND ledge grab right) OR (elite ball knowledge (pogo blasted rock, possible even with seafarer)) |  | Verified | ✓ | new logic to right main platform |
| V2 | vertical 2 | main platforms | main pathway | none (falling) |  | Verified | ✓ |  |
| GO | gap out | main platforms | ceiling exit platform | Normal World Spawn AND (faydown cloak OR clawline right OR sharpdart OR run right OR dash right OR drifters OR easy beast pogo OR easy scuttlebrace  OR easy flea brew stall 2 OR medium plasmium stall 3 OR (easy architect charge AND (ledge grab right OR cling grip right)) OR (proficient movement AND cling grip right AND architect hit right)  OR (proficient movement AND cling grip both (lowkey hard for just proficient movement,gl)) OR (easy pogo off Flapping Fertid AND cling grip right) OR (easy seafarer pogo AND easy pogo off Flapping Fertid AND ledge grab right) OR (medium shaman pogo AND medium pogo off Flapping Fertid)) |  | Verified | ✓ | new logic from right main platform |
| F1 | fih spot main | main pathway | Fishing Spot 1 | none |  | Verified | ✓ |  |
| F2 | fih spot platform | deep docks platform | Fishing Spot 1 | none |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Garmond and Zaza Act 3 Meeting Far Fields West | main pathway | Act 3 |  | Verified | event |  |  |
| 2 | Fertid 1 | main pathway | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 3 | Fertid 2 | main platforms | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 4 | Flapping Fertid 1 | main pathway | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 5 | Flapping Fertid 2 | main platforms | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 6 | Skarr Stalker 1 | main pathway | Black Thread World Spawn |  | Verified | enemy | ✓ |  |
| 7 | Skarr Scout 1 | main pathway | Black Thread World Spawn |  | Verified | enemy | ✓ |  |
| 8 | Skarr Scout 2 | main pathway | Black Thread World Spawn |  | Verified | enemy | ✓ |  |
| 9 | Fishing Spot 1 — Lava Fields Left | Fishing Spot 1 | go lava fishing |  | Verified | reelbugs | ✓ |  |

## Notes

overhauled -Hutyrix, Dec 27 2026

## Room Images

### Connections

[![Connections for Far Fields Entrance East (Bone_East_02)](../00-annotations/far-fields/far-fields-entrance-east-connections.png)](../00-annotations/far-fields/far-fields-entrance-east-connections.png)

### Checks

[![Checks for Far Fields Entrance East (Bone_East_02)](../00-annotations/far-fields/far-fields-entrance-east-checks.png)](../00-annotations/far-fields/far-fields-entrance-east-checks.png)

### Scene

[![Scene for Far Fields Entrance East (Bone_East_02)](../00-annotations/far-fields/far-fields-entrance-east-scene.png)](../00-annotations/far-fields/far-fields-entrance-east-scene.png)
