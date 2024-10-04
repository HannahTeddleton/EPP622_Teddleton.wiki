## Test 2

### Find the correct directory to get started 
After signing into command line, I needed to make sure I knew how to find our 4 genomes that will be used for this exam. I found the 4 genomes  using this path: 
```
/pickett_sphinx/teaching/EPP622_2024/test2/raw_data
```


### New directory creation 
To be able to identify SNPs and indels against the reference genome, I first need to create a new directory under my username using the `mkdir` command, so I can move the 4 genomes into my own directory so my work won't be confused or get messed up with anyone else. 

Before I make a directory, I need to be in the correct place, so I need to change my path using the `cd` command:
```
cd ..
cd analysis/
```
Now that I am in the right place, I can now make my new directory: 
```
mkdir hteddlet
```
To make sure your directory was successfully created, you can double-check that using the `ls` command: 
``` 
ls 
```
For reference, lets make sure we have the right path, so lets use the `pwd` command to check that 
```
pwd
```
The output should look like this: 
```
/pickett_sphinx/teaching/EPP622_2024/test2/analysis/hteddlet
```


## Running fastqc
Since we will be identifying SNPs and indels for 4 different genomes, we will be doing each genome separately. For each subsequent step, there will be directions that correlate to a specific genome. We will start with the first genome: SRR6922141

### Running fastqc: Genome #1: SRR6922141
First, we will make a directory where we will run `fastqc`
```
mkdir 1_fastqc_SRR6922141
cd 1_fastqc_SRR6922141
```
Next, we will create a symbolic link (also known as a soft link) to the raw data to keep everything organized so we don't get lost. We will use the command `ln -s` to do that 

```
ln -s ../../../raw_data/SRR6922141_1.fastq .
```
Now, lets load `fastqc` using the command `spack`
```
spack load fastqc
```
Now, lets run the program for this genome 
```
fastqc SRR6922141_1.fastq 
```
Since `fastqc` creates .zip and .html files, we cannot open them within Sphinx. We need to copy these files on our own devices. 

This program outputs results in .zip and .html formats. We can't inspect them on Sphinx, so we'll need to copy them to our own devices. Open a new terminal on your shell by clicking: shell --> new window 

On our new terminal/window, we need to copy our `fastqc` files to our own computer using the `scp` command 
```
scp hteddlet@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/hteddlet/1_fastqc_SRR6922141/\*html .
```

### Running Skewer: Genome #1: SRR6922141
Next, we will use the program `skewer`, which is an adapter trimmer for our paired-end reads. It can detect and remove adapter sequences, and trim sequences based on its quality score. 

We will now go back to our personal directory we made earlier (`/pickett_sphinx/teaching/EPP622_2024/test2/analysis/hteddlet`), and make a new directory for skewer 
```
mkdir 2_skewer_SRR6922141
cd 2_skewer_SRR6922141
```
Next, we will create another symbolic link to the raw data in this new directory to keep everything organized so we don't get lost. We will use the command `ln -s` to do that 

```
ln -s ../../../raw_data/SRR6922141_1.fastq .
```
Skewer is already loaded on sphinx, so we dont have to load `skewer` like we had to load `fastqc`

This is a longer piece of code with multiple variables, so this is why we use them: 
1. `-t` = the number of threads used, in this case, we are using 2 
2. `-l` = the minimum length of the specific sequence we want to keep and not trim 
3. `-Q` = the minimum mean quality score of the sequence (this was already generated, and we can see it on our `fastqc` .html output file)

```
/sphinx_local/software/skewer/skewer \
>     -t 2 \
>     -l 95 \
>     -x AGATCGGAAGAGCGGTTCAGCAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG \
>     -Q 30 SRR6922141_1.fastq \
>     -o SRR6922141_1.fastq_trimmed
```

### Running fastqc on trimmed files: Genome #1: SRR6922141
Since we have trimmed Genome #1, we now can check its new quality scores using `fastqc`. We don't need to load `fastqc` again, since we did that earlier. 

```
fastqc SRR6922141_1.fastq_trimmed-trimmed.fastq
```
Just like last time, since `fastqc` creates .zip and .html files, we cannot open them within Sphinx. We need to copy these files on our own devices. 

This program outputs results in .zip and .html formats. We can't inspect them on Sphinx, so we'll need to copy them to our own devices. Open a new terminal on your shell by clicking: shell --> new window 

On our new terminal/window, we need to copy our `fastqc` files to our own computer using the `scp` command 

``` 
scp hteddlet@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/hteddlet/2_skewer_SRR6922141/\*html .
```
We can now open that new `fastqc` report and see that there are fewer total sequences than there were at first, so that means we successfully trimmed our sequence! 

### Mapping Reads to Reference Genome using BWA (Burrows-Wheeler Alignment): Genome #1: SRR6922141
Now, we can map our reads from Genome #1 to the reference genome using `bwa`

Before that, we need to make a new directory for the BWA. Lets get back into our `hteddlet` directory. This is our current path: 
```
/pickett_sphinx/teaching/EPP622_2024/test2/analysis/hteddlet/2_skewer_SRR6922141
```
But we want move to go to this path: 

```
/pickett_sphinx/teaching/EPP622_2024/test2/analysis/hteddlet
```
To do that: since we are inside the `hteddlet` directory within the `2_skewer_SRR6922141` directory, we just need to jump back 1 directory. To do that, we will use the command `cd ..`

The 2 dots after the `cd` command lets us go back 1 directory! 

```
cd ..
```
Now we are in the right spot! 

Now lets create a new directory called 3_bwa_SRR6922141 and move into it
```
mkdir 3_bwa_SRR6922141
cd 3_bwa_SRR6922141
```
Next, we will download and index the reference genome. This genome has already been downloaded for us, and here is the path to find it: 
```
/pickett_sphinx/teaching/EPP622_2024/raw_data/genome
```
Before we download the reference genome, lets make a directory within the 3_bwa_SRR6922141 directory to put the reference genome into. 
```
mkdir solenopsis_genome_index
cd solenopsis_genome_index
```
For easy access to the reference genome, lets symbolically link the reference genome to our directories 
```
ln -s ../../../../raw_data/genome/solenopsis_invicta_genome.fa.gz* .
```

Lets go back into our 3_bwa_SRR6922141 directory by using the `cd ..` command 
``
cd..
``
Now lets symbollically link our trimmed `fastqc` file to our 3_bwa_SRR6922141 directory
```
ln -s ../2_skewer_SRR6922141/SRR6922141_1.fastq_trimmed-trimmed.fastq .
```

Now, we will load `bwa` and `samtools` using `spack`. When we use `bwa`, the output will be a `SAM` file, and we will need to convert it to a `BAM` file. 
```
spack load bwa
spack load samtools@1.15.1
```
Lets run it and convert it into a `BAM` file 
```
bwa mem -t 3 \
> solenopsis_genome_index/solenopsis_invicta_genome.fa.gz \
> SRR6922141_1.fastq_trimmed-trimmed.fastq \
> | samtools sort -@ 3 -m 4G \
> -o SRR6922141_1_sorted.bam
```
This is a longer piece of code with multiple variables, so this is why we use them: 
1. `-t` = the number of threads used 
2. `samtools` = converts the `SAM` file into a `BAM` file
3. `-@` and `-m` = number of threads to run the entire job and how much memory used per thread 

After that completes running, we can extract the statistics from the sorted.bam file using `samtools flagstat` and move it to a separate file.

```
samtools flagstat SRR6922141_1_sorted.bam > SRR6922141_1_sorted.bam.stats
```

Next, we can open the `SRR6922141_1_sorted.bam.stats` file to view different statistics using the `cat` command 
```
cat SRR6922141_1_sorted.bam.stats 
```

After seeing the statistics from the `sorted.bam.stats` file, the % of reads mapped is very high, but unfortanatley, this percentage is wrong because `bwa` only counts reads that map back to the reference genome as input reads. 

To find the correct # of reads mapped we will use:
1. `bc` to calculate the total number of reads from the `fastq` file
2. `cat` to concatenate (link things together) the fastq file
3. `|` to pipe the file to `wc -l` which will give us the number of lines in the file 

```
spack load bc%gcc@8.4.1
echo $(cat SRR6922141_1.fastq_trimmed-trimmed.fastq | wc -l)/4 | bc
```


### Adding Read Groups: Genome #1: SRR6922141
Now we need to add the reading group information to be able to preform the rest of the analysis. Read group information allows us to distinguish samples and detect any errors 

To do this, we will use the `AddOrReplaceReadGroups`command through GATK

To add the read groups, we will use:
1. --INPUT = your sorted `BAM` file
2. --OUTPUT = name of your new file 
3. --RGSM = name of the sample the input belongs to
4. --RGLB = name of the library this sample belongs to
5. --RGPL = name of the platform that was used 
6. --RGPU = platform unit that describes the sample  

```
/pickett_shared/software/gatk-4.2.6.1/gatk \
> AddOrReplaceReadGroups \
> --INPUT SRR6922141_1_sorted.bam \
> --OUTPUT SRR6922141_1_sorted.RG.bam \
> --RGSM SRR6922141_1 \
> --RGLB SRR6922141_1 \
> --RGPL ILLUMINA \
> --RGPU SRR6922141_1
```

### Samtools Index: Genome #1: SRR6922141
Since we have a sorted BAM file with read groups, we now need to load `samtools` and create an index with the `samtools` index.

```
spack load samtools@1.15.1
samtools index SRR6922141_1_sorted.RG.bam
```

### Calling Variants with GATK prep: Genome #1: SRR6922141
To call our variants, we will be using the tool `GATK`, which is used for a variety of analyses

Before we use `GATK`, we need to create a new directory for our varients 
```
mkdir 4_gatk_SRR6922141
cd 4_gatk_SRR6922141
```

We will next make more symbolic links for the files we will use: 

1. link the sorted `RG BAM` file and its index
```
ln -s $(readlink -e ../3_bwa_SRR6922141/*_sorted.RG.*) ./
```

2. link some relevant reference genome files
```
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz .
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz.gzi .
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz.fai .
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.dict .
```

### Variant Calling: Genome #1: SRR6922141
We will finally be using `GATK`, and withing `GATK`, we will be using a tool called `HaplotypeCaller`, which can call variants on a single sample. For our purposes, we will only be calling variants on a single chromosome (NC_052664.1)

To call the variants, we will use: 
1. `-R` = reference file to create the alignments
2. `-I` = `BAM` file you want to use to call the variants 
3. `-O` = where you want to write the output VCF
4. `bamout` = outputs the reads that were realigned when calling the variants 
5. `-L` = Location where you would like to call variants from 


```
/pickett_shared/software/gatk-4.2.6.1/gatk \
> --java-options "-Xmx4G" \
> HaplotypeCaller \
> -R solenopsis_invicta_genome.fa.gz \
> -I SRR6922141_1_sorted.RG.bam \
> -O SRR6922141_NC_052664.1.vcf \
> -bamout SRR6922141_sorted_NC_052664.1.RG.realigned.bam \
> -L NC_052664.1
```

Now we can look at the first couple of lines after the header using `grep -v`
```
grep -v '^##' SRR6922141_NC_052664.1.vcf | head -n 3
```

### Calling SNPs and Indels: Genome #1: SRR6922141
Now we can see within this one sample where the SNPs and Indels are, and we will be using the tool `bcftools`

First, lets load `bcftools`
```
spack load bcftools
```

Now, lets use `bcftools` to see how many SNPs and Indels we have 
```
bcftools stats SRR6922141_NC_052664.1.vcf > SRR6922141_NC_052664.1.vcf.stats.txt
cat SRR6922141_NC_052664.1.vcf.stats.txt 
```




## Running fastqc #2
Since we will be identifying SNPs and indels for 4 different genomes, we will be doing each genome separately. For each subsequent step, there will be directions that correlate to a specific genome. We will move onto the second genome: SRR6922185

### Running fastqc: Genome #1: SRR6922185
First, we will make a directory where we will run `fastqc`
```
mkdir 1_fastqc_SRR6922185
cd 1_fastqc_SRR6922185
```
Next, we will create a symbolic link (also known as a soft link) to the raw data to keep everything organized so we don't get lost. We will use the command `ln -s` to do that 

```
ln -s ../../../raw_data/SRR6922185_1.fastq .

Now, lets load `fastqc` using the command `spack`
```
spack load fastqc

Now, lets run the program for this genome 
```
fastqc SRR6922185_1.fastq 
```

Since `fastqc` creates .zip and .html files, we cannot open them within Sphinx. We need to copy these files on our own devices. 

This program outputs results in .zip and .html formats. We can't inspect them on Sphinx, so we'll need to copy them to our own devices. Open a new terminal on your shell by clicking: shell --> new window 

On our new terminal/window, we need to copy our `fastqc` files to our own computer using the `scp` command 
```
scp hteddlet@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/hteddlet/1_fastqc_SRR6922185/\*html .
```

### Running Skewer: Genome #2: SRR6922185
Next, we will use the program `skewer`, which is an adapter trimmer for our paired-end reads. It can detect and remove adapter sequences, and trim sequences based on its quality score. 

We will now go back to our personal directory we made earlier (`/pickett_sphinx/teaching/EPP622_2024/test2/analysis/hteddlet`), and make a new directory for skewer 
```
mkdir 2_skewer_SRR6922185
cd 2_skewer_SRR6922185
```
Next, we will create another symbolic link to the raw data in this new directory to keep everything organized so we don't get lost. We will use the command `ln -s` to do that 

```
ln -s ../../../raw_data/SRR6922185_1.fastq .
```

Skewer is already loaded on sphinx, so we dont have to load `skewer` like we had to load `fastqc`

This is a longer piece of code with multiple variables, so this is why we use them: 
1. `-t` = the number of threads used, in this case, we are using 2 
2. `-l` = the minimum length of the specific sequence we want to keep and not trim 
3. `-Q` = the minimum mean quality score of the sequence (this was already generated, and we can see it on our `fastqc` .html output file)

```
/sphinx_local/software/skewer/skewer \
>     -t 2 \
>     -l 95 \
>     -x AGATCGGAAGAGCGGTTCAGCAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG \
>     -Q 30 SRR6922185_1.fastq \
>     -o SRR6922185_1.fastq_trimmed
```

### Running fastqc on trimmed files: Genome #2: SRR6922185
Since we have trimmed Genome #1, we now can check its new quality scores using `fastqc`. We don't need to load `fastqc` again, since we did that earlier. 

```
fastqc SRR6922185_1.fastq_trimmed-trimmed.fastq
```
Just like last time, since `fastqc` creates .zip and .html files, we cannot open them within Sphinx. We need to copy these files on our own devices. 

This program outputs results in .zip and .html formats. We can't inspect them on Sphinx, so we'll need to copy them to our own devices. Open a new terminal on your shell by clicking: shell --> new window 

On our new terminal/window, we need to copy our `fastqc` files to our own computer using the `scp` command 

``` 
scp hteddlet@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/hteddlet/2_skewer_SRR6922185/\*html .
```

We can now open that new `fastqc` report and see that there are fewer total sequences than there were at first, so that means we successfully trimmed our sequence! 

### Mapping Reads to Reference Genome using BWA (Burrows-Wheeler Alignment): Genome #2: SRR6922185
Now, we can map our reads from Genome #1 to the reference genome using `bwa`

Before that, we need to make a new directory for the BWA. Lets get back into our `hteddlet` directory. This is our current path: 

```
/pickett_sphinx/teaching/EPP622_2024/test2/analysis/hteddlet/2_skewer_SRR6922185
```
But we want move to go to this path: 

```
/pickett_sphinx/teaching/EPP622_2024/test2/analysis/hteddlet
```
To do that: since we are inside the `hteddlet` directory within the `2_skewer_SRR6922141` directory, we just need to jump back 1 directory. To do that, we will use the command `cd ..`

The 2 dots after the `cd` command lets us go back 1 directory! 

```
cd ..
```
Now we are in the right spot! 

Now lets create a new directory called 3_bwa_SRR6922185 and move into it
```
mkdir 3_bwa_SRR6922185
cd 3_bwa_SRR6922185
```
Next, we will download and index the reference genome. This genome has already been downloaded for us, and here is the path to find it: 
```
/pickett_sphinx/teaching/EPP622_2024/raw_data/genome
```
Before we download the reference genome, lets make a directory within the 3_bwa_SRR6922185 directory to put the reference genome into. 
```
mkdir solenopsis_genome_index
cd solenopsis_genome_index
```
For easy access to the reference genome, lets symbolically link the reference genome to our directories 
```
ln -s ../../../../raw_data/genome/solenopsis_invicta_genome.fa.gz* .
```

Lets go back into our 3_bwa_SRR6922141 directory by using the `cd ..` command 
``
cd..
``
Now lets symbollically link our trimmed `fastqc` file to our 3_bwa_SRR6922185 directory
```
ln -s ../2_skewer_SRR6922185/SRR6922185_1.fastq_trimmed-trimmed.fastq .
```
Now, we will load `bwa` and `samtools` using `spack`. When we use `bwa`, the output will be a `SAM` file, and we will need to convert it to a `BAM` file. 
```
spack load bwa
spack load samtools@1.15.1
```
Lets run it and convert it into a `BAM` file 
```
bwa mem -t 3 \
> solenopsis_genome_index/solenopsis_invicta_genome.fa.gz \
> SRR6922185_1.fastq_trimmed-trimmed.fastq \
> | samtools sort -@ 3 -m 4G \
> -o SRR6922185_1_sorted.bam
```
This is a longer piece of code with multiple variables, so this is why we use them: 
1. `-t` = the number of threads used 
2. `samtools` = converts the `SAM` file into a `BAM` file
3. `-@` and `-m` = number of threads to run the entire job and how much memory used per thread 

After that completes running, we can extract the statistics from the sorted.bam file using `samtools flagstat` and move it to a separate file.

```
samtools flagstat SRR6922185_1_sorted.bam > SRR6922185_1_sorted.bam.stats
```
Next, we can open the `SRR6922185_1_sorted.bam.stats` file to view different statistics using the `cat` command 
```
cat SRR6922185_1_sorted.bam.stats 
```
After seeing the statistics from the `sorted.bam.stats` file, the % of reads mapped is very high, but unfortunately, this percentage is wrong because `bwa` only counts reads that map back to the reference genome as input reads. 

To find the correct # of reads mapped we will use:
1. `bc` to calculate the total number of reads from the `fastq` file
2. `cat` to concatenate (link things together) the fastq file
3. `|` to pipe the file to `wc -l` which will give us the number of lines in the file 

```
spack load bc%gcc@8.4.1
echo $(cat SRR6922185_1.fastq_trimmed-trimmed.fastq | wc -l)/4 | bc
```

### Adding Read Groups: Genome #2: SRR6922185
Now we need to add the reading group information to be able to preform the rest of the analysis. Read group information allows us to distinguish samples and detect any errors 

To do this, we will use the `AddOrReplaceReadGroups`command through GATK

To add the read groups, we will use:
1. --INPUT = your sorted `BAM` file
2. --OUTPUT = name of your new file 
3. --RGSM = name of the sample the input belongs to
4. --RGLB = name of the library this sample belongs to
5. --RGPL = name of the platform that was used 
6. --RGPU = platform unit that describes the sample 

```
/pickett_shared/software/gatk-4.2.6.1/gatk \
> AddOrReplaceReadGroups \
> --INPUT SRR6922185_1_sorted.bam \
> --OUTPUT SRR6922185_1_sorted.RG.bam \
> --RGSM SRR6922185_1 \
> --RGLB SRR6922185_1 \
> --RGPL ILLUMINA \
> --RGPU SRR6922185_1
```

### Samtools Index: Genome #2: SRR6922185
Since we have a sorted BAM file with read groups, we now need to load `samtools` and create an index with the `samtools` index.

```
spack load samtools@1.15.1
samtools index SRR6922185_1_sorted.RG.bam
```
### Calling Variants with GATK prep: Genome #2: SRR6922185
To call our variants, we will be using the tool `GATK`, which is used for a variety of analyses

Before we use `GATK`, we need to create a new directory for our variants 
```
mkdir 4_gatk_SRR6922185
cd 4_gatk_SRR6922185
```
We will next make more symbolic links for the files we will use: 

1. link the sorted `RG BAM` file and its index
```
ln -s $(readlink -e ../3_bwa_SRR6922185/*_sorted.RG.*) ./
```

2. link some relevant reference genome files
```
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz .
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz.gzi .
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz.fai .
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.dict .
```

### Variant Calling: Genome #2: SRR6922185
We will finally be using `GATK`, and withing `GATK`, we will be using a tool called `HaplotypeCaller`, which can call variants on a single sample. For our purposes, we will only be calling variants on a single chromosome (NC_052664.1)

To call the variants, we will use: 
1. `-R` = reference file to create the alignments
2. `-I` = `BAM` file you want to use to call the variants 
3. `-O` = where you want to write the output VCF
4. `bamout` = outputs the reads that were realigned when calling the variants 
5. `-L` = Location where you would like to call variants from 

```
/pickett_shared/software/gatk-4.2.6.1/gatk \
> --java-options "-Xmx4G" \
> HaplotypeCaller \
> -R solenopsis_invicta_genome.fa.gz \
> -I SRR6922185_1_sorted.RG.bam \
> -O SRR6922185_NC_052664.1.vcf \
> -bamout SRR6922185_sorted_NC_052664.1.RG.realigned.bam \
> -L NC_052664.1
```
### Calling SNPs and Indels: Genome #2: SRR6922185
To call SNPs and Indels we will use the tool `bcftools`, which will create a summary of the data, and then we will view the file with `cat`

```
spack load bcftools
bcftools stats SRR6922185_NC_052664.1.vcf > SRR6922185_NC_052664.1.vcf.stats.txt
cat SRR6922185_NC_052664.1.vcf.stats.txt 
```



## Running fastqc #3
Since we will be identifying SNPs and indels for 4 different genomes, we will be doing each genome separately. For each subsequent step, there will be directions that correlate to a specific genome. We will move onto the second genome: SRR6922185

### Running fastqc: Genome #3: SRR6922187
First, we will make a directory where we will run `fastqc`
```
mkdir 1_fastqc_SRR6922187
cd 1_fastqc_SRR6922187 
```
Next, we will create a symbolic link (also known as a soft link) to the raw data to keep everything organized so we don't get lost. We will use the command `ln -s` to do that 

```
ln -s ../../../raw_data/SRR6922187_1.fastq .
```

Now, lets load `fastqc` using the command `spack`
```
spack load fastqc
```

Now, lets run the program for this genome 
```
fastqc SRR6922187_1.fastq 
```
Since `fastqc` creates .zip and .html files, we cannot open them within Sphinx. We need to copy these files on our own devices. 

This program outputs results in .zip and .html formats. We can't inspect them on Sphinx, so we'll need to copy them to our own devices. Open a new terminal on your shell by clicking: shell --> new window 

On our new terminal/window, we need to copy our `fastqc` files to our own computer using the `scp` command 
```
scp hteddlet@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/hteddlet/1_fastqc_SRR6922187/\*html .
```

### Running Skewer: Genome #3: SRR6922187
Next, we will use the program `skewer`, which is an adapter trimmer for our paired-end reads. It can detect and remove adapter sequences, and trim sequences based on its quality score. 

We will now go back to our personal directory we made earlier (`/pickett_sphinx/teaching/EPP622_2024/test2/analysis/hteddlet`), and make a new directory for skewer 
```
mkdir 2_skewer_SRR6922187
cd 2_skewer_SRR6922187
```
Next, we will create another symbolic link to the raw data in this new directory to keep everything organized so we don't get lost. We will use the command `ln -s` to do that 

```
ln -s ../../../raw_data/SRR6922187_1.fastq .
```

Skewer is already loaded on sphinx, so we dont have to load `skewer` like we had to load `fastqc`

This is a longer piece of code with multiple variables, so this is why we use them: 
1. `-t` = the number of threads used, in this case, we are using 2 
2. `-l` = the minimum length of the specific sequence we want to keep and not trim 
3. `-Q` = the minimum mean quality score of the sequence (this was already generated, and we can see it on our `fastqc` .html output file)

```
/sphinx_local/software/skewer/skewer \
>     -t 2 \
>     -l 95 \
>     -x AGATCGGAAGAGCGGTTCAGCAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG \
>     -Q 30 SRR6922187_1.fastq \
>     -o SRR6922187_1.fastq_trimmed
```

### Running fastqc on trimmed files: Genome #3: SRR6922187
Since we have trimmed Genome #1, we now can check its new quality scores using `fastqc`. We don't need to load `fastqc` again, since we did that earlier. 

```
fastqc SRR6922187_1.fastq_trimmed-trimmed.fastq
```
Just like last time, since `fastqc` creates .zip and .html files, we cannot open them within Sphinx. We need to copy these files on our own devices. 

This program outputs results in .zip and .html formats. We can't inspect them on Sphinx, so we'll need to copy them to our own devices. Open a new terminal on your shell by clicking: shell --> new window 

On our new terminal/window, we need to copy our `fastqc` files to our own computer using the `scp` command 

``` 
scp hteddlet@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/hteddlet/2_skewer_SRR6922187/\*html .
```
We can now open that new `fastqc` report and see that there are fewer total sequences than there were at first, so that means we successfully trimmed our sequence! 

### Mapping Reads to Reference Genome using BWA (Burrows-Wheeler Alignment): Genome #3: SRR6922187
Now, we can map our reads from Genome #3 to the reference genome using `bwa`

Before that, we need to make a new directory for the BWA. Lets get back into our `hteddlet` directory. This is our current path: 

```
/pickett_sphinx/teaching/EPP622_2024/test2/analysis/hteddlet/2_skewer_SRR6922185
```
But we want move to go to this path: 

```
/pickett_sphinx/teaching/EPP622_2024/test2/analysis/hteddlet
```
To do that: since we are inside the `hteddlet` directory within the `2_skewer_SRR6922141` directory, we just need to jump back 1 directory. To do that, we will use the command `cd ..`

The 2 dots after the `cd` command lets us go back 1 directory! 

```
cd ..
```
Now we are in the right spot! 

Now lets create a new directory called 3_bwa_SRR6922187 and move into it
```
mkdir 3_bwa_SRR6922187
cd 3_bwa_SRR6922187
```
Next, we will download and index the reference genome. This genome has already been downloaded for us, and here is the path to find it: 
```
/pickett_sphinx/teaching/EPP622_2024/raw_data/genome
```
Before we download the reference genome, lets make a directory within the 3_bwa_SRR6922185 directory to put the reference genome into. 
```
mkdir solenopsis_genome_index
cd solenopsis_genome_index
```
For easy access to the reference genome, lets symbolically link the reference genome to our directories 
```
ln -s ../../../../raw_data/genome/solenopsis_invicta_genome.fa.gz* .
```

Lets go back into our 3_bwa_SRR6922141 directory by using the `cd ..` command 
``
cd..
``
Now lets symbollically link our trimmed `fastqc` file to our 3_bwa_SRR6922187 directory
```
ln -s ../2_skewer_SRR6922187/SRR6922187_1.fastq_trimmed-trimmed.fastq .
```
Now, we will load `bwa` and `samtools` using `spack`. When we use `bwa`, the output will be a `SAM` file, and we will need to convert it to a `BAM` file. 
```
spack load bwa
spack load samtools@1.15.1
```
Lets run it and convert it into a `BAM` file 
```
bwa mem -t 3 \
> solenopsis_genome_index/solenopsis_invicta_genome.fa.gz \
> SRR6922187_1.fastq_trimmed-trimmed.fastq \
> | samtools sort -@ 3 -m 4G \
> -o SRR6922187_1_sorted.bam
```
This is a longer piece of code with multiple variables, so this is why we use them: 
1. `-t` = the number of threads used 
2. `samtools` = converts the `SAM` file into a `BAM` file
3. `-@` and `-m` = number of threads to run the entire job and how much memory used per thread 

After that completes running, we can extract the statistics from the sorted.bam file using `samtools flagstat` and move it to a separate file.

```
samtools flagstat SRR6922187_1_sorted.bam > SRR6922187_1_sorted.bam.stats
```

Next, we can open the `SRR6922187_1_sorted.bam.stats` file to view different statistics using the `cat` command 
```
cat SRR6922187_1_sorted.bam.stats 
```
After seeing the statistics from the `sorted.bam.stats` file, the % of reads mapped is very high, but unfortunately, this percentage is wrong because `bwa` only counts reads that map back to the reference genome as input reads. 

To find the correct # of reads mapped we will use:
1. `bc` to calculate the total number of reads from the `fastq` file
2. `cat` to concatenate (link things together) the fastq file
3. `|` to pipe the file to `wc -l` which will give us the number of lines in the file 

```
spack load bc%gcc@8.4.1
echo $(cat SRR6922187_1.fastq_trimmed-trimmed.fastq | wc -l)/4 | bc
```

### Adding Read Groups: Genome #3: SRR6922187
Now we need to add the reading group information to be able to preform the rest of the analysis. Read group information allows us to distinguish samples and detect any errors 

To do this, we will use the `AddOrReplaceReadGroups`command through GATK

To add the read groups, we will use:
1. --INPUT = your sorted `BAM` file
2. --OUTPUT = name of your new file 
3. --RGSM = name of the sample the input belongs to
4. --RGLB = name of the library this sample belongs to
5. --RGPL = name of the platform that was used 
6. --RGPU = platform unit that describes the sample 

```
/pickett_shared/software/gatk-4.2.6.1/gatk \
> AddOrReplaceReadGroups \
> --INPUT SRR6922187_1_sorted.bam \
> --OUTPUT SRR6922187_1_sorted.RG.bam \
> --RGSM SRR6922187_1 \
> --RGLB SRR6922187_1 \
> --RGPL ILLUMINA \
> --RGPU SRR6922187_1
```

### Samtools Index: Genome #3: SRR6922187
Since we have a sorted BAM file with read groups, we now need to load `samtools` and create an index with the `samtools` index.

```
spack load samtools@1.15.1
samtools index SRR6922187_1_sorted.RG.bam
```
### Calling Variants with GATK prep: Genome #3: SRR6922187
To call our variants, we will be using the tool `GATK`, which is used for a variety of analyses

Before we use `GATK`, we need to create a new directory for our variants 
```
mkdir 4_gatk_SRR6922187
cd 4_gatk_SRR6922187
```

We will next make more symbolic links for the files we will use: 

1. link the sorted `RG BAM` file and its index
```
ln -s $(readlink -e ../3_bwa_SRR6922187/*_sorted.RG.*) ./
```

2. link some relevant reference genome files
```
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz .
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz.gzi .
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz.fai .
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.dict .
```

### Variant Calling: Genome #3: SRR6922187
We will finally be using `GATK`, and withing `GATK`, we will be using a tool called `HaplotypeCaller`, which can call variants on a single sample. For our purposes, we will only be calling variants on a single chromosome (NC_052664.1)

To call the variants, we will use: 
1. `-R` = reference file to create the alignments
2. `-I` = `BAM` file you want to use to call the variants 
3. `-O` = where you want to write the output VCF
4. `bamout` = outputs the reads that were realigned when calling the variants 
5. `-L` = Location where you would like to call variants from 

```
/pickett_shared/software/gatk-4.2.6.1/gatk \
> --java-options "-Xmx4G" \
> HaplotypeCaller \
> -R solenopsis_invicta_genome.fa.gz \
> -I SRR6922187_1_sorted.RG.bam \
> -O SRR6922187_NC_052664.1.vcf \
> -bamout SRR6922187_sorted_NC_052664.1.RG.realigned.bam \
> -L NC_052664.1
```

### Calling SNPs and Indels: Genome #3: SRR6922187
To call SNPs and Indels we will use the tool `bcftools`, which will create a summary of the data, and then we will view the file with `cat`

```
spack load bcftools
bcftools stats SRR6922187_NC_052664.1.vcf > SRR6922187_NC_052664.1.vcf.stats.txt
cat SRR6922187_NC_052664.1.vcf.stats.txt 
```


## Running fastqc #4
Since we will be identifying SNPs and indels for 4 different genomes, we will be doing each genome separately. For each subsequent step, there will be directions that correlate to a specific genome. We will move onto the fourth genome: SRR6922236

### Running fastqc: Genome #4: SRR6922236
First, we will make a directory where we will run `fastqc`
```
mkdir 1_fastqc_SRR6922236
cd 1_fastqc_SRR6922236
```
Next, we will create a symbolic link (also known as a soft link) to the raw data to keep everything organized so we don't get lost. We will use the command `ln -s` to do that 

```
ln -s ../../../raw_data/SRR6922236_1.fastq .
```

Now, lets load `fastqc` using the command `spack`
```
spack load fastqc
```

Now, lets run the program for this genome 
```
fastqc SRR6922236_1.fastq 
```
Since `fastqc` creates .zip and .html files, we cannot open them within Sphinx. We need to copy these files on our own devices. 

This program outputs results in .zip and .html formats. We can't inspect them on Sphinx, so we'll need to copy them to our own devices. Open a new terminal on your shell by clicking: shell --> new window 

On our new terminal/window, we need to copy our `fastqc` files to our own computer using the `scp` command 

```
scp hteddlet@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/hteddlet/1_fastqc_SRR6922236/\*html .
```
### Running Skewer: Genome #4: SRR6922236
Next, we will use the program `skewer`, which is an adapter trimmer for our paired-end reads. It can detect and remove adapter sequences, and trim sequences based on its quality score. 

We will now go back to our personal directory we made earlier (`/pickett_sphinx/teaching/EPP622_2024/test2/analysis/hteddlet`), and make a new directory for skewer 
```
mkdir 2_skewer_SRR6922236
cd 2_skewer_SRR6922236
```

Next, we will create another symbolic link to the raw data in this new directory to keep everything organized so we don't get lost. We will use the command `ln -s` to do that 

```
ln -s ../../../raw_data/SRR6922236_1.fastq .
```

Skewer is already loaded on sphinx, so we dont have to load `skewer` like we had to load `fastqc`

This is a longer piece of code with multiple variables, so this is why we use them: 
1. `-t` = the number of threads used, in this case, we are using 2 
2. `-l` = the minimum length of the specific sequence we want to keep and not trim 
3. `-Q` = the minimum mean quality score of the sequence (this was already generated, and we can see it on our `fastqc` .html output file)

```
/sphinx_local/software/skewer/skewer \
>     -t 2 \
>     -l 95 \
>     -x AGATCGGAAGAGCGGTTCAGCAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG \
>     -Q 30 SRR6922236_1.fastq \
>     -o SRR6922236_1.fastq_trimmed
```

### Running fastqc on trimmed files: Genome #4: SRR6922236
Since we have trimmed Genome #1, we now can check its new quality scores using `fastqc`. We don't need to load `fastqc` again, since we did that earlier. 

```
fastqc SRR6922236_1.fastq_trimmed-trimmed.fastq
```
Just like last time, since `fastqc` creates .zip and .html files, we cannot open them within Sphinx. We need to copy these files on our own devices. 

This program outputs results in .zip and .html formats. We can't inspect them on Sphinx, so we'll need to copy them to our own devices. Open a new terminal on your shell by clicking: shell --> new window 

On our new terminal/window, we need to copy our `fastqc` files to our own computer using the `scp` command 

``` 
scp hteddlet@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/hteddlet/2_skewer_SRR6922236/\*html .
```
We can now open that new `fastqc` report and see that there are fewer total sequences than there were at first, so that means we successfully trimmed our sequence! 

### Mapping Reads to Reference Genome using BWA (Burrows-Wheeler Alignment): Genome #3: SRR6922187
Now, we can map our reads from Genome #3 to the reference genome using `bwa`

Before that, we need to make a new directory for the BWA. Lets get back into our `hteddlet` directory. This is our current path: 

```
/pickett_sphinx/teaching/EPP622_2024/test2/analysis/hteddlet/2_skewer_SRR6922236
```
But we want move to go to this path: 

```
/pickett_sphinx/teaching/EPP622_2024/test2/analysis/hteddlet
```
To do that: since we are inside the `hteddlet` directory within the `2_skewer_SRR6922236` directory, we just need to jump back 1 directory. To do that, we will use the command `cd ..`

The 2 dots after the `cd` command lets us go back 1 directory! 

```
cd ..
```
Now we are in the right spot! 

Now lets create a new directory called 3_bwa_SRR6922236 and move into it
```
mkdir 3_bwa_SRR6922236
cd 3_bwa_SRR6922236
```
Next, we will download and index the reference genome. This genome has already been downloaded for us, and here is the path to find it: 
```
/pickett_sphinx/teaching/EPP622_2024/raw_data/genome
```
Before we download the reference genome, lets make a directory within the 3_bwa_SRR6922236 directory to put the reference genome into. 
```
mkdir solenopsis_genome_index
cd solenopsis_genome_index
```
For easy access to the reference genome, lets symbolically link the reference genome to our directories 
```
ln -s ../../../../raw_data/genome/solenopsis_invicta_genome.fa.gz* .
```

Lets go back into our 3_bwa_SRR6922236 directory by using the `cd ..` command 
``
cd..
``
Now lets symbollically link our trimmed `fastqc` file to our 3_bwa_SRR6922236 directory
```
ln -s ../2_skewer_SRR6922236/SRR6922236_1.fastq_trimmed-trimmed.fastq .
```
Now, we will load `bwa` and `samtools` using `spack`. When we use `bwa`, the output will be a `SAM` file, and we will need to convert it to a `BAM` file. 
```
spack load bwa
spack load samtools@1.15.1
```

Lets run it and convert it into a `BAM` file 
```
bwa mem -t 3 \
> solenopsis_genome_index/solenopsis_invicta_genome.fa.gz \
> SRR6922236_1.fastq_trimmed-trimmed.fastq \
> | samtools sort -@ 3 -m 4G \
> -o SRR6922236_1_sorted.bam
```
This is a longer piece of code with multiple variables, so this is why we use them: 
1. `-t` = the number of threads used 
2. `samtools` = converts the `SAM` file into a `BAM` file
3. `-@` and `-m` = number of threads to run the entire job and how much memory used per thread 

After that completes running, we can extract the statistics from the sorted.bam file using `samtools flagstat` and move it to a separate file.

```
samtools flagstat SRR6922236_1_sorted.bam > SRR6922236_1_sorted.bam.stats
```

Next, we can open the `SRR6922236_1_sorted.bam.stats` file to view different statistics using the `cat` command 
```
cat SRR6922236_1_sorted.bam.stats 
```

After seeing the statistics from the `sorted.bam.stats` file, the % of reads mapped is very high, but unfortunately, this percentage is wrong because `bwa` only counts reads that map back to the reference genome as input reads. 

To find the correct # of reads mapped we will use:
1. `bc` to calculate the total number of reads from the `fastq` file
2. `cat` to concatenate (link things together) the fastq file
3. `|` to pipe the file to `wc -l` which will give us the number of lines in the file 

```
spack load bc%gcc@8.4.1
echo $(cat SRR6922236_1.fastq_trimmed-trimmed.fastq | wc -l)/4 | bc
```

### Adding Read Groups: Genome #4: SRR6922236
Now we need to add the reading group information to be able to preform the rest of the analysis. Read group information allows us to distinguish samples and detect any errors 

To do this, we will use the `AddOrReplaceReadGroups`command through GATK

To add the read groups, we will use:
1. --INPUT = your sorted `BAM` file
2. --OUTPUT = name of your new file 
3. --RGSM = name of the sample the input belongs to
4. --RGLB = name of the library this sample belongs to
5. --RGPL = name of the platform that was used 
6. --RGPU = platform unit that describes the sample 

```
/pickett_shared/software/gatk-4.2.6.1/gatk \
> AddOrReplaceReadGroups \
> --INPUT SRR6922236_1_sorted.bam \
> --OUTPUT SRR6922236_1_sorted.RG.bam \
> --RGSM SRR6922236_1 \
> --RGLB SRR6922236_1 \
> --RGPL ILLUMINA \
> --RGPU SRR6922236_1
```

### Samtools Index: Genome #4: SRR6922236
Since we have a sorted BAM file with read groups, we now need to load `samtools` and create an index with the `samtools` index.

```
spack load samtools@1.15.1
samtools index SRR6922236_1_sorted.RG.bam
```
### Calling Variants with GATK prep: Genome #4: SRR6922236
To call our variants, we will be using the tool `GATK`, which is used for a variety of analyses

Before we use `GATK`, we need to create a new directory for our variants 
```
mkdir 4_gatk_SRR6922236
cd 4_gatk_SRR6922236
```

We will next make more symbolic links for the files we will use: 

1. link the sorted `RG BAM` file and its index
```
ln -s $(readlink -e ../3_bwa_SRR6922236/*_sorted.RG.*) ./
```

2. link some relevant reference genome files
```
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz .
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz.gzi .
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz.fai .
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.dict .
```

### Variant Calling: Genome #4: SRR6922236
We will finally be using `GATK`, and withing `GATK`, we will be using a tool called `HaplotypeCaller`, which can call variants on a single sample. For our purposes, we will only be calling variants on a single chromosome (NC_052664.1)

To call the variants, we will use: 
1. `-R` = reference file to create the alignments
2. `-I` = `BAM` file you want to use to call the variants 
3. `-O` = where you want to write the output VCF
4. `bamout` = outputs the reads that were realigned when calling the variants 
5. `-L` = Location where you would like to call variants from 

```
/pickett_shared/software/gatk-4.2.6.1/gatk \
> --java-options "-Xmx4G" \
> HaplotypeCaller \
> -R solenopsis_invicta_genome.fa.gz \
> -I SRR6922236_1_sorted.RG.bam \
> -O SRR6922236_NC_052664.1.vcf \
> -bamout SRR6922236_sorted_NC_052664.1.RG.realigned.bam \
> -L NC_052664.1
```

### Calling SNPs and Indels: Genome #4: SRR6922236
To call SNPs and Indels we will use the tool `bcftools`, which will create a summary of the data, and then we will view the file with `cat`

```
spack load bcftools
bcftools stats SRR6922236_NC_052664.1.vcf > SRR6922236_NC_052664.1.vcf.stats.txt
cat SRR6922236_NC_052664.1.vcf.stats.txt 
```