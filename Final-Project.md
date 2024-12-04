# Final Project Lab Notebook 

#### For this project, the command line and python3 were used for all data analysis steps. The raw and processed data is located on my local environment in the folder 

```
/Users/hannahteddleton/desktop/SNP_final_project
```

#### Since Neogen sent me many files (n=6) with different information in .txt and .csv formats, we need to pull and compile specific (SNP and genotype) information into 2 new files: `.map` and `.ped` files for future `PLINK` insertion 

#### First we need to load `python3` into our command line environment

```
python3
```

#### Next, we need to load and import all of our modules that will be needed and used for downstream analysis 

```
import pandas as pd
import glob
import gzip
from sys import argv
import time
import numpy as np
```

#### Now that we have imported all our necessary modules, we now need to create a function that will create a specific list that will maintain order from the original files as we create new ones. This is important because `PLINK` is specific on how `.map` and `.ped` files should be formatted

```
def ulist(seq):
    seen = set()
    seen_add = seen.add
    return [x for x in seq if not (x in seen or seen_add(x))]
seen_add(x))]

start =time.time()
```

#### Now we need to exit python3 and go back into the command line to establish the input directory and the output prefix that will be used in downstream steps. The input directory is the path where the original/raw files are within, and the output prefix is what you want the new files to be named. 

```
exit
```

#### We will create a python script within nano to establish the input directory and output prefix: 

```
nano SNP_script.py
```

#### This is what is contained within the python script to set the input directory and output prefix: 

```
import sys

if len(sys.argv) < 3:
        print("Usage: python3 SNP_script.py <input_directory> <output_prefix>")
        sys.exit(1)

# Assign each argument to a variable 
dir = sys.argv[1] # Input directory
out_prefix = sys.argv[2] # Output prefix

# Print each variable to check that the assignment worked 
print(f"Input directory: {dir}")
print(f"Output prefix: {out_prefix}")
```

#### Since we have the saved script, we can now set the input directory and output prefix in the command line

```
python3 SNP_script.py /Users/hannahteddleton/desktop/SNP_project.py SNP_final_files

```

#### The output should print as seen below: 

#### In the previous code we are telling the command line which script to use: `SNP_script.py`, where the input directory is: `/Users/hannahteddleton/desktop/SNP_project.py`, and what we want the final files to be named: `SNP_final_files`

```
Input directory: /Users/hannahteddleton/desktop/SNP_project.py
Output prefix: SNP_final_files
```

#### Now we can re-enter python to do the rest of the analysis 

```
python3
```

#### Now we will use the function `glob` to find all our raw files within the specified input directory

```
import glob
dir = "/Users/hannahteddleton/desktop/SNP_final_project" 
print(glob.glob(dir + "/*"))
```

#### The output should print all of the files within the input directory that has a `/` in its title. Since all of the files from Neogen have a `/` in its name, all of the raw files will be printed: 

```
['/Users/hannahteddleton/desktop/SNP_final_project/University of Tennessee_Beever_OVNG50V02_20240927_LocusXDNA.csv', '/Users/hannahteddleton/desktop/SNP_final_project/SNP_Map.txt', '/Users/hannahteddleton/desktop/SNP_final_project/University of Tennessee_Beever_OVNG50V02_20240927_LocusSummary.csv', '/Users/hannahteddleton/desktop/SNP_final_project/Sample_Map.txt', '/Users/hannahteddleton/desktop/SNP_final_project/University of Tennessee_Beever_OVNG50V02_20240927_FinalReport.txt', '/Users/hannahteddleton/desktop/SNP_final_project/University of Tennessee_Beever_OVNG50V02_20240927_DNAReport.csv']
```

#### Next, we need to set up a function that makes the assumption that each "unique run" was held within our input directory and all the information is contained within specific files with the following suffixes: 

```
for xx in glob.glob(dir + "/*"):
    if "FinalReport.txt" in xx:
        freport = xx

    if "SNP_Map.txt" in xx:
        map = xx

    if "Sample_Map.txt" in xx:
        samples = xx
```

#### Next, within the final report, it will generate information from the header based off its assay and run information: 

```
with open(freport, "r") as file:
    header = [next(file) for x in range(10)]
    date = header[2].split('\t')[1].split(' ')
[0].split('/')
    if len(date[0]) == 1:
        date[0] = "0" + date[0]
    if len(date[1]) == 1:
        date[1] = "0" + date[1]
    date = date[2] + date[0] + date[1]
    assay = header[3].strip().split('\t')
[2].strip(".bpm")
    nSNP = header[4].strip().split('\t')[1]
    nSample = header[6].strip().split('\t')[1]
    animal_dict = {}
    snps = []
    for line in file:
```

#### Now, we will cycle through the other parts of the file and pull out its SNP information 

```
lsplit = line.strip().split('\t')
animal = lsplit[1]
snp = lsplit[0]
if animal not in animal_dict.keys():
    animal_dict.update({animal:[]})

animal_dict[animal].append(lsplit[2]+lsplit[3])
```

#### Next, we will append the specific SNP information to its dictionary that is related to the specific animal 

```
snps.append(snp)
```

#### We will now fix the issue where if an animal has a missing genotype, it will now be coded as "00" instead of "--" like PLINK prefers 

```
new_animal_dict = {}
for key, value in animal_dict.items():
    value = [x if x != "--" else "00" for x in value]
    new_animal_dict[key] = value
```

### To create the `.ped` (genotype information) file: we will cycle through the animal dictionary and write out the genotypes that relate to the animals #ID in the correct format: 

```
SNP_final_files = "output_filename" 
with open(SNP_final_files + ".ped", "w") as outfile: 
    for key in animal_dict.keys():
        outfile.write(str(key + " " + key + " 0 0 0 -9 " + ' '.join([str(elem) for elem in animal_dict[key]])+ "\n"))
```

#### We will now exit python to create the .map file 

```
exit
```

### To create the `.map` (SNP information) file, we will cycle through the `SNP.Map.txt` file, extract, and rearrange the necessary information for the SNP information in `PLINK` format: 1st column: chromosome #, 2nd column: SNP Name, 3rd column: genetic distance, 4th column: base pair position 

#### Based on the column location of the necessary information in the raw file, we will tell command line where the chromosome number, SNP name, genetic distance, and base pair location is and rearrange it for PLINK format

#### For example: since the chromosome position is in column 3 in the original file, but we want it in the first column in the final file, we will write it as {print $3}, and so on for each variable 

```
awk 'BEGIN {OFS="\t"} {print $3, $2, 0, $4}' SNP_Map.txt > SNP_final.map 
```


### We now created two file types: a `.map` file (SNP information) and a `.ped` file (genotype information) 

### The `.map` and `.ped` files need to be used together within PLINK to do downstream analysis 

### The `.map` file contains the: chromosome #, SNP name, genetic distance (Neogen did not provide this, so this variable is coded as 0), and base-pair location of the SNP 

### The `.ped` file contains the: different IDs, sex, phenotype, and genotype 