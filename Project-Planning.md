# Vancomycin Resistant Enterococcus faecim Analysis Plan

In 2017 Zhang et al. wanted to determine what genes made E745 Vancomycin Resistant Enterococcus faecim prevalent in blood infections of immunosuppressed patients. To do this they ran RNA sequencing differential analysis and a TN Sequencing analysis to determine the difference in gene expression between rich medium and human serum and then identify which genes are particularly important for *E. faecim* in growing in human blood.

The following is a project plan to run a similar RNA seq differential analysis and TN seq analysis as the original paper. First RNA seq will be run to determine what gene expression differences can be noted between the two mediums. Comparisons to the original paper's results will be made, with additional remarks on read quality, depth, mapping, read counts, annotation, and assembly evaluation. 

**EDIT**

Due to a lack of time the TNSeq analysis was scrapped and instead Antibiotic Resistance was determined. Additionally as a part of the assembly analysis, both `canu` and `Spades` were used.

~~Additional analysis will be run with TN Seq Analysis. Once genes are identified, products of gene expression will be reported if known, otherwise they will be predicted using alpha fold to feed in an amino acid sequence from BLAST'd sequence. Additionally, Deepsite will be used to identify likely targetable binding sites for gene products.~~

## Run RNA Seq Against Assembled Genome for Differential Expression Analysis Between Rich Medium and Heat Inactivated Serum

1. Week 13/04: Genome Assembly and Evaluation
- `canu` on **pacbio** and **nanopore** long reads for genome assembly
- Spades Genome Assembly on Short + Long Reads (Illumina + PacBio) as well as with **nanopore** hybrid assembly
- `QUAST` run for genome evaluation of the resulting genome assemblies
2. Week 04/05: Annotation & Alignment
- `prokka`, annotate the resulting genome assembly
- `BWA` for alignment of both paired end reads and single end reads with RNA seq
3. Week 11/05: Differential Expression
- `Htseq` on aligned paired and aligned single end reads
- `Deseq2` to measure variance-mean dependence in counted reads
4. Week 18/05: Trimming & Quality, Antibiotic Resistance Potential
- Run `Trimmomatic` and `fastqc` on RNAseq reads and evaluate the change in quality pre and post trimming
- Run `ResFinder` on the **pacbio** genome assembly and determine which antibiotics that E754 *E. faecium* is sensitive to and resistant to


### Storage and File Management

Every analysis run will follow the following pattern:

- `genome_analysis` directory is home to all `SBATCH` scripts and their corresponding directories
- Each analysis will, as a part of `SBATCH`, copy over reference and input files into `$SNIC_TMP` for processing
- Upon analysis completion, copy all output files to `no_backup` GORILLA storage for further analysis or evaluation

An example of the file flow is shown below:
```
cd genome_analysis
----> mkdir prokka
----------> cd ./prokka
------------------> vim prokka.sh
------------------------> SBATCH prokka.sh
|
|
|
cp -r $GENOME_ANALYSIS_INPUTS $SNIC_TMP/workdir
----------> cd $SNIC_TMP
-------------------> prokka <flags_and_args>
-------------------------> cp -r $SNIC_TMP/workdir/results $NO_BACKUP_GORILLA/results
|
|
|
tar czvf results.tar.gz $NO_BACKUP_GORILLA/results
```
The tar files are then `scp`'d and the outputs pulled for further analysis with R scripting locally.

### Diagram of Timeline and Files

![Genome Analysis Plan Diagram Revised](https://github.com/cronkenstein/genome_analysis_e_faecium/blob/main/results/Genome_Analysis_E_faecim_revised.png)

Head on over to the [main analysis page](Genome-Analysis-of-E.-Faecium#introduction)!

***


#### Below is the original plan that was modified due to running into assembly issues late and time constraints:
<img width="3520" height="600" alt="Genome Analysis E  faecim Schedule" src="https://github.com/user-attachments/assets/4eaeff9b-a692-4206-b5d9-356dff9b96a0" />

~~Run TN Seq Analysis To Identify Essential Genes & Run Deepsite Binding Site Prediction with Virtual Screening to Identify Drug Targets (Extra Analyses)~~

~~1. Week 04/05: Alignment of TN Seq data~~
~~- Align TN Seq reads to the genome using BWA~~
~~- Identify important transposons based on counts in IGV~~
~~- Htseq for counts, lower expression indicates knockout of essential~~
~~2. Week 11/05: Identify Gene Products~~
~~- BLAST sequences against the DB to identify amino acid sequences for proteins, using BLASTX~~
~~- Check if the amino acid sequence or protein structure is known in PDB~~
~~- If the protein structure is not known, run amino acid sequence through alphafold2 to predict the protein structure of products~~
~~- Chai-1 (MSA-ind)~~
~~- AF3 (MSA-dep~~)

~~3. Week 18/05: Deepsite Prediction of Binding Sites~~
~~- PDB files from the proteins are used in Deepsite to predict binding sites.~~
~~- Produces an isosurface representing the possible binding sites for the protein suggesting most likely drug targets~~
~~- If time still exists run virtual screening on most likely binding site from the isosurface~~

