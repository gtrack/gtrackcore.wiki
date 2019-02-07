# GTrackCore API exploration

## Current implementation - examples of usage
One-line command without explicit BTrack - result will be saved to a file or printed (if not a track)
```
python GTools.py execute "Complement(Intersect(Union(t1, t2), t3))" t1=data/track1.bed t2=data/track2.bed t3=data/track3.bed -g data/hg19.len -o data/track4.bed
```
One-line command with BTrack and passing keyword argument to the operation - result track will be saved as processed track in BTrack folder with name output:t1 or printed (if not a track)
```
python GTools.py execute "output:t1=Complement(input:t1, treatMissingAsNegative=True)" -b data/btrack 
```

One-line command with BTrack, result is saved in Btrack folder under a generated name and exported to a file with no overlaps
```
python GTools.py execute "Complement(Union(input:t1, input:t2))" -b data/btrack -o data/output.gtrack --noOverlaps
```

Command line usage with creating BTrack, importing tracks, run operations and exporting
```
python GTools.py create -b data/mytrack.btrack -g data/hg19.len 
python GTools.py import -t data/track1.bed -n input:t1 -b data/mytrack.btrack
python GTools.py import -t data/track2.bed -n input:t2 -b data/mytrack.btrack
python GTools.py import -t data/track3.bed -n input:t3 -b data/mytrack.btrack
python GTools.py execute "output:t4=Complement(Intersect(Union(input:t1, input:t2)), input:t3)" -b data/mytrack.btrack
python GTools.py export -o data/track4.bed -n output:t4 -b data/mytrack.btrack
```

List tracks in a BTrack
```
python GTools.py list -b data/mytrack.btrack
````

Python API usage
```
from gtrackcore.api.BTrack import BTrack
from gtrackcore.track_operations.operations.Union import Union
from gtrackcore.track_operations.operations.Intersect import Intersect
from gtrackcore.track_operations.operations.Complement import Complement

btrack = BTrack("data/mytracks.btrack", "data/hg19.len")
t1 = btrack.importTrackFromFile("data/track1.bed", trackName='blabla:track1')
t2 = btrack.importTrackFromFile("data/track2.bed") # default trackName "track2.bed"
t3 = btrack.importTrackFromFile("data/track3.bed")
intersectUnion = Intersect(Union(t1, t2), t3)
fullPipeline = Complement(intersectUnion)
t4 = fullPipeline.calculate()
btrack.importTrack(t4, 'something:t4')
btrack.exportTrackToFile("data/track4.bed", t4)
```



## Example scenario
Inputs: 
* Directory "data" with contents:
  * 1 genome length file (hg19.len)
  * 3 BED files (track1.bed, track2.bed, track3.bed)

Operations:
1. Union of track1 and track2
2. Intersection of union track with track3
3. Complement resulting track (non-covered regions in genome)
 
Outputs:
* BED file with complemented regions (track4.bed)

### Command line solutions
#### BEDTools-like command line solution
```
gtrackcore union -i data/track1.bed data/track2.bed | gtrackcore intersect -pipe -i data/track3.bed | gtrackcore -pipe -genome data/hg19.len > data/track4.bed
```
* Note that parsing and exporting of text files is slow. In this example, you will have 4 unnecessary parsing / exporting steps, 2 for each pipe. 

####  All-in-one command line solution
```
gtrackcore execute "complement(intersect(union('data/track1.bed', 'data/track2.bed')), 'data/track3.bed')" genome=data/hg19.len -o data/track4.bed
```
* Here, temporary parsing / exporting steps are removed

####  \*\* All-in-one command line solution (variant with variables)
```
gtrackcore execute "complement(intersect(union(t1, t2)), t3)" t1=data/track1.bed t2=data/track2.bed t3=data/track3.bed genome=data/hg19.len -o data/track4.bed
```
* Here, temporary parsing / exporting steps are removed

####  Command line solution with stored state
```
gtrackcore import data/track1.bed t1
gtrackcore import data/track2.bed t2
gtrackcore import data/track3.bed t3
gtrackcore import_genome data/hg19.len g
gtrackcore execute "t4=complement(intersect(union(t1, t2)), t3)" genome=g
gtrackcore export t4 data/track4.bed
```
* Should we have state when calling from command line? What if you have t1,t2,t3 from some other session?

####  \*\* Command line solution with BTrack as stored state
```
btrack create data/hg19.len data/mytrack.btrack
btrack import data/track1.bed input:t1 data/mytrack.btrack
btrack import data/track2.bed input:t2 data/mytrack.btrack
btrack import data/track3.bed input:t3 data/mytrack.btrack
gtrackcore execute "output:t4=complement(intersect(union(input:t1, input:t2)), input:t3)" -i data/mytrack.btrack
btrack export output:t4 data/track4.bed
```
* BTrack file is a hierarchical file, structure would in this case be:
  * input
    * t1
    * t2
    * t3
  * output
    * t4

#### Command line solution with stored state (one-operation-at-a-time)
```
gtrackcore import data/track1.bed t1
gtrackcore import data/track2.bed t2
gtrackcore import data/track3.bed t3
gtrackcore import_genome data/hg19.len g
gtrackcore union t1 t2 -genome=g -o t12
gtrackcore intersect t12 t3 -genome=g -o t123
gtrackcore complement t123 genome=g -o t4
gtrackcore export t4 data/track4.bed
```

### Python API / interactive shell solutions
#### Python API variant 1
```
from gtrackcore.api import importTrack, importGenome, exportTrack
from gtrackcore.operations import union, intersect, complement
importTrack("data/track1.bed", "mytracks:t1") # evt. ["mytracks", "t1"]
importTrack("data/track2.bed", "mytracks:t2")
importTrack("data/track3.bed", "mytracks:t3")
g=importGenome("data/hg19.len", "g")
pipeline=createPipeline("complement(intersect(union("mytracks:t1", "mytracks:t2"), "mytracks:t3"))", genome="g")
pipeline.compute(out="mytracks:t4")
exportTrack("mytracks:t4", "data/track4.bed")
```

#### Python API variant 1 (genome connected to tracks)
```
from gtrackcore.api import importTrack, importGenome, exportTrack
from gtrackcore.operations import union, intersect, complement
g=importGenome("data/hg19.len", "g")
importTrack("data/track1.bed", "mytracks:t1", genome="g") # evt. ["mytracks", "t1"]
importTrack("data/track2.bed", "mytracks:t2", genome="g")
importTrack("data/track3.bed", "mytracks:t3", genome="g")
pipeline=createPipeline("complement(intersect(union("mytracks:t1", "mytracks:t2"), "mytracks:t3"))")
pipeline.compute(out="mytracks:t4")
exportTrack("mytracks:t4", "data/track4.bed")
```

#### Python API variant 2
```
from gtrackcore.api import importTrack, importGenome, exportTrack
from gtrackcore.operations import union, intersect, complement
t1=importTrack("data/track1.bed")
t2=importTrack("data/track2.bed")
t3=importTrack("data/track3.bed")
g=importGenome("data/hg19.len")
pipeline=createPipeline("complement(intersect(union(t1, t2), t3))", genome=g)
t4 = pipeline.compute()
exportTrack(t4, "data/track4.bed")
```

#### Python API variant 3 (genome connected to tracks)
```
from gtrackcore.api import importTrack, importGenome, exportTrack
from gtrackcore.operations import union, intersect, complement
g=importGenome("data/hg19.len")
t1=importTrack("data/track1.bed", genome=g)
t2=importTrack("data/track2.bed", genome=g)
t3=importTrack("data/track3.bed", genome=g)
intersectUnion=intersect(union(t1, t2), t3)
fullPipeline = complement(intersectUnion)
t4 = fullPipeline.compute()
exportTrack(t4, "data/track4.bed")
```
* State is currently for all time. But should we have a workspace concept (like in R), where tracks are present only in each session, and then deleted, but that the workspace can be exported somehow?
* What happens on the file side? What are the directory structure of the files that are created (with numpy arrays)?

#### Python API variant 4 (With BTrack)
```
from gtrackcore.api import importTrack, importGenome, exportTrack
from gtrackcore.operations import union, intersect, complement
btrack = BTrack("data/mytracks.btrack", genome="data/hg19.len")
btrack.importTrackFromFile("data/track1.bed", "t1")
btrack.importTrackFromFile("data/track2.bed", "t2")
btrack.importTrackFromFile("data/track3.bed", "t3")
intersectUnion=intersect(union("t1", "t2"), "t3")
fullPipeline = complement(intersectUnion)
t4 = fullPipeline.compute()
btrack.importTrack(t4, "t4")
btrack.exportTrack("t4", "data/track4.bed")
```

#### \*\* Python API variant 5 (Combining BTrack with variables)
```
from gtrackcore.api import importTrack, importGenome, exportTrack
from gtrackcore.operations import union, intersect, complement
btrack = BTrack("data/mytracks.btrack", genome="data/hg19.len")
t1 = btrack.importTrackFromFile("data/track1.bed", trackName='blabla:track1')
t2 = btrack.importTrackFromFile("data/track2.bed") # default trackName "track2.bed"
t3 = btrack.importTrackFromFile("data/track3.bed")
intersectUnion=intersect(union(t1, t2), t3)
fullPipeline = complement(intersectUnion)
t4 = fullPipeline.compute()
btrack.importTrack(t4)
btrack.exportTrack(t4, "data/track4.bed")
```

### GTrackCore interactive session
```
gtrackcore
>> g=importGenome("data/hg19.len")
>> t1=importTrack("data/track1.bed", genome=g)
>> t2=importTrack("data/track2.bed", genome=g)
>> t3=importTrack("data/track3.bed", genome=g)
>> intersectUnion=intersect(union(t1, t2), t3)
>> fullPipeline = complement(intersectUnion)
>> t4 = fullPipeline.compute()
>> exportTrack(t4, "data/track4.bed")
```
* Autocomplete

