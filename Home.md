# Welcome to the Alpine_whitefish_WGS wiki - this document will outline all the scripts used for De-Kayne et al. XXXX

### Two main scripts contain the bash/cluster commands for the analyses:
`genotyping_commands_99_analysis.txt` contains scripts to get from the raw fastq files to the key VCF (99indiv_15mil_SNPs_output_filt_mac3_miss1_qual30_mindepth3_maxdepth50.vcf.gz) used for the rest of the analyses

`all_commands_99_analysis.txt` contains information on all subsequent analyses (with corresponding scripts for each analysis in R below)

### These analyses include: 
1. PCAs
- 1.1 Full 99 dataset (without outgroups)
- 1.2 Individual lakes
2. RAxML
3. Admixture
4. Dsuites
- 4.1 Large pelagic introgression?
- 4.2 Profundal - C. profundus and C. nobilis introgression?
- 4.3 C. acrinasus in Thun - does it have Thun alleles or just constance fish there?
5. GWAS
- 5.1 Gill raker count
- 5.2 Sex
- 5.3 Standard length
6. parallel study
- 6.1 PCA
- 6.2 Fst
- 6.3 CSS
- 6.4 outlier analysis
7. f4 statistics
8. fixed differencesd
- 8.1 profundus
- 8.2 nobilis
9. KEGG differences for fst outlier overlaps

### The key background file for individuals that all R scripts and some bash scripts use for background information:
`background_2021_99.csv` has all this information including individual number, species, lake, gill raker count, sex, sequencing depth, and SRA accession (to be filled upon publication)

### Corresponding analysis-specific R scripts include: 

