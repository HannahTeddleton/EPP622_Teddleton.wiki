# Final Project Lab Notebook 

### For this project, the command line and python3 were used for all data analysis steps. The raw and processed data is located on my local environment in the folder 

```
/Users/hannahteddleton/desktop/SNP_final_project
```

### Since Neogen sent many files with different information in .txt and .csv formats, we need to pull and compile specific (SNP and genotype) information into 2 new files: `.map` and `.ped` files for future `PLINK` insertion 

### First we need to load `python3` into our command line environment

```
python3
```

### Next, we need to load and import all of our modules that will be needed and used for downstream analysis 

```
import pandas as pd
import glob
import gzip
from sys import argv
import time
import numpy as np
```

### Now that we have imported all our necessary modules, we now need to create a function that will create a specific list that will maintain order from the original files as we create new ones. This is important because `PLINK` is specific on how `.map` and `.ped` files should be formatted

```
def ulist(seq):
    seen = set()
    seen_add = seen.add
    return [x for x in seq if not (x in seen or seen_add(x))]
seen_add(x))]

start =time.time()
```

### Now we need to exit python3 and go back into the command line to establish the input directory and the output prefix that will be used in downstream steps. The input directory is the path where the origional/raw files are within, and the output prefix is what you want the new files to be named. 

```
exit
```

### We will create a python script within nano to establish the input directory and output prefix: 

```
nano SNP_script.py
```

### This is what is contained within the python script to set the input directory and output prefix: 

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

### Since we have the saved script, we can now set the input directory and output prefix

```
python3 SNP_script.py /Users/hannahteddleton/desktop/SNP_project.py processed_files

```

### The output should print as seen below since in the previous code we are telling the command line which script to use: `SNP_script.py`, where the input directory is: `/Users/hannahteddleton/desktop/SNP_project.py`, and what we want the final files to be named: `processed_files`

```
Input directory: /Users/hannahteddleton/desktop/SNP_project.py
Output prefix: processed_files
```

### Now we can re-enter python to do the rest of the analysis 

```
python3
```

### Now we will use the function `glob` to find all our raw files within the specified input directory

```
import glob
dir = "/Users/hannahteddleton/desktop/SNP_final_project" 
print(glob.glob(dir + "/*"))
```

The output should print all of the files within the input directory that has a `/` in its title. Since all of the files from Neogen follow this pattern, all of the raw files will be printed: 

```
['/Users/hannahteddleton/desktop/SNP_final_project/University of Tennessee_Beever_OVNG50V02_20240927_LocusXDNA.csv', '/Users/hannahteddleton/desktop/SNP_final_project/SNP_Map.txt', '/Users/hannahteddleton/desktop/SNP_final_project/University of Tennessee_Beever_OVNG50V02_20240927_LocusSummary.csv', '/Users/hannahteddleton/desktop/SNP_final_project/Sample_Map.txt', '/Users/hannahteddleton/desktop/SNP_final_project/University of Tennessee_Beever_OVNG50V02_20240927_FinalReport.txt', '/Users/hannahteddleton/desktop/SNP_final_project/University of Tennessee_Beever_OVNG50V02_20240927_DNAReport.csv']
```

### Next, we need to set up a function that makes the assumption that each "unique run" was held within our input directory and all the information is contained within specific files with the following suffixes: 

```
for xx in glob.glob(dir + "/*"):
    if "FinalReport.txt" in xx:
        freport = xx

    if "SNP_Map.txt" in xx:
        map = xx

    if "Sample_Map.txt" in xx:
        samples = xx
```




