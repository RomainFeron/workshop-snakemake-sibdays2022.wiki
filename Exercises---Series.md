## Guidelines

Over the course of the workshop, we will implement and improve a workflow to align reads to an assembly, call variants from the read alignment results, and compute some statistics on these variants, loosely based on the official Snakemake tutorial. The goal of the workshop is that after the last series of exercises, you will have implemented a simple workflow with commonly used Snakemake features. You will be able to use this workflow as a reference to implement your own workflows in the future.

All the software required by this workflow is already installed as part of the `snakemake-workflow` Conda environment.

Each section of the workshop - apart from the last one - will end with a series of exercises. You should implement these exercises in the `workflow` directory of this repository. You will be free to chose the names and location of output files for the different steps of your workflow, but we recommend that you at least group all outputs from the workflow in a `results` directory within the `workflow` directory. You should not hesitate to modify and overwrite your code from previous questions when specified in an exercise, as we provide clean solutions for each series of exercises in the `solutions` directory.

We will try to cover everything needed for the exercises in the slides, but we wrote a more detailed documentation for each section in this wiki. You should use this documentation as reference when implementing the exercises.

Each series of exercises is divided in multiple questions. We first provide a general explanation on the context behind each question; we then explicitly describe the task and provide details when they are required. We provide hints that should help you with the most challenging parts of some questions. You should first try to solve the problems without using these hints! If something is not clear at any point, please call us and we will do our best to answer your questions.

In this series of exercises, we will implement a simple variant calling workflow to: 

* align reads to a reference genome
* sort and index the resulting alignment files
* call genomic variants from the sorted alignment files
* process the variant calling results to generate a table of substitution counts

***

## Exercises

### Exercise 1

**Context**

We will start by aligning reads to the reference assembly using the BWA mem algorithm, which is arguably the standard aligner for short reads.

**Task**

Implement a rule to align reads to the already indexed assembly using [BWA](http://bio-bwa.sourceforge.net/).

**Details**

* The reference assembly file is `data/genome.fa`
* For now, your rule should only align the existing reads file: `data/samples/A.fastq`
* The command to align reads to an indexed assembly with BWA is: `bwa mem <assembly_file> <reads_file>`
* BWA mem outputs alignments in SAM format; usually, it is advised to use the BAM format (a compressed binary version of SAM). SAM files can be converted to BAM with the software [Samtools](http://www.htslib.org/doc/samtools.html); in this case, we can pipe the output of BWA to samtools to obtain a BAM file with the following command: `bwa mem <assembly_file> <reads_file> | samtools view -b > <output_file>`. By default, the results of `samtools view` are output to `stdout`, we need to redirect it to the actual output file with `>`
* The output file will have the extension `.bam` (don't forget to specify this in the output directive!).

**Relevant Wiki section**

[Defining rules](Defining-rules)

***

### Exercise 2

**Context**

We have implemented a rule to align reads to a reference, but this rule only works for the reads file `data/samples/A.fastq`. We would like to align another reads file `data/samples/B.fastq`, and maybe even more reads files in the future.

**Task**

Generalize the alignment rule from Exercise 1 to handle any reads file present in `data/samples`, *i.e.* with the format `data/samples/<file_name>.fastq`, and use your updated workflow to aligns reads from `data/samples/B.fastq` to the reference assembly. **From now on, rules should always be written to handle any relevant input from previous rules.**

**Relevant Wiki section**

[Wildcards](Wildcards)


**Hints**

<details>
  <summary>Click to expand</summary>
  <br/> - Use a wildcard to specify the reads file name.
  <br/> - Don't forget the output file extension: '.bam'
</details>

***

### Exercise 3

**Context**

We aligned reads from samples A and B to the reference and generated BAM files. Many analyses require that BAM files are sorted by genomic coordinates, because sorted BAM files can be processed much more easily than unsorted ones.

**Task**

Implement a rule to sort the BAM files with [Samtools](http://www.htslib.org/doc/samtools.html).

**Details**

* The command to sort BAM files with Samtools is `samtools sort -O bam <alignment_file> > <output_file>`
* The **-O** parameter specify the output format. By default, the results are output to `stdout`, which we redirect to the output file with `>`. 
* The output file will have the extension `.sorted.bam` (to differentiate them from the alignment bam files).

***

### Exercise 4

**Context**

We aligned reads from two samples (**A** and **B**) to the reference assembly, and obtained two sorted alignment files. We will now call variants from these two files together; the output will be a [VCF](https://en.wikipedia.org/wiki/Variant_Call_Format) file.

**Task**

Implement a rule to call genomic variants from the alignment files using [BCFtools](https://samtools.github.io/bcftools/bcftools.html).

**Details**
* The command to generate the VCF file is: `bcftools mpileup -f <assembly_file> <alignment_files> | bcftools call -mv - > <output_file>`
* Variant calling processes all alignment files together; your rule will need to gather sorted BAMs for all samples.
* The **-v** flag in bcftools call is used to output only variant sites. The **-m** flags specify to use a specific variant calling model (multiallelic and rare variants caller)
* The output file will have the extension `.vcf`

**Relevant Wiki section**

[The expand syntax](The-'expand'-syntax)

**Hints**

<details>
  <summary>Process all alignment files</summary>
  <br/> - Use the expand syntax to collect all alignment files.
  <br/> - Add a list of samples to your Snakefile for convenience.
</details>

***

### Exercise 5

**Context**

We generated a VCF file for two samples, **A** and **B**. We now want to add a third sample, **C**. The reads file for this sample is already provided in the `data` folder.

**Task**

Generate a VCF file merging all three samples **A**, **B**, and **C**.

**Details**

* Add the sample **C** to the workflow.
* Re-run the workflow; try to remember how Snakemake determines jobs to compute and select your target accordingly. Check what jobs Snakemake is running.
* You can check what jobs will be executed by Snakemake before running the workflow with a *dry run*.

**Relevant Wiki section**

[Executing workflows](Executing-Workflows)

**Hints**

<details>
  <summary>Process all alignment files</summary>
  <br/> - Use the expand syntax to collect all alignment files.
  <br/> - Add a list of samples to your Snakefile for convenience.
</details>

***

### Exercise 6

**Context**

BCF tools calls variants using a probabilistic model. An important parameter of this model is the expected substitution rate. We would like to add a parameter to the variant calling rule to easily specify this substitution rate.

**Task**

Add a non-file parameter to the variant calling rule to control prior substitution rate.

**Details**

* The prior substitution rate is given to `bcftools call` with the parameter **-P**.
* The default value is *0.001*

**Relevant Wiki section**

[Non-file rule parameters](Non-file-rule-parameters)


***

### Exercise 7

**Context**

We now have a VCF file containing all variants for our samples. We would now like to quantify each type of substitution (*e.g.* A->T, C->A, ...) to detect potential biases. 

We provide the external script `compute_substitution_matrix.py` at the root of the `workflow` folder. 

**_If you are ahead, you can have fun writing the Python script yourself._** 

This script should parse the output of the variant calling rule and output a table of substitution counts for each combination of nucleotides. If you decide to implement the script yourself:

* Only consider SNPs, *i.e.* single nucleotide substitutions, ignore insertions and deletions
* A suggestion of final output would be a tabulated file (tsv) containing a matrix with the following structure:

|   | A | T | G | C |
|---|---|---|---|---|
| A | - | x | x | x |
| T | x | - | x | x |
| G | x | x | - | x |
| C | x | x | x | - |

**Task**

Implement a rule to quantify SNP substitutions from the VCF file generated by the variant calling rule.

**Details**

* Call the external Python script `compute_substitution_matrix.py` from the rule using the `script` directive. 

**Relevant Wiki section**

[Executing Python code](Executing-Python-code)


**Hints**

<details>
  <summary>Parsing of VCF file</summary>
  <br/> VCF files are complex and not entirely standardized. Fortunately, for this exercise, we only need very little information that is easily accessible: the reference nucleotide and the variant nucleotide.
The first lines of the file are comments, starting with "##". You can skip these lines when parsing the file.
Then, there is a header line starting with a single "#", that you can skip as well (you could skip all lines starting with "#").
<br/> Then, for each line in the file, we want to split the line with the separator TAB ("\t"); the reference allele will be in the 3rd field and the variant allele will be in the 4th field (0-based indexing).
<br/> To save the results while processing the file, you could store the counts for each substitution in a dictionary, or even a Defaultdict if you know how to use them.
</details>

***

### Exercise 8

**Context**

We now have a basic implementation of our entire workflow. We have seen how to run Snakemake to generate a given target, and in this case we would run `snakemake <output_of_substitution_count_rule>`. We would like to be able to automatically generate the final output when calling `snakemake` without arguments.

**Task**

Implement a special rule so that the final output is generated by default when running `snakemake` without specifying a target.

**Hints**

<details>
  <summary>Special rules</summary>
  <br/>Remember how the default target is selected if not specified in command line (see the  <a href="https://github.com/RomainFeron/workshop-snakemake-sibdays2022/wiki/Executing-Workflows">Executing Workflows</a>  section). Also, keep in mind that a rule is not required to have an output!
</details>

<details>
  <summary>Structure of the special rule</summary>
  <br/>You can define a rule at the top of the Snakefile that will take as input the final output that you want to generate (from the last rule you wrote). This rule should not have any output or any shell command, only an input directive.
</details>

***

## Optional exercises

Because of the short format of this workshop, we will not have time to cover some more advanced but still important Snakemake concepts. The exercises below improve and expand the workflow implemented in the exercises series using some common advanced concepts, which are all explained in the wiki. If you finished all the exercises before the end of the workshop, or if you would like to keep practicing on your own later, we encourage you to go through these optional exercises and ask us questions if some point is not clear.

### Optional Exercise 1

**Context**

We have now implemented all the steps of our workflow. We would like to visualize the process with Snakemake's built-in workflow visualization feature.

**Task**

Visualize the entire workflow’s Directed Acyclic Graph.

**Details**

* Save the results as a PNG or SVG picture.
* Check what jobs are actually executed by the workflow with a dry run. How does this affect the DAG?

**Relevant Wiki section**

[Executing workflows](Executing-Workflows)

**Hint**

<details>
  <summary>Command</summary>
  <br/> Command: snakemake --cores 1 --dag | dot -Tpng > dag.png
</details>

<details>
  <summary>Jobs</summary>
  <br/> If you already computed all the outputs of the workflow, steps in the DAG will have dotted lines. This means that the associated jobs will not be run.
  <br/> To visualize the DAG before running the workflow, add --forceall to the snakemake command to force the execution of all jobs.
</details>

***

### Optional Exercise 2

**Context**

When working with real data, the reads alignment process is computationally expensive; fortunately, it can be parallelized very efficiently. We would like to make use of this property by parallelizing the alignment step in our workflow.

**Task**

Add a `threads` directive to the alignment rule and test its effect.

**Details**

* The number of threads is given to *bwa mem* with the parameter `-t`
* Specify a default value of `1` for the number of threads
* If you are running Snakemake locally, test the effect of the number of threads on the job's runtime.

**Relevant Wiki section**

[Threads, log, and benchmark](https://github.com/RomainFeron/workshop-snakemake-sibdays2022/wiki/Advanced-directives:-threads,-log,-and-benchmark)

**Hint**

<details>
  <summary>Threads</summary>
  <br/> Remember that you need to add threads to the snakemake rule but also to the actual bwa command! Just increasing the number of threads in Snakemake will not magically run bwa with multiple threads. You will also need to provide additional cores to snakemake in the snakemake command.
</details>

***

### Optional Exercise 3

**Context**

Several rules from our workflow use parameters. We would like to make our workflow easily customizable by defining these parameters in a config file.

**Task**

Add a config file to specify parameter values for the workflow, and use it in the workflow's definition.

**Details**

* Try to identify the parameters that can be defined in the config file; there are at least three that are listed in the hint below
* Modify the rules to make use of the config file
* Remember that the content of the config file is stored in a dictionary named `config`

**Relevant Wiki section**

[Config files](Config-files)

**Hints**

<details>
  <summary>Parameters to implement</summary>
  <br/> - Assembly file path
  <br/> - Number of threads for BWA mem
  <br/> - Prior mutation rate for bcftools call
</details>

***

### Optional Exercise 4

**Context**

Currently, the logs of each tool used in the workflow are output to the terminal among Snakemake's own logs. We would like to gather each tool's logs and save them to a file for easier checking and potential debugging.

**Task**

* Add a log directive to the bwa mem, samtools sort, and bcftools rules.
* Remember how stdout and stderr are handled in pipes

**Relevant Wiki section**

[Threads, log, and benchmark](https://github.com/RomainFeron/workshop-snakemake-sibdays2022/wiki/Advanced-directives:-threads,-log,-and-benchmark)

***

### Optional Exercise 5

**Context**

At the moment, samples are defined in a list at the top of the Snakefile (implemented in the first question). To further improve our workflow's usability, we would like to define samples in the config file, so they can easily be added, removed, or modified by the user.

**Task**

Implement a parameter in the config file to specify samples and associated read files.

**Details**

* Add samples as named parameters in the config file; think about how to specify the path to read files
* Modify the variant calling rule to use sample names from the config file (remember how named parameters are stored in the config dictionary)
* Modify the alignment rule to get the path to the reads file for a sample from the config file

**Relevant Wiki sections**

[Config files](Config-files), [Input functions](Functions-as-input-and-output-for-rules), [Wildcards](Wildcards)

**Hints**

<details>
  <summary>Implementing samples in the config file</summary>
  <br/>There are several ways we could implement this parameter. Here, we recommend adding samples as named parameters with the path to the reads file as value: "{sample}: {path/to/reads/file.fastq}"
</details>

<details>
  <summary>Accessing sample names in the config dictionary</summary>
  <br/>Named parameters are parsed as a dictionary with parameter names as keys and parameter values as values. By default, in Python, a simple iteration on a dictionary returns the keys.
</details>

<details>
  <summary>Get reads file for a sample from the config file</summary>
  <br/>For this, you will have to use an input function which returns the path to the reads file from the sample name, which is contained in the value of the wildcard "sample"
</details>

***

### Optional Exercise 6

**Context**

To make our workflow reproducible, we will make use of the Conda integration feature of Snakemake, so that users do not need to manually manage software dependencies. **Note: the first execution of the workflow after adding Conda environments will take some time, because Conda will have to install all the software**.

**Task**

Update the workflow to make use of Conda environments. You can decide how to organize these environments (single environment for the entire workflow, one environment per rule, ...).

**Details**

* Create one or several conda environment files for your workflow (you can get some inspiration from the conda environment file `workshop.yaml`)
* The tools to include in the environment are `bwa` (version 0.7.17), `samtools` (version 1.15.1), `bcftools` (version 1.15.1), and Python (version 3.9.13)
* Add a conda directive to all rules that use these tools

**Relevant Wiki section**

[Automatic software deployment with Conda](Automatic-software-deployment-with-Conda)

***

### Optional Exercise 7

**Context**

Although our workflow does not implement many rules, we can break it down in modules so that maintaining and extending the workflow is easier in the future. 

**Task**

Break down the workflow in modules in a way that makes sense to you.

**Details**

* Think of the best way to group rules in modules
* Update the Snakefile to use your new modules

**Hints**

<details>
  <summary>Suggested organization</summary>
  <br/>You could group together rules related to alignment and handling of BAM files in one snakefile, and rules related to variant calling and post-processing in another snakefile.
</details>

**Relevant Wiki section**

[Modularization: snakefiles and modules](https://github.com/RomainFeron/workshop-snakemake-sibdays2022/wiki/Modularization:-snakefiles-and-modules)

***

### Optional Exercise 8

**Context**

After adding conda environments and breaking down rules into snakefiles, we now have all the files that will be in the final version of our workflow. It's a good time to organize the directory according to the official guidelines.

**Task**

Organize the workflow directory to follow the official guidelines.

**Details**

* Implement the proper directory structure
* Name and organize files according to the guidelines; add comments if you would like
* Remember that 'external' file paths (inputs, outputs, logs ...) are relative to the directory **from which the workflow is executed** (the base directory containing 'data', 'workflow', and 'config'), but 'internal' file paths (scripts, envs, snakefiles ...) are relative to the file **from which they are called** (*e.g.* 'rules/alignment.smk').

**Relevant Wiki section**

[Workflow organization: guidelines and good practices](https://github.com/RomainFeron/workshop-snakemake-sibdays2022/wiki/Workflow-organization:-guidelines-and-good-practices)

***

### Optional Exercise 9

**Context**

This is it, the workflow is now complete ! All that's left to do is to create an archive for redistribution.

**Task**

Create an archive of your workflow using Snakemake's built-in functionality

**Relevant Wiki section**

[Workflow organization: guidelines and good practices](https://github.com/RomainFeron/workshop-snakemake-sibdays2022/wiki/Workflow-organization:-guidelines-and-good-practices)

***

**If you followed the workshop to this point, you’ll have a good example of Snakemake workflow that you can use as reference to build your own workflows. Hopefully, you are now familiar with the proper practices to organize, implement, and run a solid Snakemake workflow. There are several additional advanced concepts, and we cannot cover them all. In the next section, we will present the ones we thought are the most important most users.**

**If you are seriously interested in using Snakemake in your own work, it is advised to read the entire documentation once to learn about all the features of Snakemake.**

**Finally, feel free to contact us with any questions about Snakemake. Although we are not official experts and we may not be able to answer your question, we have been using it for some time and we may save you a day or two of head scratching, just because we encountered the exact same problem as you and spent a day scratching our own head ;)**
