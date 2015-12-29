# How to run the scripts

## Prerequisites
1. NLTK & NLTK data.
2. Access to cluster machines and `qsub` command.

## Prepare the environment

1. You will require large amounts of disk space.
2. If the Wiki dump file size is 10GB, then you will require at least 40GB of free space for storing temporary files.
3. Always supply **absolute path** to scripts that require paths and directories. 

## Step 0: Download the XML dump file

Wikipedia dumps are available here: [https://dumps.wikimedia.org/](https://dumps.wikimedia.org/). You can download the individual language dumps from here: [https://dumps.wikimedia.org/backup-index.html](https://dumps.wikimedia.org/backup-index.html).

When downloading the XML dump, please download the dump under the section **All pages with complete edit history.**

## Step 1: Divide the large XML dump into single page XML files

* `XML_FILE_PATH` - Refers to the absolute path to the _uncompressed XML file_. 
* `WORK_DIR` - The directory under which you will be storing the temporary files. 
* `CODE_ROOT` - Location where you have cloned `wiki-error-corpus`.
