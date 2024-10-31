For the final project I will be working with 16s amplicon data from *Chrysomya megacephala* specimens that were captured from the Anthropology Research Facility (ARF) and UT Gardens. 

### Transferring FASTQ files and doing FASTQC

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
