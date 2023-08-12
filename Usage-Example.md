In order to run kakapo you will need to prepare a **project configuration file** and/or a **search strategies file**.

1. The **[Project Configuration File](Project-Configuration-File)** contains parameters specific to one analysis: whether or not to run certain parts of the analysis, a list of SRA accessions, paths to FASTQ files, etc.

2. The **[Search Strategies File](Search-Strategies-File)** contains one or more "search strategy" entries for the genes you want kakapo to search for. Each search strategy entry is intended to encapsulate the information about a gene or a gene family, which kakapo can then use to find matching RNA-Seq reads and assemble transcripts of interest in a targeted manner. Search strategy files contain no project-specific information and, once prepared, can be re-used in future projects.
