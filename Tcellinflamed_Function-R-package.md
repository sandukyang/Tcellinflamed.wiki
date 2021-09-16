# Description
It is important to distinguish the T cell inflamed Tumor types (Hot tumor) and non-T cell inflamed tumor types (Cold tumor) for successful cancer immuno-therapy. This function distinguish the T cell inflamed, intermediate, and non T cell inflamed phenotype in the cancer RNA sequencing data. 

# Usage
Tcellinflamed_Function(Inputfile, Numberofgenes)

# Arguments
Inputfile       You can simply use log CPM file(csv) which contains T cell relative Genes(row name) and it's expressions
Numberofgenes   You can write number of testing genes (upper T cell relative genes). 

# Examples
Tcellinflamed_Function(a.csv,7)
Tcellinflamed_Function(b.csv,5)
