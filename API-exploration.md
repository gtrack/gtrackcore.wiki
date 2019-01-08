### GTrackCore API exploration
## Example scenario 1
Inputs: 
* Directory "data" with contents:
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
`gtrackcore union -i data/track1.bed data/track2.bed | gtrackcore intersect -pipe -i data/track3.bed | gtrackcore -pipe -genome data/genome.len > data/track4.bed`

# All-in-one solution
`gtrackcore execute "complement(intersect(union(data/track1.bed, data/track2.bed)), data/track3.bed)" genome=data/genome.len -o data/track4.bed`

# Import-execute-export variant
`gtrackcore import data/track1.bed t1
gtrackcore import data/track2.bed t2
gtrackcore import data/track3.bed t3
gtrackcore import_genome data/genome.len g
gtrackcore execute "t4=complement(intersect(union(t1, t2)), t3)" genome=g
gtrackcore export t4 data/track4.bed`

# One at a time Import-execute-export variant
`gtrackcore import data/track1.bed t1
gtrackcore import data/track2.bed t2
gtrackcore import data/track3.bed t3
gtrackcore import_genome data/genome.len g
gtrackcore union t1 t2 -genome=g -o t12
gtrackcore intersect t12 t3 -genome=g -o t123
gtrackcore complement t123 genome=g -o t4
gtrackcore export t4 data/track4.bed`

# Python API variant 1
from gtrackcore.api import importTrack, importGenome, exportTrack
from gtrackcore.operations import union, intersect, complement
t1=importTrack("data/track1.bed")
t2=importTrack("data/track2.bed")
t3=importTrack("data/track3.bed")
g=importGenome("data/genome.len")
pipeline=createPipeline("complement(intersect(union(t1, t2), t3))", genome=g)
t4 = pipeline.compute()
exportTrack(t4, "data/track4.bed")

# Python API variant 1
from gtrackcore.api import importTrack, importGenome, exportTrack
from gtrackcore.operations import union, intersect, complement
g=importGenome("data/genome.len")
t1=importTrack("data/track1.bed")
t2=importTrack("data/track2.bed")
t3=importTrack("data/track3.bed")
pipeline=createPipeline("complement(intersect(union(t1, t2), t3))", genome=g)
t4 = pipeline.compute()
exportTrack(t4, "data/track4.bed")

