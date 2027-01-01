# Bay_Fort_08 (Bay_Fort_08)

**Game ID:** Bay_Fort_08

**Contributors:** Pilky

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | main | ✓ |
| S2 | arena | ✓ |
| S3 | after arena | ✓ |
| S4 | top | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T | top1 | top | [Bay_Fort_15 (Bay_Fort_15)](bay-fort-15.md) | B | none |  |  | ✓ |  |
| L | left1 | main | [Bay_Fort_12 (Bay_Fort_12)](bay-fort-12.md) | R | none |  |  | ✓ |  |
| B | bot1 | after arena | [Bay_Fort_13 (Bay_Fort_13)](bay-fort-13.md) | T | none |  |  | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| KD | key door | main | top | unlock Fort Simple Key Door AND (silk soar OR cling grip either OR easy scuttlebrace) |  |  | ✓ |  |
| KD | key door | top | main | unlock Fort Simple Key Door |  |  | ✓ |  |
| EA | enter arena | main | arena | bind |  |  | ✓ |  |
| LA | leave arena | arena | after arena |  |  |  | ✓ |  |
| LA | leave arena | after arena | arena |  |  |  | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | plank_wall_cluster_swamp (1) | main | break wall up |  |  | blockade | ✓ |  |
| 2 | seafarer crest shrine bind | main | bind |  | Verified | collectible |  |  |
| 3 | Fort Simple Key Door | main | have Simple Key Scourer's Fort |  |  | lock |  |  |
| 4 | Scourer Hookswain 1 |  |  |  |  | enemy | ✓ | Spawn conditions: bayFort08_battleCompleted=false |
| 5 | Scourer Hookswain 2 |  |  |  |  | enemy | ✓ | Spawn conditions: bayFort08_battleCompleted=false |
| 6 | Scourer Hookswain 3 |  |  |  |  | enemy | ✓ | Spawn conditions: bayFort08_battleCompleted=false |
| 7 | Scourer Cannoneer 1 |  |  |  |  | enemy | ✓ | Spawn conditions: bayFort08_battleCompleted=false |
| 8 | Scourer Bosun 1 |  |  |  |  | enemy | ✓ | Spawn conditions: bayFort08_battleCompleted=false |

## Room Images

### Connections

[![Connections for Bay_Fort_08 (Bay_Fort_08)](../00-annotations/scourer-s-fort/bay-fort-08-connections.png)](../00-annotations/scourer-s-fort/bay-fort-08-connections.png)

### Checks

[![Checks for Bay_Fort_08 (Bay_Fort_08)](../00-annotations/scourer-s-fort/bay-fort-08-checks.png)](../00-annotations/scourer-s-fort/bay-fort-08-checks.png)

### Scene

[![Scene for Bay_Fort_08 (Bay_Fort_08)](../00-annotations/scourer-s-fort/bay-fort-08-scene.png)](../00-annotations/scourer-s-fort/bay-fort-08-scene.png)
