# Popgenomics

This repository will contain several scripts to perform basic computations in population genomics. 

## Script polymorph.py 

### Introduction
This script takes an aligned set of sequences (in FASTA sequential format) and computes several population genomics parameters. So far it computes:
* Number of segregating sites (s)  
* average number of mismatches    
* nucleotide polymorphism (s*)     
* Nucleotide diversity (Pi)        
* Theta (estimated from S)         
* Theta (estimated from S*)        
* Theta(PI)-Theta(S)               
* Tajima's D                

### Usage        

`python polymorph.py -i <alignment.fasta> -l <length>`

The input alignment must be in sequential FASTA. -l is optional, it indicates the total length of the sequence under consideration. If not entered it will use the length of the first sequence. -l is necessary when the alignment contains only polymorphic sites and thus it does not correspond to the total length of the genomic region considered. 
 
The file _test.fasta_ provides one simple example. It corresponds to the sequence in problem 1.3 in "Principles of Population Genetics" by Hartl&Clarck. It lists only polymorphic sites of a region of 500 basepairs, therefore we should indicate -l 500

`python polymorph.py -i test.fasta -l 500`



 
