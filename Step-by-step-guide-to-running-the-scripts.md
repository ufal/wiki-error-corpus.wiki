# How to run the scripts

## Prerequisites
1. NLTK & NLTK data.
2. Access to cluster machines and `qsub` command.

## Prepare the environment

1. You will require large amounts of disk space.
2. If the Wiki dump file size is 10GB, then you will require at least 40GB of free space for storing temporary files.
3. Always supply **absolute path** to scripts that require paths and directories. 
4. Always run the scripts on powerful machines. 

## Step 0: Download the XML dump file

Wikipedia dumps are available here: [https://dumps.wikimedia.org/](https://dumps.wikimedia.org/). You can download the individual language dumps from here: [https://dumps.wikimedia.org/backup-index.html](https://dumps.wikimedia.org/backup-index.html).

When downloading the XML dump, please download the dump under the section **All pages with complete edit history.**

## Step 1: Divide the large XML dump into single page XML files

* `XML_FILE_PATH` - Refers to the absolute path to the _uncompressed XML file_. 
* `WORK_DIR` - The directory under which you will be storing the temporary files. 
* `CODE_ROOT` - Location where you have cloned `wiki-error-corpus`.

_You do not have to define any of the above variables. Wherever the above variables are used in the following commands, you have to substitute the appropriate location in your commands._ 

There is an English XML dump available at this location: 
/net/cluster/TMP/loganathan/wiki_dump/en/downloaded/enwiki-20151102-pages-meta-history4.xml-p000103129p000104998

`XML_FILE_PATH=/net/cluster/TMP/loganathan/wiki_dump/en/downloaded/enwiki-20151102-pages-meta-history4.xml-p000103129p000104998`


***

**_Run this command:_**

`${CODE_ROOT}/run/run_stage1.sh ${XML_FILE_PATH} ${WORK_DIR}/stage1 ${CODE_ROOT}`

**_Script parameters:_**

1. XML dump file path.
2. Location (`${WORK_DIR}/stage1`) where the output of this step should be stored.
3. Location where you have cloned `wiki-error-corpus`.


**_Output:_**

Large number of small XML files are stored under the output directory `${WORK_DIR}/stage1`. Each XML file corresponds to a single Wikipedia page with all the revision history.

***

## Step 2: Parse the Wikipedia pages

This step requires `qsub` command. You need to run this script on cluster. 


***

**_Run this command:_**

`${CODE_ROOT}/run/run_stage2.sh ${WORK_DIR}/stage1 ${WORK_DIR}/stage2 ${CODE_ROOT}`

**_Script parameters:_**

1. Step 1 output directory.
2. Location (`${WORK_DIR}/stage2`) where the output of this step should be stored.
3. Location where you have cloned `wiki-error-corpus`.

**_Output:_**

This step parses each XML file produced from Step 1. **This step essentially removes any markup present in the main text content. The XML structure of the Wikipedia page is kept intact.** The output of this step is stored in the location `${WORK_DIR}/stage2`.

*** 

### Errors to be fixed

The underlying Wikipedia parsing script is here: wiki-error-corpus/lib/WikiExtractor.py
This script essentially removes all markup inside the Wikipedia page content inside the XML tags `<text>...</text>`. Unfortunately, sometimes, this script also removes the surrounding tag </text>, which is problematic for parsing the XML data. The data fixed is in the following step. However, the code has to be somehow fixed. This particular code is part of the Wikipedia Extractor - https://github.com/attardi/wikiextractor 

## Step 2a: Fix errors in the parsed data

This step requires `qsub` command. You need to run this script on cluster. 

This step removes any HTML tags present in the data. This step is required to make sure that the XML file is well-formed, meaning only XML Wiki tags are present in the Wikipedia page. Any tag that is opened and not closed will result in SAX parsing error in Step 3. Any tag error, i.e., either the tag is opened but not closed and vice versa will not be processed at all in Step 3. 

**This step does not fix all the missing tag errors. This step makes sure that the XML files are parsed properly with SAX parser in the next step. If the XML file is not parsed in the next step, you may have to identify the error and fix the data in this step.**


***

**_Run this command:_**

`${CODE_ROOT}/run/run_stage2a.sh ${WORK_DIR}/stage2 ${WORK_DIR}/stage2a ${CODE_ROOT}`

**_Script parameters:_**

1. Step 2 output directory.
2. Location (`${WORK_DIR}/stage2a`) where the output of this step should be stored.
3. Location where you have cloned `wiki-error-corpus`.

**_Output:_**

This step fixes some errors in the parsed data. The data is still in XML standard and the following step requires clean XML format to parse the XML data and extract the text Wiki contents from the pages. The output of this step is stored in the location `${WORK_DIR}/stage2a`.

*** 

## Step 3: Parse XML data and extract revisions from each Wikipedia page

This step requires `qsub` command. You need to run this script on cluster. 


***

**_Run this command:_**

`${CODE_ROOT}/run/run_stage3.sh ${WORK_DIR}/stage2a ${WORK_DIR}/stage3 ${CODE_ROOT}`

**_Script parameters:_**

1. Step 2a output directory.
2. Location (`${WORK_DIR}/stage3`) where the output of this step should be stored.
3. Location where you have cloned `wiki-error-corpus`.

**_Output:_**

The output of this step is stored in the location `${WORK_DIR}/stage3`.

*** 

## Step 4: Extract spelling errors

This step requires `qsub` command. You need to run this script on cluster. 


***

**_Run this command:_**

`${CODE_ROOT}/run/run_stage4.sh ${WORK_DIR}/stage3 ${WORK_DIR}/stage4 ${CODE_ROOT} ${LANG} ${MAX_EDIT}`

**_Script parameters:_**

1. Step 3 output directory.
2. Location (`${WORK_DIR}/stage4`) where the output of this step should be stored.
3. Location where you have cloned `wiki-error-corpus`.
4. `LANG` - Language of the Wikipedia content.
5. `MAX_EDIT` - Maximum edit distance between the correct word and misspelled word. **It is recommended to try with values 3 or 2.**

`LANG` parameter is required to segment the text and tokenize the sentence according to the language dependent scripts. This segmentation and tokenization is done by `NLTK`. NLTK has a support for `czech, danish, dutch, english, estonian, finnish, french, german, greek, italian, norwegian, poish, portuguese, slovene, spanish, swedish, turkish`. `english` should be able to work decently even if you are running the spelling error extraction scripts on some other languages other than the ones listed earlier. 

**_Output:_**

The output of this step is stored in the location `${WORK_DIR}/stage4`.

*** 


## Step 5: Clean and create easily readable spelling error data.

**_Run this command:_**

`${CODE_ROOT}/run/clean_error_data.sh ${WORK_DIR}/stage4 ${WORK_DIR}/error_corpus`

**_Script parameters:_**

1. Step 4 output directory.
2. Location (`${WORK_DIR}/error_corpus`) where the output of this step should be stored.

**_Output_**

In the `${WORK_DIR}/error_corpus` directory, you should be able to find the following files.

1. `error_sen.txt` - One sentence per line, some words are misspelled. 
2. `orig_error_words_sorted_counts.txt` - Each line starts with the frequency of errors, correct word delimited by `\t:\t` with the misspelled word.
3. `orig_error_words.txt` - Each line starts with the correct word delimited by `\t:\t` with the misspelled word.
4. `orig_sen.txt` - One sentence per line, all words are correctly spelled. You should compare this against `error_sen.txt`


***