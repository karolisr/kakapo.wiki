# kakapo [![Build Status](https://app.travis-ci.com/karolisr/kakapo.svg?branch=master)](https://app.travis-ci.com/karolisr/kakapo)

Studies in many fields within life sciences increasingly rely on RNA sequencing (RNA-seq) data. As a result, RNA-seq datasets deposited to the NCBI Sequence Read Archive (SRA) are proliferating. In addition to serving as an archive for the original studies, these datasets present an opportunity for novel research.

`kakapo` is a pipeline that allows users to extract and assemble a specified gene or a protein family from any number of SRA accessions (or their own RNA-seq data). `kakapo` identifies open reading frames in the assembled transcripts and annotates them using InterProScan. Additionally, raw reads can be filtered for ribosomal, plastid, and mitochondrial reads or reads belonging to non-target organisms (viral, bacterial, etc.)

`kakapo` can be flexibly employed to extract arbitrary loci, such as those commonly used for phylogenetic inference in systematics.

## A brief overview of `kakapo` from the Botany 2020 conference
[<img width="420" alt="yt1" src="https://github.com/karolisr/kakapo/assets/2320003/81704438-0bdf-474c-8df4-3c1ccb591b07">](https://youtu.be/2D04DQlV6CA)

## Installation and Usage

- [Installation](Installation)
- [Usage](Usage)
  - [The Structure of a Project Configuration File](The-Structure-of-a-Project-Configuration-File)
  - [The Structure of a Search Strategies File](The-Structure-of-a-Search-Strategies-File)
  - [Example Input Files](https://github.com/karolisr/kakapo-example)

## Workflow Overview

1. Process RNA-seq reads
2. Filter RNA-seq reads
    1. Bowtie 2
    2. Kraken 2
3. Filtered Read Set: Alternative Stopping Point
4. Produce BLAST databases for filtered RNA-seq reads
5. Process query sequences
6. Search for RNA-seq reads
7. Targeted transcript assembly
8. Transcript annotation