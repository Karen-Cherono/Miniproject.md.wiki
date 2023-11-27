# *Documentation of the commands used for the bioinformatics mini-project *
# on *Longitudinal genomic surveillance of multidrug-resistant Escherichia coli carriage in a long-term care facility in the United Kingdom *
Hayley J. Kathy E. Raven et al

>> For the paper we worked on, sequencing was performed on an Illumina platform. Illumina gets sequence data from both strands of the input sequence which means it outputs data from both ends of the input and is normally reported in two files R1 and R2. Most of the tools we use are tailored to Illumina or short-read sequences.

## *Downloading the sequences and splitting the forward and reverse strands*

>> We used sra-toolkit to download the sequences from the NCBI site. So we first installed the package i.e. `conda create -n SRA-toolkit` and `conda install -c bioconda sra-tools`.  
   we used a script with the following commands `prefetch` and `fasterq-dump`.
   First, navigate to the sra-toolkit environment where the sra-tools package is installed then;

>>` #!/bin/bash` (shebang)
>> ` cd./` (the current directory)
>> ` prefetch ERR775977` (download the sequences under the accession number)
>> ` cd ERR775977` (enter the directory created after download)
>> ` fasterq-dump.sra` (split the strands into R1 and R2)
## *Assembly (using shovill --velvet assembler)*
 >> Install the tool i.e `conda create -n shovill` `conda install -c bioconda shovill` then used the following commands
 >> ` cd./ `
 >>` shovill --outdir Assembled_ERR775977 --R1 ERR775977-1.fastq R2 ERR775977-2.fastq --assembler velvet `

## *Quality check using the tool quast*
>> install the package `conda create -n quast` `conda install -c bioconda quast`
>> `cd  ERR775977`  then  `cd Assembled ERR775977`  then  `python (/path_to_quast) quality_results contigs.fa`

## *Strain Typing*
>> Install the tool `conda create -n mlst` `conda install -c bioconda mlst`.
>> First we had to rename the assembled files so we could pool them in the same directory i.e. `cd ERR775977 / Assembled ERR775977` and then `mv contigs.fa 
   contigs78.fa` then `cp contigs78.fa (path to the directory you want them to be)`

>> We then used a for loop for mlst (in a script)

   `for s in *.fa`

   `do`

  ` mlst $ s -q |f1,2,3 >> E.coli_sequence_Types.tsv`

   `done`

## *AMR Screening using abricate*
>> Install the tool `conda install -c bioconda abricate abricate`

>> `abricate contigs78.fa >> amr_contigs78.tsv`


## *Visualization on bandage*

`bandage load contigs78.gfa`.



