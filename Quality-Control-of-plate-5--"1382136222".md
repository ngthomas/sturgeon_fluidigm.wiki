
# Timeline:

1. Obtain Chip summary November 3 15 from Ellen (see email "Sturgeon Plate 5 Map")
2. Fill in Sample and Assay label
3.

## Prep 
* Require to export Sample and Assay label to the bml file
* I changed all cluster labels to "No Call" by tinytask
* Export out as csv (1382136222.csv)

## Assessment
```
cd /Users/tng/Desktop/tng/sturgeon_fluidigm/data/assess_5thChip
ln -s /Users/tng/Desktop/tng/sturgeon_fluidigm/data/four_training_chips/*.csv .
#follow step #2 - https://github.com/ngthomas/sturgeon_fluidigm/blob/master/tutorial/guide_to_combined_plot.Rmd
# make sure 1382136222.csv is the last csv in the bash for loop script
#combined all 1-4 plates as plate 1
 awk 'FS=","{if($1<=4){$1=1} if($1==5){$1=2}OFS=","; print $0}' combined_plate.CSV > combined.CSV
```

```R
library(ggplot2)
library(plyr)
library(dplyr)
# this should point to the location where you have the R dependency script: depensity.R 
source("/Users/tng/Desktop/tng/sturgeon_fluidigm/src/r/depensity.R")

# change to your working directory
setwd("/Users/tng/Desktop/tng/sturgeon_fluidigm/data/assess_5thChip")

# read your preprocess csv file
csv.file<-read.csv("combined.CSV")

# function makes ggplot pdf file 
# first argument: your csv file; second argument: prefix for your pdf file
# n.groups: # of separated pdf files
MakeIntensityPlot(csv.file, prefix="plate_x_y", n.groups=2)

```

