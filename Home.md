# Welcome to the Berlin 2017 Trinity Workshop Wiki!

Visit <http://34.223.228.45/ws.html> to access our AWS computational resources.


# Agenda

| Day                | Time      | Activities |
| ------------------ | --------- | ---------- |
| Monday, June 12    | morning   | Workshop Introduction [-slides-](docs/1_IntroToTrinityRNASeq.pdf)|
|                    |           | Exploring the Computational Infrastructure [-slides-](docs/2_ExploreComputationalInfrastructure.pdf)|
|                    | afternoon | [Unix command-line review](unix_intro_tutorial)|
|                    |           | [Data overview and setup](data_overview_and_setup)
|                    |           | [Using FASTQC and Trimmomatic](fastqc_trimmomatic_normalization) [-slides-](docs/3_Fastqc_and_trimmomatic.pdf)|
|                    |           |                              |
| Tuesday, June 13   | morning   | [Trinity de novo transcriptome assembly](trinity_assembly) |
|                    |           | [Expression quantification](expression_quantification) |
|                    | afternoon | [Quality assessment for assembly](assembly_quality_assessment) |
|                    |           | [QC samples and replicates](sample_and_replicate_QC) |
|                    |           |                                                |
| Wednesday, June 14 | morning   | [Statistical methods for differential expression analysis](diff_expression) |
|                    | afternoon | [Transcript clustering and expression profiling](expression_profiling) |
|                    |           |                 |
| Thursday, June 15  | morning   | [Methods for functional annotation](functional_annotation) |
|                    | afternoon | [Trinotate and TrinotateWeb](trinotate) |
|                    | afternoon | [Functional enrichment analysis](functional_enrichment) |
|                    |           |                 |
| Friday, June 16    | morning   | Review and custom data analyses |

# Misc notes

## Downloading files from SRA:


fastq-dump --defline-seq '@$sn[_$rn]/$ri' --split-files -X 5 -Z  SRR390728

## Extracting the top 1 million fastq records from a large gzipped fastq file:

    % gunzip -c your_1.fastq.gz | head -n4000000 | gzip > your_1.1M.fastq.gz


   from: https://biowize.wordpress.com/2015/03/26/the-fastest-darn-fastq-decoupling-procedure-i-ever-done-seen/

   paste - - - - - - - - < reads-int.fastq \
    | tee >(cut -f 1-4 | tr '\t' '\n' > reads-1.fastq) \
    | cut -f 5-8 | tr '\t' '\n' > reads-2.fastq


## Windows-users: 

"Get that linux feeling ... on windows"
  cygwin: <https://www.cygwin.com/>


