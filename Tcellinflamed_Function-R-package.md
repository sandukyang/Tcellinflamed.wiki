# Description
we recently developed R package that predict T cell inflamed tumors with RNA seq expression data. Tcellinflamed_Function is the first package to detect T cell inflamed subset to help interpret cancer gene expression data. This package will be beneficial to distinguish T cell inflamed hot tumor and Non-T cell inflamed cold tumor to optimize selection of right patients who will benefit from ICIs.  

# Usage
Tcellinflamed_Function(Inputfile, Numberofgenes)

# Arguments
Inputfile       You can simply use log CPM file(csv) which contains T cell relative Genes(row name) and it's expressions
Numberofgenes   You can write number of testing genes (upper T cell relative genes). 

# Examples
Tcellinflamed_Function(a.csv,7)

Tcellinflamed_Function(b.csv,5)
