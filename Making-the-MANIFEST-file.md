To get started with qiime2, we have to get qiime2 to recognize our files and to get them into a qiime2 object (.qza). 

Qiime2 recommends many options to complete this process. These options are discussed at https://docs.qiime2.org/2020.2/tutorials/importing/.

There are 4 qiime recognized "sequence types" or formats of sequencing files.
1. EMP single end
2. EMP paired end
3. Casava single end
4. Casava paired end

In general, EMP means they have not been demultiplexed (one file for all the samples) and Casava means they have been demultiplexed. I have always recieved demultiplexed sequence files. However the Casava type requires the names of the files be of a certain type. So you have a choice, you could rename all the files, or you can proceed to the Custom method: Manifest method.

I recommend skipping the first 4 methods they describe and go straight for the customized method: MANIFEST method

#### MANIFEST method

This method requires that a file (the "MANIFEST" file) be created giving qiime2 the information about where the sequence files are located and the sample name they should be given. The MANIFEST file is just a text file with 3 tab delimited columns: 

1. Sample name
2. absolute path to forward reads
3. absolute path to reverse reads.

The following example illustrates a simple fastq manifest file for paired-end read data for three samples.

```{gray}
sample-id forward-absolute-filepath reverse-absolute-filepath
F3D0  /scratch/scholar/john2185/qiime/qiime_with_mothur_data/data/raw/F3D0_S188_L001_R1_001.fastq  /scratch/scholar/john2185/qiime/qiime_with_mothur_data/data/raw/F3D0_S188_L001_R2_001.fastq
F3D141  /scratch/scholar/john2185/qiime/qiime_with_mothur_data/data/raw/F3D141_S207_L001_R1_001.fastq  /scratch/scholar/john2185/qiime/qiime_with_mothur_data/data/raw/F3D141_S207_L001_R2_001.fastq
F3D142  /scratch/scholar/john2185/qiime/qiime_with_mothur_data/data/raw/F3D142_S208_L001_R1_001.fastq  /scratch/scholar/john2185/qiime/qiime_with_mothur_data/data/raw/F3D142_S208_L001_R2_001.fastq
```

The sample name in this file is the name that will the given to the samples from now and forever, so make sure they are what you want.

Since this file is a pain to make from scratch, I recommend that you use mothur to create it.

#### Making the MANIFEST file

##### Step #1: Navigate to the directory with your sequencing files. 
For this tutorial I will use the "mothur with with qiime data" example.

```{gray}

$ cd $RCAC_SCRATCH
$ mkdir qiime/qiime_with_mothur_data
$ cd qiime/qiime_with_mothur_data/
$ cp /depot/microbiome/data/qiime/qiime_with_mothur_data/data/raw/* .
$ ls
```

And this is what you should see:

```
F3D0_S188_L001_R1_001.fastq    F3D146_S212_L001_R2_001.fastq  F3D3_S191_L001_R1_001.fastq
F3D0_S188_L001_R2_001.fastq    F3D147_S213_L001_R1_001.fastq  F3D3_S191_L001_R2_001.fastq
F3D141_S207_L001_R1_001.fastq  F3D147_S213_L001_R2_001.fastq  F3D5_S193_L001_R1_001.fastq
F3D141_S207_L001_R2_001.fastq  F3D148_S214_L001_R1_001.fastq  F3D5_S193_L001_R2_001.fastq
F3D142_S208_L001_R1_001.fastq  F3D148_S214_L001_R2_001.fastq  F3D6_S194_L001_R1_001.fastq
F3D142_S208_L001_R2_001.fastq  F3D149_S215_L001_R1_001.fastq  F3D6_S194_L001_R2_001.fastq
F3D143_S209_L001_R1_001.fastq  F3D149_S215_L001_R2_001.fastq  F3D7_S195_L001_R1_001.fastq
F3D143_S209_L001_R2_001.fastq  F3D150_S216_L001_R1_001.fastq  F3D7_S195_L001_R2_001.fastq
F3D144_S210_L001_R1_001.fastq  F3D150_S216_L001_R2_001.fastq  F3D8_S196_L001_R1_001.fastq
F3D144_S210_L001_R2_001.fastq  F3D1_S189_L001_R1_001.fastq    F3D8_S196_L001_R2_001.fastq
F3D145_S211_L001_R1_001.fastq  F3D1_S189_L001_R2_001.fastq    F3D9_S197_L001_R1_001.fastq
F3D145_S211_L001_R2_001.fastq  F3D2_S190_L001_R1_001.fastq    F3D9_S197_L001_R2_001.fastq
F3D146_S212_L001_R1_001.fastq  F3D2_S190_L001_R2_001.fastq
```

The next thing to do is to open an excel spreadsheet.
Copy the following into the first row. Each should be in its own cell:

`sample-id forward-absolute-filepath reverse-absolute-filepath`

Next we are going to ask unix to give us all the paths to the forward read files:

```{gray}
$ ls -1 "$PWD/"*R1*
```

* The "$PWD/" tells unix to print the present working directory first and then the files with an R1 in the file name
* The -1 tells unix to print each on its own line. (this makes copying to excel easier)

You should get output similar to this but with your absolute path

```
/depot/microbiome/data/qiime/qiime_with_mothur_data/data/raw/F3D0_S188_L001_R1_001.fastq
/depot/microbiome/data/qiime/qiime_with_mothur_data/data/raw/F3D141_S207_L001_R1_001.fastq
/depot/microbiome/data/qiime/qiime_with_mothur_data/data/raw/F3D142_S208_L001_R1_001.fastq
/depot/microbiome/data/qiime/qiime_with_mothur_data/data/raw/F3D143_S209_L001_R1_001.fastq
...
```

And then copy that output into the second column of your excel file under the header forward-absolute-filepath

Then you need the reverse file paths. This is very similar to our last command:


```{gray}
$ ls -1 "$PWD/"*R2*
```

You should get output similar to this but with your absolute path

```
/depot/microbiome/data/qiime/qiime_with_mothur_data/data/raw/F3D0_S188_L001_R2_001.fastq
/depot/microbiome/data/qiime/qiime_with_mothur_data/data/raw/F3D141_S207_L001_R2_001.fastq
/depot/microbiome/data/qiime/qiime_with_mothur_data/data/raw/F3D142_S208_L001_R2_001.fastq
/depot/microbiome/data/qiime/qiime_with_mothur_data/data/raw/F3D143_S209_L001_R2_001.fastq
...
```

Copy that output into the third column of your excel file under the header `reverse-absolute-filepath`

In the first column you will need to enter the sample names that you want to use in your project. Name them wisely because you will be working with these names for the rest of the project and they will be added to some figures, so they should be descriptive, yet short. Sample1 is short but not descriptive. I would suggest using the most important treatment group and an id number, for example, BetaGlucan1, BetaGlucan2, …


### Making the MANIFEST file, the mothur method

Alternatively, you could use mothur to create this file. 

You will run mothur's command make.file

```{gray}
$ module load bioinfo
$ module load mothur
$ mothur "#make.file(inputdir=., type=fastq, prefix=my_project)"
```
Some messages will print to the screen. Mine ends with
```
mothur > make.file(inputdir=., type=fastq, prefix=my_project)
Setting input directory to: /scratch/scholar/john2185/qiime/qiime_with_mothur_data/data/raw/

Output File Names: 
/scratch/scholar/john2185/qiime/qiime_with_mothur_data/data/raw/my_project.files
```
Next you will want to see what mothur created for you. Go ahead and check it in the text editor program called nano

```{gray}
nano my_project.files
```
In this file the first line must be

```
sample-id forward-absolute-filepath reverse-absolute-filepath
```
So go ahead and copy that in the nano window. *Make sure there are tabs between each of those fields. It should look like this:

```

sample-id	forward-absolute-filepath	reverse-absolute-filepath
F3D0_S188	/scratch/snyder/j/john2185/qiime/qiime_with_mothur_data/F3D0_S188_L001_R1_001.fastq     /scratch/snyder/j/john2185/qiime/qiime_with_mothur_data/F3D0_S188_L001_R2_001.fastq
F3D141_S207     /scratch/snyder/j/john2185/qiime/qiime_with_mothur_data/F3D141_S207_L001_R1_001.fastq   /scratch/snyder/j/john2185/qiime/qiime_with_mothur_data/F3D141_S207_L001_R2_001.fastq
F3D142_S208     /scratch/snyder/j/john2185/qiime/qiime_with_mothur_data/F3D142_S208_L001_R1_001.fastq   /scratch/snyder/j/john2185/qiime/qiime_with_mothur_data/F3D142_S208_L001_R2_001.fastq
F3D143_S209     /scratch/snyder/j/john2185/qiime/qiime_with_mothur_data/F3D143_S209_L001_R1_001.fastq   /scratch/snyder/j/john2185/qiime/qiime_with_mothur_data/F3D143_S209_L001_R2_001.fastq
F3D144_S210     /scratch/snyder/j/john2185/qiime/qiime_with_mothur_data/F3D144_S210_L001_R1_001.fastq   /scratch/snyder/j/john2185/qiime/qiime_with_mothur_data/F3D144_S210_L001_R2_001.fastq
F3D145_S211     /scratch/snyder/j/john2185/qiime/qiime_with_mothur_data/F3D145_S211_L001_R1_001.fastq   /scratch/snyder/j/john2185/qiime/qiime_with_mothur_data/F3D145_S211_L001_R2_001.fastq
F3D146_S212     /scratch/snyder/j/john2185/qiime/qiime_with_mothur_data/F3D146_S212_L001_R1_001.fastq   /scratch/snyder/j/john2185/qiime/qiime_with_mothur_data/F3D146_S212_L001_R2_001.fastq
F3D147_S213     /scratch/snyder/j/john2185/qiime/qiime_with_mothur_data/F3D147_S213_L001_R1_001.fastq   /scratch/snyder/j/john2185/qiime/qiime_with_mothur_data/F3D147_S213_L001_R2_001.fastq
F3D148_S214     /scratch/snyder/j/john2185/qiime/qiime_with_mothur_data/F3D148_S214_L001_R1_001.fastq   /scratch/snyder/j/john2185/qiime/qiime_with_mothur_data/F3D148_S214_L001_R2_001.fastq
F3D149_S215     /scratch/snyder/j/john2185/qiime/qiime_with_mothur_data/F3D149_S215_L001_R1_001.fastq   /scratch/snyder/j/john2185/qiime/qiime_with_mothur_data/F3D149_S215_L001_R2_001.fastq
F3D150_S216     /scratch/snyder/j/john2185/qiime/qiime_with_mothur_data/F3D150_S216_L001_R1_001.fastq   /scratch/snyder/j/john2185/qiime/qiime_with_mothur_data/F3D150_S216_L001_R2_001.fastq
F3D1_S189	/scratch/snyder/j/john2185/qiime/qiime_with_mothur_data/F3D1_S189_L001_R1_001.fastq     /scratch/snyder/j/john2185/qiime/qiime_with_mothur_data/F3D1_S189_L001_R2_001.fastq
F3D2_S190	/scratch/snyder/j/john2185/qiime/qiime_with_mothur_data/F3D2_S190_L001_R1_001.fastq     /scratch/snyder/j/john2185/qiime/qiime_with_mothur_data/F3D2_S190_L001_R2_001.fastq
F3D3_S191	/scratch/snyder/j/john2185/qiime/qiime_with_mothur_data/F3D3_S191_L001_R1_001.fastq     /scratch/snyder/j/john2185/qiime/qiime_with_mothur_data/F3D3_S191_L001_R2_001.fastq
F3D5_S193	/scratch/snyder/j/john2185/qiime/qiime_with_mothur_data/F3D5_S193_L001_R1_001.fastq     /scratch/snyder/j/john2185/qiime/qiime_with_mothur_data/F3D5_S193_L001_R2_001.fastq
F3D6_S194	/scratch/snyder/j/john2185/qiime/qiime_with_mothur_data/F3D6_S194_L001_R1_001.fastq     /scratch/snyder/j/john2185/qiime/qiime_with_mothur_data/F3D6_S194_L001_R2_001.fastq
F3D7_S195	/scratch/snyder/j/john2185/qiime/qiime_with_mothur_data/F3D7_S195_L001_R1_001.fastq     /scratch/snyder/j/john2185/qiime/qiime_with_mothur_data/F3D7_S195_L001_R2_001.fastq
F3D8_S196	/scratch/snyder/j/john2185/qiime/qiime_with_mothur_data/F3D8_S196_L001_R1_001.fastq     /scratch/snyder/j/john2185/qiime/qiime_with_mothur_data/F3D8_S196_L001_R2_001.fastq
F3D9_S197	/scratch/snyder/j/john2185/qiime/qiime_with_mothur_data/F3D9_S197_L001_R1_001.fastq     /scratch/snyder/j/john2185/qiime/qiime_with_mothur_data/F3D9_S197_L001_R2_001.fastq

```

If you are unsatisfied with the sample names assigned, you could edit them in nano. If you are OK with everything, this file should be OK to use in qiime.


```{blue}
$ module load Qiime/2-2020.2

$ qiime tools import \
--type 'SampleData[PairedEndSequencesWithQuality]' \
--input-path my_project.files \
--input-format PairedEndFastqManifestPhred33V2 \
--output-path qiime_out/demux-paired-end.qza

$ ls 
```