### GTrackCore API exploration
## Example scenario 1
Inputs: 
* 1 genome length file (genome.len)
* 3 BED files (track1.bed, track2.bed, track3.bed)

Operations:
1. Union of track1 and track2
2. Intersection of union track with track3
3. Complement resulting track (non-covered regions in genome)
 
Outputs:
* BED file with complemented regions (track4.bed)

## Possible solutions:
# BEDTools-like solution
`gtrackcore union -i track1.bed track2.bed | gtrackcore intersect -pipe -i track3.bed | gtrackcore -pipe -genome genome.len > track4.bed`