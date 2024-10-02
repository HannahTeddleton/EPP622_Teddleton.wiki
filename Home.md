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

## Running fastqc
We can now create a soft link (also known as symbolic link) to the raw data to maintain the organization of our data sets. 

Since we will be identifying SNPs and indels for 4 different genomes, we will be doing each genome separately. For each subsequent step, there will be directions that correlate to a specific genome. We will start with the first genome: SRR6922141

### Running fastqc: Genome #1: SRR6922141

