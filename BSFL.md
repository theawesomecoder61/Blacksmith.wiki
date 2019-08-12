# BSFL
BSFL stands for **B**lack**s**mith **F**ile**l**ist. It is a custom binary structure that is used by filelists, which will be used in Blacksmith version 2.0.

# Structure
## Overall
* Header
* Entry (total depends on "numberOfEntries" from the Header)
  * PackedEntry (depends on :numberOfPackedEntries" from this Entry)

## Header
| Offset | Name                              | Size |
|--------|-----------------------------------|------|
| 0      | magic ("BSFL" in ASCII)           | 4    |
| 4      | forgeNameLength (called "X" here) | 2    |
| 6      | forgeName                         | X    |
| 6+X    | gameNameLength (called "Y" here)  | 2    |
| 8+X    | gameName                          | Y    |
| 8+X+Y  | numberOfEntries                   | 4    |

## Entry
| Offset | Name                  | Size                  |
|--------|-----------------------|-----------------------|
| 0      | numberOfPackedEntries | 4                     |
| 4      | compression           | 1                     |
| 5      | entries               | numberOfPackedEntries |

## Packed Entry
| Offset | Name     | Size |
|--------|----------|------|
| 0      | fileID   | 8    |
| 8      | fileSize | 4    |