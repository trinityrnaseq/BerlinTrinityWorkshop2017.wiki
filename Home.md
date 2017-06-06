# Welcome to the Berlin 2017 Trinity Workshop Wiki!


# Agenda

| Day                | Time      | Activities |
| ------------------ | --------- | ---------- |
| Monday, June 12    | morning   | Workshop Introduction |
|                    |           | Exploring the Computational Infrastructure|
|                    | afternoon | Unix command-line review|
|                    |           | Using FASTQC and Trimmomatic |
|                    |           |                              |
| Tuesday, June 13   | morning   | Trinity de novo transcriptome assembly |
|                    |           | Expression quantification |
|                    | afternoon | Assembly quality and QC samples and replicates |
|                    |           |                                                |
| Wednesday, June 14 | morning   | Statistical methods for differential expression analysis |
|                    | afternoon | Transcript clustering and expression profiling |
|                    |           |                 |
| Thursday, June 15  | morning   | Methods for functional annotation |
|                    | afternoon | Functional enrichment analysis |
|                    |           |                 |
| Friday, June 16    | morning   | Review and custom data analyses |




## Day 1:
**Morning:  Intro to RNA-Seq and transcriptome analysis**
*  [lecture on intro to rna-seq and the Trinity algorithm for transcript reconstruction](https://github.com/trinityrnaseq/BernWorkshop2016/wiki/docs/Day1_pt1_RNASeqAssemblyIntro.pptx)
*  [practicals](Day_1_Morning_DenovoAssembly): 
  *  evaluation of NGS read quality
  *  in silico normalization of reads
  *  trinity assembly

**Afternoon: Expression Quantitation and Assembly Quality Assessment**
*  [lecture on expression quantitation](https://github.com/trinityrnaseq/BernWorkshop2016/wiki/docs/Day1_pt2_QuantAndAssemblyAssessment.pptx)
*  [practicals](Day_1_Afternoon_Quantitation): 
  *  using RSEM and kallisto for expression quantitation
  *  evaluating transcript assembly quality


## Day 2:
**Morning: Differential expression analysis**
*  [lecture on differential expression analysis and the importance of statistics](https://github.com/trinityrnaseq/BernWorkshop2016/wiki/docs/Day2_pt1_DiffExpressionAnalysis.pptx)
*  [practicals](Day_2_DiffExpression):  
  *  using edgeR to identify DE transcripts and genes
  *  transcript clustering

**Afternoon: Transcript functional annotation and DE cluster functional enrichment studies**
*  [lecture on transcript functional annotation](https://github.com/trinityrnaseq/BernWorkshop2016/wiki/docs/Day2_pt2_FunctionalAnnotation.pptx)
*  [practicals](Day_2_FunctionalAnnotation):
  *  using Trinotate to functionally annotate transcripts and genes
  *  using goseq to identify functional enrichments of DE clusters
