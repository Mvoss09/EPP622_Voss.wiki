For the final project I will be working with 16s amplicon data from *Chrysomya megacephala* specimens that were captured from the Anthropology Research Facility (ARF) and UT Gardens. 

### Data Storage Structure

The files for this project are stored in a less than ideal way but it should only be tedious for the first step. I have all of the fastq.gz files in a folder called ```FASTQ_Generation_2022-03-13_23_21_58Z-540062523``` and within that folder there are 97 samples from 95 individuals, and 2 blanks. Each of those individual folders has two fastq.gz files within it. When I go to do my fastqc I will have to create a script that will work around this. 

### Transferring FASTQ files, performing FASTQC, and quality trimming files 

To start, I had to get the data from my advisor. There were a ton of files, and I downloaded them to my local desktop. I had to transfer these files to Sphinx which is where I will be doing my final project. I opened a terminal for my local desktop and used the code below, I also opened one where I connected to Sphinx and created a directory for my final project, I am including a separate code block to show that. 
```
mkdir final_project
```
```
scp -r FASTQ* mvoss2@sphinx.ag.utk.edu:/home/mvoss2/final_project
```
Then I could work on the Sphinx terminal and start by creating my fastqc directories and moving my FASTQ folders into it.

```
mkdir 1_fastqc
mv FASTQ* 1_fastqc
cd 1_fastqc
```
The files I copied over are zipped, and so I have to unzip them.
```
unzip FASTQ_Generation_2022-03-13_23_21_58Z-540062523-20241031T173747Z-001.zip
unzip FASTQ_Generation_2022-03-13_23_21_58Z-540062523-20241031T173747Z-002.zip
```
Now that these are unzipped, I can remove the zip files to save space. 
```
rm *zip
```
Now that I have done this, I can create a script that will go into each of these folders, and run fastqc on each ```fastq.gz``` file. In my script I will put the output at ```fastqc_results``` and so I will also have to make this directory. I will have a line for it in the script as well but using ```-p``` I will stop it from creating that directory if it is already there. 

```
mkdir fastqc_results

nano fastqc.sh 

#!/bin/bash
spack load fastqc
parent_dir="1_fastqc/FASTQ_Generation_2022-03-13_23_21_58Z-540062523"
output_dir="1_fastqc/fastqc_results"
for sample_folder in "$parent_dir"/*; do
  if [ -d "$sample_folder" ]; then fastqc "$sample_folder"/*.fastq.gz -o "$output_dir"
 fi
done
```
I will control ```o``` to save this and then hit enter, control ```x``` to exit so I can run this script.

```
bash fastqc.sh
```
This took about 10 minutes to run through all of the files. When I go into the ```fastqc_results``` and run ```ls -lh | wc -l``` I can see that there are 383 files created. This makes sense as my 95 individuals had 2 reads each, and 2 files are produced from each read, plus my 2 blanks. Now I will need to transfer the ```.html``` files to my laptop, so I can view their quality and decide if I will be keeping all of the samples in my analysis. To do this I will open a new terminal for my local computer. The ```fi``` part is what closes my ```if``` statement.

```
cd Desktop/EPP622/Exams/Final_Project
scp mvoss2@sphinx.ag.utk.edu:/home/mvoss2/final_project/1_fastqc/fastqc_results/\*html .
```
There is a lot of samples to look at, and so to keep track of everything I have an excel spreadsheet that will detail if I am keeping the sample within the analysis or not. For example, sample 39 only has one of the reads, and for this reason will not be included in the analysis. The PCR blanks will also not be included. I will remove these from my analysis, and then trim my data. 

```
rm CM-39_S39_L001_R1_001_fastqc.*
rm PCR*
```

### Trimming 

Now I want to trim using Skewer. 
```
mkdir 2_skewer
cd 2_skewer
mkdir trimmed_results 
cd ../
```
Now I will create a script similar to the one I did for the fastqc. 

```
nano skewer.sh

#!/bin/bash

parent_dir="1_fastqc/FASTQ_Generation_2022-03-13_23_21_58Z-540062523"
output_dir="2_skewer/trimmed_results"
mkdir -p "$output_dir"

for sample_folder in "$parent_dir"/*; do
if [ -d "$sample_folder" ]; then
for fastq_file_r1 in "$sample_folder"/*_R1_001.fastq.gz; do
if [ -f "$fastq_file_r1" ]; then
sample_name=$(basename "$fastq_file_r1" _R1_001.fastq.gz)
fastq_file_r2="$sample_folder/${sample_name}_R2_001.fastq.gz"

if [ -f "$fastq_file_r2" ]; then
echo "Running Skewer on: $fastq_file_r1 and $fastq_file_r2"

/sphinx_local/software/skewer/skewer -m pe -q 30 -t 4 -l 95 -o "$output_dir/$sample_name" "$fastq_file_r1" "$fastq$
else
echo "Error: Matching R2 file not found for $fastq_file_r1"
fi
else
echo "Error: No R1 files found in $sample_folder"
fi
done
fi
done

bash skewer.sh
```
Now that these files are trimmed I can run fastqc on them. I have 2 files for each sample again because this is paired end reads. 

```
spack load fastqc
for file in *.fastq; do fastqc "$file"; done
```
Now that this is done, I will want to scp these to my laptop so I can look at them again. I will open a new terminal on my local desktop to do this, and use a similar command from the first step. 

```
cd Desktop/EPP622/Exams/Final_Project/Fastq_trim
scp mvoss2@sphinx.ag.utk.edu:/home/mvoss2/final_project/2_skewer/trimmed_results/\*html .
```
Next, I will want to denoise and cluster the sequences into amplicon sequence variants (ASVs) or operational taxonomic units (OTUs). I will do this using QIIME2 with the DADA2 plug in. 

### Denoise and Clustering using QIIME2

For this step, I plan on using ```QIIME2``` and to do this I will have to install ```miniconda``` within Sphinx. From there I can create a new environment to use this tool. To do this I will navigate back to my home directory and follow the same steps we did in class.

```
cd 
wget https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh
bash Miniforge3-Linux-x86_64.sh
```
Then I will hit enter, and type yes to agree to the conditions. Once this is done I will log out and then log back in. Now that I have logged back in, I will follow the instructions on the QIIME2 website for installation.

```
conda env create -n qiime2-amplicon-2024.10 --file https://data.qiime2.org/distro/amplicon/qiime2-amplicon-2024.10-py310-linux-conda.yml
conda activate qiime2-amplicon-2024.10    #Checking to make sure it was installed properly
qiime --help    #Checking to make sure it was installed properly
```
Upon doing ```qiime --help``` I can see that cutadapt is an optional plugin for this tool, as is ```DADA2```! My samples have already been labeled with identifiers and so I do not have to do a demultiplexing step, but had they not been kept separate, I would need to do that. I need to make a new directory for this step, following the same layout as I have been doing. From what I can see in sources that talk about QIIME2, I will need to create a "manifest file" which is a text file that will map each of my ```fastq``` files to its sample ID. These files should be in ```.tsv``` format. I am going to try and use a script that will generate this for me. This will allow me to properly import my data in a way that QIIME2 can read it. 

```
mkdir 3_QIIME
cd 3_QIIME
conda activate qiime2-amplicon-2024.10
cd ../
nano manifest.sh


#!/bin/bash

trimmed_dir="/pickett/home/mvoss2/final_project/2_skewer/trimmed_results"
manifest_file="manifest-file.tsv"

echo -e "sample-id\tforward-absolute-filepath\treverse-absolute-filepath" > "$manifest_file"

for fastq_file_pair1 in "$trimmed_dir"/*-trimmed-pair1.fastq; do
if [[ -f "$fastq_file_pair1" ]]; then
sample_name=$(basename "$fastq_file_pair1" "-trimmed-pair1.fastq")

unique_sample_id="${sample_name}_R1"

fastq_file_pair2="$trimmed_dir/${sample_name}-trimmed-pair2.fastq"

if [[ -f "$fastq_file_pair2" ]]; then
echo -e "${unique_sample_id}\t${fastq_file_pair1}\t${fastq_file_pair2}" >> "$manifest_file"
else
echo "Warning: Pair2 file for ${sample_name} not found. Skipping this sample."
fi
fi
done

echo "Updated manifest file created: $manifest_file"

bash manifest.sh
```
This will create the manifest file for me so that QIIME2 can understand my data. Then I can move this file into my ```3_QIIME``` directory and run the following code to import the ```.tsv``` file.

```
qiime tools import --type 'SampleData[PairedEndSequencesWithQuality]' --input-path manifest-file.tsv --output-path paired-end-demux.qza --input-format PairedEndFastqManifestPhred33V2
```
I ran this command in a ```screen``` because it was taking a lot time. To do this I used this code: 

```
screen -S qiime
```
Then I ran the command, hit control ```a``` control ```d``` and let it run, to resume your screen you can use ``` screen -r qiime```. I checked on my command about a day and a half later and it had completely run and I had my output file of ```paired-end-demux.qza```. Now that this step is done, I will want to denoise and cluster using ```DADA2```. To do this I used the code below. This command was taking a long time to run, and so I set up a screen for this to work. 

```
screen -S noise 
conda activate qiime2-amplicon-2024.10
qiime dada2 denoise-paired \
  --i-demultiplexed-seqs paired-end-demux.qza \    #input file 
  --p-trim-left-f 0 \   #Do not trim off any of the bases from the beginning of a forward read
  --p-trim-left-r 0 \   #Do not trim off any of the bases from the beginning of a reverse read 
  --p-trunc-len-f 230 \ #Truncating at 230 bp
  --p-trunc-len-r 230 \ #Truncating at 230 bp
  --o-table table2.qza \ #This table will include ASVs and frequencies across samples
  --o-representative-sequences rep-seqs2.qza \ #Representative sequences of each ASV, this will help with taxonomic assignment 
  --o-denoising-stats denoising-stats2.qza #Stats on each step and what reads were retained; helpful for evaluating quality 
```
Then after I ran this code, I used control ```a``` control ```d``` to exit the screen. I let this run for about 6 hours. This step generates the ASVs. There are a lot of other flags I could use within this command, but because this is my first time using ```qiime2``` I want to keep it a bit easier. All of the potential flags can be found at the qiime2 documentation page provided in my references. I am going to run the code below in a screen so I can generate and review the statistics file I just created. The other two files will be important for the next step of my analysis. 

```
qiime metadata tabulate \
  --m-input-file dada2-stats.qza \
  --o-visualization dada2-stats-summ.qzv
```
### References
https://github.com/jstjohn/SeqPrep
https://docs.qiime2.org/2024.10/install/native/#miniconda
https://docs.qiime2.org/jupyterbooks/cancer-microbiome-intervention-tutorial/020-tutorial-upstream/040-denoising.html
https://john-quensen.com/tutorials/processing-16s-sequences-with-qiime2-and-dada2/
https://docs.qiime2.org/jupyterbooks/cancer-microbiome-intervention-tutorial/020-tutorial-upstream/040-denoising.html


