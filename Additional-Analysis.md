# Additional Analysis of E. Faecium Genome

## Hybrid Genome Assembly with Spades

In an attempt to follow similar genome assembly as Zhang et al, `Spades` was used in conjunction with the **pacbio**, **nanopore** and **illumina** reads. *Spades* hybrid assembly can take in a `dataset.yaml` file, which was used to help distinguish the **illumination** short reads being supplied vs the long reads from the other sequencers. The goal is to combine the benefits of both worlds, where the accuracy of the bases provided by the short **illumina** reads will support overlaps of the long reads from either **pacbio** or **nanopore**.

Unfortunately the results for both **pacbio** and **nanopore** were unsatisfactory. A ton of contigs were produced, around 564, and an accepted amount of contigs around 92-93. The L50 of **pacbio**'s hybrid assembly sat at 16 while **nanopore**'s was 14. The N50's were both short, 58686 for **pacbio** and 64214 for **nanopore**. The largest contig for the hybrid **nanopore** reached 194235 while it was 165191 for **pacbio**. Both hybrid assemblies were incredibly similar and both suffered from the same issue: too many contigs. This makes neither of the assemblies a viable option for downstream analysis. Instead, the `canu` **pacbio** assembly was used.

Overall the total aligned length gets quite close to the known genome size of around 2.7-2.8mb for *E. faecium* with 2603694 for **pacbio** and 2612837 for **nanopore**. 

For reference of the actual `QUAST` reports on the hybrid assemblies, see [tables](Genome-Analysis-of-E.-Faecium#spades-hybrid-assembly-with-nanopore-and-illumina

## Antibiotic Resistance Potential

