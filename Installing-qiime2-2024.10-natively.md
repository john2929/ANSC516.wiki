Due to recent events, it may be easier for Dr. Johnson to install and manage the qiime2 software than to rely on others to do it. Loading conda has changed now from the past, so these instructions are up-to-date as of March 2025.

For more information, see the qiime2 tutorial information here:

https://docs.qiime2.org/2024.10/install/native/

There is also information from Purdue RCAC on creating conda environments

https://www.rcac.purdue.edu/knowledge/scholar/run/examples/apps/python/conda


These are the steps Dr. Johnson followed to install qiime2 ver 2024.10

```
cd /depot/microbiome/apps/

#Load conda as the software manager. For me it was important to 
#write out "module load" rather than using "ml"
module load conda

#delete any old environments under the same I want to use
rcac-conda-env delete -n qiime2-2024.10

#Download the qiime2 installation files
wget https://data.qiime2.org/distro/amplicon/qiime2-amplicon-2024.10-py310-linux-conda.yml

#Create the conda environment
conda env create -n qiime2-amplicon-2024.10 --file qiime2-amplicon-2024.10-py310-linux-conda.yml
rm qiime2-amplicon-2024.10-py310-linux-conda.yml

#Test the software
qiime tools import --help
```

For the next person, all you need to do is activate the environment that Dr. Johnson created.
```
module load conda
#This is the environment
conda activate qiime2-amplicon-2024.10
```

To determine the currently active conda environment, run the following command and look for the line that starts with “active environment”:

```
conda info
```

If you want to unload or deactivate the condo environment use the following
```
conda deactivate
```
