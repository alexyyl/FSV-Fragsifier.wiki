Welcome to the FSV-Fragsifier wiki!

Fragsifier is an STR sequence extraction tool that uses sequence models to identify STR sequences.

## Input file types
The Fragsifier algorithm performs STR extraction on individual lines from the input file, so any input file type that contains sequences/reads in rows are valid inputs for the algorithm. When given a FASTQ file, Fragsifier will skip the header and quality lines.

## Outputs
Fragsifier produces two output files, a file containing the extracted sequence from each line in the input file, and a file containing the cumulated read counts for each unique sequence.

## Custom model training


## Current limitations
As Fragsifier use repeat stretches to identify STRs, other non-repeating markers in the input data (such as Amelogenin and SNPs) will not be detected. 