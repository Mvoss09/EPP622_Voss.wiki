For exam 3 I am going to attempt to assemble some nanopore reads. To do this I will begin by assembling with Flye. I will make a new directory within the test3 directory where I will keep all of my files and do my analyses. 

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
This takes awhile to run, and so I will work on my other exam question while I am waiting. I can check on the status occasionally by using ```squeue --me``` or by using ```ls``` and as the process is running I will see the outputs begin to roll in. This process took me 45 minutes to run. 





I want to do a quality check on my data just to see what is going on, and because this is good practice. I am working in Isaac and so I will be trying to do everything in scripts.

``` 
conda activate fastqc
nano fastqc.qsh
```
The text in my script is posted below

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

conda load fastqc
fastqc /lustre/isaac/proj/UTK0318/test3/raw_data/citrus/microcitrus_australasica_nanopore.4.fastq
 -o /lustre/isaac/proj/UTK0318/test3/analysis/mvoss2/1_flye

```

References: 

https://github.com/mikolmogorov/Flye
https://www.citrusgenomedb.org/organism/5800#:~:text=Chromosome%20Number%202n%3D2x%3D18,Genome%20Size%20~311%20Mb





