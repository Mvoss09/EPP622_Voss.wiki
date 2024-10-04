# Getting Started 

To start I first have to go into the test2/analysis directory and make a new directory using my username. For this exam I will be using 4 samples that come from *Solenopsis invicta*, from these samples I will be figuring out how many SNPs and indels are in each sample when compared against the reference genome. I will do this through preforming fastqc, trimming those files, read mapping, adding read groups, and calling variants from each sample using GATK HaplotypeCaller.

``` 
cd /pickett_sphinx/teaching/EPP622_2024/test2/analysis 

mkdir mvoss2 
```

The data sets I will be working with on this exam are SRR6922141, SRR6922185, SRR6922187, SRR6922236. They can be found in /pickett_sphinx/teaching/EPP622_2024/test2/raw_data. To get to them I would use: 

``` 
cd /pickett_sphinx/teaching/EPP622_2024/test2/raw_data 
```

# Step 1: Fastqc 

I want to make my fastqc directory within my mvoss2 directory so I can begin the first step of the exam. 

``` 
mkdir 1_fastqc 

cd 1_fastqc 
```
Now, within this folder, I will create a symbolic link to the raw data. This helps conserve storage space. I will do this using for loops because I want the extra credit!! (Just using the wildcards would have been okay).

```

for file in ../../../raw_data/SRR*.fastq; do  ln -s "$file" .; done

```
This command will symbolically link these datasets into my 1_fastqc directory. Next, I want to run the fastqc, to do this I need to upload it first. 

```
spack load fastqc

for file in SRR*.fastq; do fastqc "$file". ; done

``` 
This produces the .zip files and .html files for each dataset. I can't inspect these on Sphinx and so I will need to scp them to my personal computer. To do this I will open another terminal and put them on my own laptop. This means I do not want to log into Sphinx on my freshly opened terminal. 

```
pwd 

cd Desktop/EPP622

scp mvoss2@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/mvoss2/1_fastqc/\*html .

```
This code uses the wildcard (*) and so it will grab all of the files ending in .html for me and place them in my specified destination on my home computer. This command placed 4 files in my desktop folder that I can now look at online. These files can give me a lot of good information to start with. I can get the number of sequences from my data and the sequence quality. 

# Step 2: Skewer

I will want to create a new directory for this step. I want to back out of my fastqc directory first though, as I do not want these directories nested within each other. Skewer is what I will be using to trim my fastqc files. Skewer is helpful to use because it can detect and remove adapter sequences, and can trim sequences based on phred quality scores. 

```
cd ../ 
mkdir 2_skewer
cd 2_skewer
```

I need to symbolically link the data into this directory as well. I will use the same for loop as before. 

```
for file in ../../../raw_data/SRR*.fastq; do  ln -s "$file" .; done
```
Now that my files are linked I can do a for loop to trim the files with skewer. 
 
```
for f in *fastq
do
	BASE=$( basename $f | sed 's/.fastq//g')
	echo $BASE

	/sphinx_local/software/skewer/skewer \
	-t 2 -l 95 -Q 30 \
	-x AGATCGGAAGAGCGGTTCAGCAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG \
	$f -o $BASE 
done
```
```t``` is for the number of threads we want to use, ```l``` is for minimum length of sequence we want to keep in our analyses, and ```Q``` is for  minimum mean quality score (Phred score) of the sequence (across the entire read length). We could change the Q value depending on the quality of the data.

Now I want to run fastqc on the trimmed files. Once that is done I can scp this to my laptop where I can then check the files again, now that they have been trimmed. The code to do the for loop for the trimmed files is as follows: 
```
for file in *-trimmed.fastq; do fastqc "$file"; done
```
Now that I have created these files I want to go back to the terminal that is not logged into Sphinx so I can get these .html files on my computer.

```
scp mvoss2@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/mvoss2/2_skewer/\*html .
```
Now that I have these files on my computer I can open the files and compare them to the untrimmed files. 

# Step 3: Read Mapping 

I need to back out of this directory and created my bwa directory. After talking to Beant I now realize we did not need to run for loops on all of the symbolic links and such for this exam. After this step I will stop using them unless I need to for the actual analysis. 

```
cd ../
mkkdir 3_bwa
cd 3_bwa 
```
Now I want to make a new directory for the reference genome of *Solenopsis invicta* and symbolically link this. Thankfully this was already indexed, and I did not have to do this step. If I had to do it, though, it would not be difficult. I would use bwa index <my_organism_reference_genome> as the code. 

```
mkdir solenopsis_genome_index
cd solenopsis_genome_index
ln -s ../../../../../raw_data/genome/solenopsis_invicta_genome.fa.gz* .
```
Now my reference genome is linked and I can go back into my 3_bwa directory. I want to symbolically link the trimmed fastq files now. 

```
for file in ../2_skewer/SRR*trimmed.fastq; do ln -s "$file" .; done
ln -s ../2_skewer/SRR*trimmed.fastq .
```
Note- top command was how I would have done this with a for loop and the bottom command is how I would have done this by just using the wildcard. I now need to load bwa and samtools.

```
spack load bwa
spack load samtools@1.15.1
```
Now I want to run the for loop to do this.

```
for file in *.fastq
do
    basename=$(echo "$file" | sed 's/.fastq//')
    echo $file
    echo $basename

    bwa mem -t 6 \
    /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz \
    ${basename}.fastq \
    | samtools sort \
    -@ 3 -m 4G \
    -o ${basename}_sorted.bam
done
```
The ```t``` for number of threads (bwa) could be 3 like we did in class, but I used 6 like we did in the practice. Depending on what and who is on the computer we could even go up to 10 threads. Now that I have ran this I will use samtools flagstat to get some information on primary mappings and supplementary mappings. ```samtools sort``` will convert and sort the output from a SAM file to a BAM file. ```@``` will be the number of threads (samtools) and ```m``` is memory per thread (samtools). 

```
for file in *bam ; do samtools flagstat $file > $file.stats; done
```
Next I will add my read groups. I have started using scripts now to get my code right before I run it. Adding read groups helps us with downstream analysis. This step gives more context to the read groups to help distinguish samples and detect errors. 

```
spack load openjdk@11.0.8_10
spack load samtools@1.15.1

nano rg.sh

for BAM in *_sorted.bam; do
	SAMPLENAME=$(basename "$BAM" | sed 's/_sorted.bam$//')
	/pickett_shared/software/gatk-4.2.6.1/gatk AddOrReplaceReadGroups \
			--INPUT $BAM \
			--OUTPUT ${SAMPLENAME}_sorted.RG.bam \
			--RGSM $SAMPLENAME \
			--RGLB $SAMPLENAME \
			--RGPL ILLUMINA \
			--RGPU $SAMPLENAME

	samtools index ${SAMPLENAME}_sorted.RG.bam
done
```
Control o to write out then control x to exit. The ```--INPUT``` is the sorted BAM file, ```--OUTPUT``` is the name of the new RG file, ```--RGSM``` is the name of the sample the input belongs to, ```--RGLB``` is the name of the library this sample belongs to, ```--RGPL``` is the name of the platform that was used to create these reads, ```--RGPU``` is (intended to be) the platform unit that describes exactly which flowcell, lane, and sample multiplex barcode was used when the reads were created. For us the RGPU will just be our sample! 

```
bash rg.sh
```
Great, now we can move onto gatk.

# Step 4: GATK

Start this step out by backing out of 3_bwa and creating a new directory for this step. GATK is used for various bioinformation analyses. 

```
cd ../
mkdir 4_gatk
cd 4_gatk
```

In this directory we will want to symbolically link the RG BAM and the index. We also have some relevant files we want to link as well that will help us with this step.  

```
ln -s $(readlink -e ../3_bwa/*_sorted.RG.*) ./

ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz . # The compressed reference file
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz.gzi . # The bgzip index for the reference (you only need this file if the reference is bgzipped)
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz.fai . # The genome index from samtools faidx
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.dict . # The sequence dictionary from CreateSequenceDictionary
```
The top command will link our RG BAM files and the bottom four commands are the other relevant files. Now I want to do variant calling using GATK's HaplotypeCaller. 

```
for file in *_sorted.RG.bam; do

    basename=$(echo "$file" | sed 's/_sorted.RG.bam//') /pickett_shared/software/gatk-4.2.6.1/gatk \

    --java-options "-Xmx4G" \ 
    HaplotypeCaller \ 
    -R solenopsis_invicta_genome.fa.gz \ 
    -I "$file" \
    -O "${basename}_NC_052664.1.vcf" \
    -bamout "${basename}_sorted_NC_052664.1.RG.realigned.bam" \ 
    -L NC_052664.1
done
```
```R``` is the reference file used to create alignments, ```I``` is the input BAM I want to use when calling variants, and ```O``` is where I want the to write the output of the vcf. I want to make sure I did this right so I will pick one of my files and look at the top of it to make sure it matches what we saw in class and on the lab. 

```
grep -v '^##' SRR6922141_1-trimmed_NC_052664.1.vcf | head -n 3
```
This is what my output looks like: 
#CHROM  POS     ID      REF     ALT     QUAL    FILTER  INFO    FORMAT  SRR6922141_1-trimmed
NC_052664.1     16784   .       C       G       166.14  .       AC=2;AF=1.00;AN=2;DP=4;ExcessHet=0.0000;FS=0.000;MLEAC=2;MLEAF=1.00;MQ=24.00;QD=25.36;SOR=3.258      GT:AD:DP:GQ:PL  1/1:0,4:4:12:180,12,0
NC_052664.1     16788   .       A       G       166.14  .       AC=2;AF=1.00;AN=2;DP=4;ExcessHet=0.0000;FS=0.000;MLEAC=2;MLEAF=1.00;MQ=24.00;QD=28.73;SOR=3.258      GT:AD:DP:GQ:PL  1/1:0,4:4:12:180,12,0

I also need to find out the number of SNPs and indels I have in my findings. 

```
Spack load bcftools 
for file in *1.vcf; do bcftools stats $file > $file.stats; done
```

# Step 5: Finishing up with IGV

The last part for this exam is to look at a single SNP and a single indel with IVG, and document what we are seeing. I need to scp some files on to my personal computer. I will do this by opening a new terminal and not logging into sphinx. 

```
scp mvoss2@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/mvoss2/copy_4_gatk/solenopsis_invicta_genome.fa .
scp mvoss2@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/mvoss2/copy_4_gatk/solenopsis_invicta_genome.fa.fai .
scp mvoss2@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/mvoss2/copy_4_gatk/SRR*_sorted.RG* .
scp mvoss2@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/mvoss2/copy_4_gatk/SRR*realigned* .
```
After doing this, I see I could have created a tarball. I could then use a simple command to figure out how to copy this to my computer. My code for that is below.

```
tar -hczf igv_files.tar.gz solenopsis_invicta_genome.* SRR*_sorted* SRR*.1.vcf
readlink -e ./igv_files.tar.gz
```
The output of the bottom command was: /pickett_sphinx/teaching/EPP622_2024/test2/analysis/mvoss2/copy_4_gatk/igv_files.tar.gz
I could then use this to scp all files easily to my laptop, which would look like this:

```
scp mvoss2@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/mvoss2/copy_4_gatk/igv_files.tar.gz .
```
Note: Again, this is all for my personal laptop. My path is: /home/mobaxterm/Desktop/EPP622
Once everything is copied onto my laptop, I can go to the IGV online app. For genome, I need to upload both my .fa and .fai file at the same time. I will then move over to the track tab and upload all 5 of the files that correspond to a dataset at a time. Both my SNP and indel that I am going to look at are from my dataset SRR6922141_1 so I will upload all 5 files that are related to that. Once I have done that, I will look through my vcf file to get the position number of my SNP and indel. I will type in a range on the web browser to bring me to that position, and then take a screenshot of my IGV output for my exam sheet. While I uploaded all five files, like the lab shows us to do, this also works just uploading the .bam and .bam.bai file as well, as seen in class while going over questions. This is where we can visualize our results and see if what is in the terminal matches the IGV output. 

# Extra Credit Questions 

I want to continue on with the second extra credit question so I will need to create gvcfs. The gvcfs are good to understand because it is more likely we would look at multiple samples rather than just one. Gvcfs will allow us to do that. 

# Creating the GVCFs

To generate the gvcfs I will do the following: 

```
for file in *_sorted.RG.bam; do

basename=$(echo "$file" | sed 's/_sorted.RG.bam//')
 /pickett_shared/software/gatk-4.2.6.1/gatk\
 --java-options "-Xmx4G"\
 HaplotypeCaller \
  -R solenopsis_invicta_genome.fa.gz \
 -I "$file" \
 -O "${basename}.g.vcf" \
 -ERC GVCF

done
```

Now I want to make my folder number 5 to combine all the gvcf files I just made. I will also want to symbolically link our reference genome and required other supporting files, as well as all the gvcf files I just created. We want to combine all the gvcf because the individual files will not give us the information we want but once we combine all of them into a single file we can view them. 

```
mkdir 5_gatk_combine
cd 5_gatk_combine
ln -s $(readlink -e ../4_gatk/solenopsis_invicta_genome.*) .
ln -s /pickett_sphinx/teaching/EPP622_2024/test2/analysis/mvoss2/4_gatk/*.g.vcf .
```
I want gatk to know which samples to use when calling variants within the dataset so I need to make my sample list. 

```
ls *.g.vcf > sample.list

/pickett_shared/software/gatk-4.2.6.1/gatk \
	CombineGVCFs \
	-R solenopsis_invicta_genome.fa.gz \
	--variant sample.list \
	-O solenopsis_combined.g.vcf
```
Now calculate the genotypes. 

```
/pickett_shared/software/gatk-4.2.6.1/gatk \
	GenotypeGVCFs \
	-R solenopsis_invicta_genome.fa.gz  \
	-V solenopsis_combined.g.vcf \
	-O solenopsis_combined.vcf
```
I have not done any filtering yet, but I still want to look at what I am working with. I will do so using this code: 

```
spack load bcftools

bcftools stats solenopsis_combined.vcf > solenopsis_combined.vcf.stats.txt

less solenopsis_combined.vcf.stats.txt
```
To get out of the less window I type q. I want to move on to the filtering step now, so I will back out of the directory I am in to create a new one. I will symbolically link the genome again and my combined files that I need. 

# Filtering

```
cd ../
mkdir 6_filter
cd 6_filter
ln -s $(readlink -e ../5_gatk_combine/solenopsis_invicta_genome*) .
ln -s $(readlink -e ../5_gatk_combine/solenopsis_combined.vcf*) . 
```
To do the filtering I will use all the same parameters that we used in class. 

```
/pickett_shared/software/gatk-4.2.6.1/gatk \
	VariantFiltration \
	-R solenopsis_invicta_genome.fa.gz  \
	-V solenopsis_combined.vcf \
	-O solenopsis_combined.GATKfilters.vcf \
	--filter-name "QD_filter" --filter-expression "QD < 2.0" \
	--filter-name "FS_filter" --filter-expression "FS > 60.0" \
	--filter-name "MQ_filter" --filter-expression "MQ < 40.0" \
	--filter-name "SOR_filter" --filter-expression "SOR > 4.0" \
	--filter-name "MQRankSum" --filter-expression "MQRankSum < -12.5" \
	--filter-name "ReadPosRankSum" --filter-expression "ReadPosRankSum < -8.0"
```
Now I want to get the number of SNPs and indels after filtering.

```
spack load bcftools

bcftools stats -f "PASS,." ../5_gatk_combine/solenopsis_combined.vcf > solenopsis_combined.vcf.stats.txt

bcftools stats -f "PASS,." solenopsis_combined.GATKfilters.vcf > solenopsis_combined.GATKfilters.vcf.stats.txt

grep 'number of SNPs:' *stats.txt

grep 'number of indels:' *stats.txt
```
By doing the before and after of these I can see how much of a difference there is. 

