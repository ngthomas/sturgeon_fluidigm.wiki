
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


### working with unnormalize data
```
cd /Users/tng/Desktop/tng/sturgeon_fluidigm/data/assess_5thChip_rr
mkdir raw
cd raw

for i in 1381905043_raw.csv 1381935339_raw.csv 1381992037_raw.csv 1381992302_raw.csv; do cp /Users/tng/Desktop/tng/fluidigm/data/raw/$i $i; done

# transfer 1382136064_raw.csv to here

for i in 1381905043_raw.csv 1381935339_raw.csv 1381992037_raw.csv 1381992302_raw.csv 1382136064_raw.csv; do
perl -e 'chomp;
${file_prefix}=$ARGV[0]; 
open FILE, ${file_prefix}; 
open O, ">".${file_prefix}.".".++$n; 
while(<FILE>){
if(/^\s*$/) { close O; open O, ">".${file_prefix}.".".++$n; }
else { print O $_;}
}' $i;
awk 'NR>2' ${i}.3 |perl -p -e 's/\r//g' > ${i}.exp;
paste -d "," ${i}.5 ${i}.6 ${i}.7 ${i}.8 ${i}.9 ${i}.10 |awk 'BEGIN{FS=","}{ if(NR>2){print $1","$2","$5","$8","$11","$14","$17}}' > ${i}.raw;

cat ${i}.exp ${i}.raw| awk 'BEGIN{FS=","} {if(NR==1){print $0 ",chDOX, chDYE1, chDYE2, bgDOX, bgDYE1, bgDYE2"} else{e[$1]++; if(e[$1]==2){print d[$1]","$2","$3","$4","$5","$6","$7} d[$1]=$0;  }}' > ${i}_tbl;
rm ${i}.exp ${i}.raw;
done


rm *_raw.csv.*
```

```{r}
library(ggplot2)
library(plyr)
library(dplyr)
source("/Users/tng/Desktop/tng/sturgeon_fluidigm/src/r/depensity.R")


setwd("/Users/tng/Desktop/tng/sturgeon_fluidigm/data/assess_5thChip_rr/raw")
test.FILE.1<-read.csv("1381905043_raw.csv_tbl")
test.FILE.2<-read.csv("1381935339_raw.csv_tbl")
test.FILE.3<-read.csv("1381992037_raw.csv_tbl")
test.FILE.4<-read.csv("1381992302_raw.csv_tbl")
test.FILE.5<-read.csv("1382136064_raw.csv_tbl")



sturgeon.FILE <- rbind(cbind("plate"=1, test.FILE.1),
                       cbind("plate"=1, test.FILE.2),
                       cbind("plate"=1, test.FILE.3),
                       cbind("plate"=1, test.FILE.4),
                       cbind("plate"=2, test.FILE.5))

MakeIntensityPlot(sturgeon.FILE, prefix="replate", n.pages=4, self.exclude = T)
```