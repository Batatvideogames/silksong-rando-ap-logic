# Mount Fay Frozen Flea (Peak_05c)

**Game ID:** Peak_05c

**Contributors:** Pyxl

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Upper Left | ✓ |
| S2 | Right Exit | ✓ |
| S3 | Frozen Flea | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R | right1 | Right Exit | [Mount Fay Magnetite Outcropping (Peak_05e)](mount-fay-magnetite-outcropping.md) | L | None |  | Verified | ✓ |  |
| L | left2 | Upper Left | [Mount Fay Lower Slope (Peak_05)](mount-fay-lower-slope.md) | R | None |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SD | Spike Drop | Upper Left | Right Exit | intended Pogo Off Mnemonid AND   (( Clawline Both AND ( Cling Grip Both OR ( Faydown Cloak AND Ledge Grab Right ) ) )  OR ( faydown AND  (( proficient movement AND dash right AND (medium wanderer pogo OR ledge grab right OR cling grip left OR easy scuttlebrace)  ) OR medium [beast,shaman] pogo OR hard [reaper,architect] pogo OR cbt hunter pogo (double enemy pogos with good turnarounds) ) ) ) |  | Verified | ✓ | One Way  say it again |
| FF | Frozen Flea | Right Exit | Frozen Flea | Cling Grip Left OR Easy Scuttlebrace |  | Verified | ✓ |  |
| FF | Frozen Flea | Frozen Flea | Right Exit | Cling Grip Left OR Dash Right OR Drifters Cloak OR Faydown Cloak OR Clawline Right OR Sharpdart |  | Verified | ✓ |  |
| SD | Spike Drop | Right Exit | Upper Left | faydown AND   ((clawline left AND (cling grip left OR proficient movement (weaver heat source pogo)))  OR (drifters AND (cling grip left OR proficient movement (weaver heat source pogo)) AND ((easy [reaper,beast,shaman] pogo) OR medium [architect,seafarer] pogo OR hard delvers drill stall OR hard hunter pogo (backpogo required, drifters makes it not cbt)))   OR (intended pogo off Mnemonid AND (cling grip left OR proficient movement (weaver heat source pogo)) AND (easy [reaper,beast] pogo OR medium [architect,shaman] pogo OR (hard seafarer pogo AND medium damage boost off Mnemonid) OR hard delvers drill stall OR cbt hunter pogo (backpogo required)))  OR ((dash left OR (swim AND easy damage boost 2)) AND (cling grip left OR proficient movement (weaver heat source pogo)) AND (easy [reaper,beast,shaman] pogo OR medium architect pogo OR hard seafarer pogo OR hard delvers drill stall OR cbt hunter pogo (backpogo required)))  OR (easy shaman scuttle slide) OR medium beast pogo (absolute cinema) OR hard architect pogo (use leftmost lakerock)) |  | Verified | ✓ | I really want weaver heat source pogo to be intended, but I kinda can't. It's even easier than cling grip left in some cases (for example, reaper + faydown + mneomonid pogo) Other than that, massive overhaul, Dec 27 2026 |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Flea: Mount Fay | Frozen Flea | None |  | Verified | collectible | ✓ |  |
| 2 | Mnemonid 1 | Right Exit | None |  | Verified | enemy | ✓ |  |
| 3 | Mnemonid 2 | Right Exit | None |  | Verified | enemy | ✓ |  |
| 4 | Mnemonid 3 | Right Exit | None |  | Verified | enemy | ✓ |  |
| 5 | Mnemonid 4 | Right Exit | None |  | Verified | enemy | ✓ |  |
| 6 | Mnemonid 5 | Right Exit | None |  | Verified | enemy | ✓ |  |

## Room Images

### Connections

[![Connections for Mount Fay Frozen Flea (Peak_05c)](../00-annotations/mount-fay/mount-fay-frozen-flea-connections.png)](../00-annotations/mount-fay/mount-fay-frozen-flea-connections.png)

### Checks

[![Checks for Mount Fay Frozen Flea (Peak_05c)](../00-annotations/mount-fay/mount-fay-frozen-flea-checks.png)](../00-annotations/mount-fay/mount-fay-frozen-flea-checks.png)

### Scene

[![Scene for Mount Fay Frozen Flea (Peak_05c)](../00-annotations/mount-fay/mount-fay-frozen-flea-scene.png)](../00-annotations/mount-fay/mount-fay-frozen-flea-scene.png)
