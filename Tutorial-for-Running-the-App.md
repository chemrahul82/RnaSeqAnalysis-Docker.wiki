
### Overview:

This app executes the NGS RnaSeq data analysis workflow/pipeline. The workflows utilizes docker, thus making this app deployable/transferrable. Just install docker, download the Dockerfiles, build the images, and download the wrapper script, and you will be all set to run it without the need of installing any tools, dependencies etc.

### Snippet of the Workflow:

```
* convert bam to fastq, if input is bam
* optional downsampling if the input is bam
* trim adapter using cutadapt
* map reads using STAR (splice junctions)
* map the unmapped reads from STAR using Bowtie2
* merge the alignments from STAR & Bowtie2--> this will be the bam file for downstream analyses
* use HTSeq to compute coverage of genes
* use Picard to get alignment summary metrics
* use Picard to get RnaSeq metrics
* use Cufflinks to estimate transcript abundance
```

### Building the docker containers in your host system:

Download the tar and extract it. You will find a directory "Dockerfiles". You will see multiple subdirectories within this, each of which contains the Dockerfile for building the respective image.
Go inside each subdirectory and build the container inside the directory where the dockerfile exists. The command for making the container is written at the top of the Dockerfile. For example, to make the image that will download and construct the hg19 reference fasta, do the following:

```
cd hg19/
docker build -t genomicsdocker/hg19:ion .
```

genomicsdocker is my dockerhub id, hg19 is the container name, and ion is the tag of the container.

### Pulling a docker image from Dockerhub:

If you don't want to build the containers yourself in your host system, you can download them from Dockerhub. For example, to pull the container for picard, execute the command:

```
docker pull genomicsdocker/picard:tag 
```
### Main Wrapper Script:

The main wrapper script that stitches together all the containers to execute the workflow is located under the bin directory 

### Run the App:

Create a shell script to run the wrapper script by parsing the relevant input arguments


### Examples of how to run the app [based on v0.0.2a (beta)]:

* **IonTorrent Single-end read data with hg19 reference:**

```
python -u /data/results/projects/RnaSeq/bin/RNASeqAnalysis.py \
    --inpfile /data/results/projects/RnaSeq/LS/LS_158/Run3/RNA_Barcode_None_001_rawlib.bam \
    --outdir /data/results/projects/RnaSeq/LS/LS_158/Run3 \
    --ncpu 16
```

* **Illumina TruSeq Paired-end data with mm10 reference:**

```
python -u /rawdata/Rahul/dockerize/apps/RnaSeqWorkflow/bin/RNASeqAnalysis_dev.py \
    --inpfile /rawdata/marylens/test/test_R1.fastq /rawdata/marylens/test/test_R2.fastq \
    --outdir /rawdata/marylens/test/output \
    --organism mm10 \
    --ncpu 16 \
    --readtype PE \
    --libtype fr-unstranded \
    --strand NONE \
    --trim_adapter No \
    --platform others
```

### Options in v0.0.2a:

```
usage: RNASeqAnalysis_dev.py [-h] [-i  [...]] [-d] [-f] [-a] [-D] [-A] [-O]
                             [-p] [-l] [-S] [-m] [-c] [-n] [-r] [-x STARIDX]
                             [-y] [-g] [-M] [-t] [-R]

optional arguments:
  -h, --help            show this help message and exit
  -i  [ ...], --inpfile  [ ...]
                        The input bam/fastq
  -d , --outdir         The output directory
  -f , --fracread       The Fraction of reads to be subsampled
  -a , --trim_adapter   Whether or not adapter to be trimmed
  -D , --readtype       The sequencing type: single end or paired end
  -A , --adapter        The adapter sequence
  -O , --organism       The reference organism
  -p , --platform       The RnaSeq platform
  -l , --libtype        The library type option for cufflinks
  -S , --strand         The strand specificity option for Picard
                        CollectRnaSeqMetrics
  -m , --fraglenMean    The expected (mean) fragment length
  -c , --cleanup        clean intermediate alignments only or index files as
                        well
  -n , --ncpu           The number of CPUs to be used
  -r , --reference      The reference genome fasta sequence if organism option
                        is set to others
  -x STARIDX, --STARidx STARIDX
                        The directory of STAR prebuilt idx files
  -y , --bowtie2idx     The path of bowtie2 prebuilt idx files (including
                        basename) for reference genome
  -g , --gene_gtf       The gene annotation GTF file
  -M , --mask_gtf       The annotation GTF file for regions to be ignored
  -t , --refFlat        The transcript annotation file in refFlat format
  -R , --rRNA_interval 
                        The interval file for rRNA sequence
```