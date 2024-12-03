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



