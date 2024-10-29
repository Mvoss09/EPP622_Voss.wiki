For exam 3 I am going to attempt to assemble some nanopore reads. To do this I will begin by doing a fastqc to check the data quality and then assembling with Flye. I will make a new directory within the test3 directory where I will keep all of my files and do my analyses. 

### Doing a QC with fastqc 

I just want to do a quick quality check on my data because that is good practice, I will do this right in my 1_flye folder. 
*Note* The 1_flye directory is created in the next step rather than this one, just to keep the process together. The symbolic link is also in that step as well. I could create a directory for fastqc, but I did this out of order as I got my flye script to work before my fastqc script to work. If I was to do this again I could do the below code to create a fastqc directory for my 1st folder, or I could have created a 0 directory.

```
#Potential code for a fastqc folder 

mkdir 1_fastqc
cd 1_fastqc

#or I could use this if my 1_flye was already done

mkdir 0_fastqc
cd fastqc
```

The text from my fastqc script is posted below

```
#!/bin/bash
#SBATCH -J fastqc
#SBATCH --nodes=1
#SBATCH --cpus-per-task=48
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 03:00:00
#SBATCH --mem=192G
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=mvoss2@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate fastqc
infile=/lustre/isaac/proj/UTK0318/test3/analysis/mvoss2/1_flye/microcitrus_australasica_nanopore.4.fastq
fastqc -t 3 $infile

```
This was quick and successfully ran in about 3 minutes. Now that I have this I want to open a new terminal and scp this onto my desktop. In my new terminal I will ```pwd``` to see where I am and then use the code below to make sure my file is copied where I want it to be.

```
cd Desktop\EPP622\Exams
scp mvoss2@dtn1.isaac.utk.edu:/lustre/isaac/proj/UTK0318/test3/analysis/mvoss2/1_flye/*html .
```
Now that the file is on my desktop I can open it and see that there is really poor per base sequence quality here, which is surprising. The number of input reads was 253,650.

### Assembling with Flye

```
cd /lustre/isaac/proj/UTK0318/test3/analysis/mvoss2
mkdir 1_flye
cd 1_flye
```

I will want to symbolically link the data I will be using within this folder. I have not used Flye before and so I will have to install it.

```
ln -s /lustre/isaac/proj/UTK0318/test3/raw_data/citrus/microcitrus_australasica_nanopore.4.fastq
conda create -n flye bioconda::flye
```
This process will take a bit and then when it is done, I can activate it, I will know it is activated when the base changes to say flye. 

```
conda activate flye
nano fly.qsh

#!/bin/bash
#SBATCH -J flye
#SBATCH --nodes=1
#SBATCH --cpus-per-task=48
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 03:00:00
#SBATCH --mem=192G
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=mvoss2@utk.edu


flye --nano-raw /lustre/isaac/proj/UTK0318/test3/raw_data/citrus/microcitrus_australasica_nanopore.4.fastq \
 --o /lustre/isaac/proj/UTK0318/test3/analysis/mvoss2/1_flye \
     --genome-size 331m \
     --threads 8

sbatch fly.qsh
```
This takes awhile to run, and so I will work on my other exam question while I am waiting. I can check on the status occasionally by using ```squeue --me``` or by using ```ls``` and as the process is running I will see the outputs begin to roll in. This process took me just over 2 hours to successfully run. Flye produces 3 main output files. The first is ```assembly.fasta``` which will be the final assembly, this contains contigs and possibly scaffolds. There is ```assembly_graph.{gfa|gv}``` which is the final repeat graph, and ```assembly_info.txt``` which will tell me extra information about contigs, like length and such. I can't do much with the gfa files and so I will need to convert them to fasta files, gfatools will do this for me!

```
conda activate gfatools
gfatools gfa2fa assembly_graph.gfa > assembly_graph.fasta
```
I can look at these files using ```cat``` or ```grep``` but I am not getting great statistics from them. Next I will use BBmap to try and answer some of my questions. This is also information coming from the ```assembly_graph```, which again is the final repeat graph, but Flye produced a ```assembly.fasta``` for me which is what I will be using to look at.

```
conda activate bbmap 
stats.sh in=assembly.fasta > assembly.stats
```
Now I will check out the stats in my new file. I have 538 scaffold and contigs, meaning there are no gaps. My sequence total is only 35.454 MB which is much smaller than expected, meaning this accounts for less than half of the genome. My N/L50 is 34/229.619 KB and my N/L90 is 222/28.452 KB; so both are small compared to the overall size. My largest scaffold is 1.989 MB and only 81.51% of the genome is in 144 scaffolds that are bigger than 50KB.

### Compleasm

Now that I have looked at my stats, I want to move onto using compleasm. I will create this directory and then ```cd``` into it. Once I have done this, then I can symbolically link my ```fasta``` file. Once I do this, I will create a sbatch script, then I will run it. 

```
mkdir 2_compleasm
cd 2_compleasm

ln -s ../1_flye/assembly.fasta .

nano compleasm.qsh

#!/bin/bash
#SBATCH -J compleasm
#SBATCH --nodes=1
#SBATCH --cpus-per-task=10
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 03:00:00
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=mvoss2@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate compleasm
compleasm download eudicots_odb10
compleasm \
                run \
                -a assembly.fasta \
                -o assembly.compleasm \
                -t 10 \
                -l eudicots_odb10

sbatch compleasm.qsh
```
I will check on this occasionally by using ```squeue --me```, and this took me about 10 minutes to run. Once this is done running, I can ```cd``` into the directory to see what was created. A ```summary.txt``` file was produced and I can ```cat``` this to see what is going on. In this summary file it starts off with ```S``` which are the single copy complete genes. These are genes that can be entirely aligned in the assembly, with only one copy present. My file has 11.82% ```S``` genes and that is 275 of my total. The next is ```D``` and that is duplicated complete genes, genes that can be completely aligned in the assembly, with more than one copy present. My data is 0.26% ```D``` and that is 6 of my total. ```F``` is fragmented genes subclass 1, genes which only a portion of the gene is present in the assembly, and the rest of the gene cannot be aligned. My data is 0.39% ```F``` which is 9 of my total. ```I``` is fragmented genes subclass 2, genes in which a section of the gene aligns to one position in the assembly, while the remaining part aligns to another position, and I have none of these. ```M``` is missing genes, meaning these are genes with no alignment present in the assembly and this is 87.53% of my data, or 2,036 of my total. My N is 2,326. 







### References

https://github.com/mikolmogorov/Flye
https://www.citrusgenomedb.org/organism/5800#:~:text=Chromosome%20Number%202n%3D2x%3D18,Genome%20Size%20~311%20Mb
https://github.com/huangnengCSU/compleasm?tab=readme-ov-file

Neng Huang, Heng Li, compleasm: a faster and more accurate reimplementation of BUSCO. Bioinformatics, 39, btad595, 2023. [doi:10.1093/bioinformatics/btad595](https://doi.org/10.1093/bioinformatics/btad595)





