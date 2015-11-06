
# Timeline:

This fifth sturgeon plate was re-run November 4, 15 by Ellen 
2. Fill in Sample and Assay label
3.

## Prep 
* Require to export Sample and Assay label to the bml file
* I changed all cluster labels to "No Call" by tinytask
* Export out as csv (1382136064.csv)

## Assessment

### Comparing this re-run with the first fourth plate
```
cd /Users/tng/Desktop/tng/sturgeon_fluidigm/data/assess_5thChip_rr
ln -s /Users/tng/Desktop/tng/sturgeon_fluidigm/data/four_training_chips/*.csv .
#follow step #2 - https://github.com/ngthomas/sturgeon_fluidigm/blob/master/tutorial/guide_to_combined_plot.Rmd

echo "plate,ID,Assay,Allele X,Allele Y,Name,Type,Auto,Confidence,Final,Converted,Allele X,Allele Y" > combined_plate.CSV
COUNTER=0
for i in *.csv ; do
COUNTER=$[COUNTER + 1]
perl -e 'chomp;
${file_prefix}=$ARGV[0]; 
open FILE, ${file_prefix}; 
open O, ">".${file_prefix}.".".++$n; 
while(<FILE>){
  if(/^\s*$/) { close O; open O, ">".${file_prefix}.".".++$n; }
  else { print O $_;}
}' $i;
awk 'NR>2' ${i}.3 |perl -p -e 's/\r//g' | awk '{if(NR>1){print '$COUNTER'","$0}}' >> combined_plate.CSV;
done
rm *.csv.*



# make sure 1382136064.csv is the last csv in the bash for loop script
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
setwd("/Users/tng/Desktop/tng/sturgeon_fluidigm/data/assess_5thChip_rr")

# read your preprocess csv file
csv.file<-read.csv("combined.CSV")

# function makes ggplot pdf file 
# first argument: your csv file; second argument: prefix for your pdf file
# n.groups: # of separated pdf files
MakeIntensityPlot(csv.file, prefix="plate_x_y", n.groups=2)

```

### Comparing this re-run with the previous one
```

echo "plate,ID,Assay,Allele X,Allele Y,Name,Type,Auto,Confidence,Final,Converted,Allele X,Allele Y" > prior.CSV
COUNTER=0
for i in 1382136064.csv ../assess_5thChip/1382136222.csv; do
COUNTER=$[COUNTER + 1]
perl -e 'chomp;
${file_prefix}=$ARGV[0]; 
open FILE, ${file_prefix}; 
open O, ">".${file_prefix}.".".++$n; 
while(<FILE>){
  if(/^\s*$/) { close O; open O, ">".${file_prefix}.".".++$n; }
  else { print O $_;}
}' $i;
awk 'NR>2' ${i}.3 |perl -p -e 's/\r//g' | awk '{if(NR>1){print '$COUNTER'","$0}}' >> prior.CSV;
done
rm *.csv.*
```

```R
library(ggplot2)
library(plyr)
library(dplyr)
# this should point to the location where you have the R dependency script: depensity.R 
source("/Users/tng/Desktop/tng/sturgeon_fluidigm/src/r/depensity.R")

# change to your working directory
setwd("/Users/tng/Desktop/tng/sturgeon_fluidigm/data/assess_5thChip_rr")

# read your preprocess csv file
csv.file<-read.csv("prior.CSV")

# function makes ggplot pdf file 
# first argument: your csv file; second argument: prefix for your pdf file
# n.groups: # of separated pdf files
MakeIntensityPlot(csv.file, prefix="plate_pre_post", n.groups=2)

```