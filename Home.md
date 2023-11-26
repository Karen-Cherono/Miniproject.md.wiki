# *Documentation of the commands used for the bioinformatics mini-project*

>> For the paper I worked on, sequencing was performed on an illumina platform. Illumina gets sequence data from both strands of input sequence which means it outputs data from both ends of the input and is normally reported two files R1 and R2. Most of the tools I used are tailored to illumina or short read sequences.

## *Downloading the sequences and splitting the forward and reverse strands*

>> I used sra-tookit to download the sequences from NCBI site. So I first installed the package i.e `conda create -n SRA-tookit` `conda install -c bioconda sra-tools`.  
   I used a script with the following commands `prefetch` and `fasterq-dump`.
   First navigate to the sra-toolkit environment where the sra-tools package is installed then;

>>` #!/bin/bash` (shebang)
>> ` cd./` (the current directory)
>> ` prefetch ERR775977` (download the sequences under the accession number)
>> ` cd ERR775977` (enter the directory created after download)
>> ` fasterq-dump.sra` (split the strands into R1 and R2)
## *Assembly (using shovill --velvet assembler)*
 >> Install the tool i.e `conda create -n shovill` `conda install -c bioconda shovill` then usedthe following commands
 >> ` cd./ `
 >>` shovill --outdir Assembled_ERR775977 --R1 ERR775977-1.fastq R2 ERR775977-2.fastq --assembler velvet `

## *Quality check using the tool quast*
>> install the package `conda create -n quast` `conda install -c bioconda quast`
>> `cd  ERR775977`  then  `cd Assembled ERR775977`  then  `python (/path_to_quast) quality_results contigs.fa`

## *Strain Typing*
>> Install the tool `conda create -n mlst` `conda install -c bioconda mlst`.
>> First I had to rename the assembled files so i could pool them in the same directory i.e `cd ERR775977 / Assembled ERR775977` then `mv contigs.fa 
   contigs78.fa` then `cp contigs78.fa (path to the directory you want them to be)`

>> I then used a for loop for mlst (in a script)

   `for s in *.fa`

   `do`

  ` mlst $ i -q |f1,2,3 >> E.coli_sequence_Types.tsv`

   `done`

## *AMR Screening using abricate*
>> Install the tool `conda install -c bioconda abricate abricate`

>> `abricate contigs78.fa >> amr_contigs78.tsv`


## *Visualization on bandage*

`bandage load contigs78.gfa`.



