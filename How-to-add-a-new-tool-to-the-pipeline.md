# How to add a new tool to the pipeline

Integration of a new tool demands several adaptions:

* Defining **processes** to run the tool
* Adding needed parameter values to the **params.config.in** file
* Adding resource requirements to the **nextflow.config** file
* Integrate the processes to the workflow in **main.nf**
* Adapt the **combine_ost_scores.py**, **get tool_scores.py**, and **combine_all_scores.py** scripts to integrate the scores from the new tool to the summary files. 


***


## Create a module and define processes

The simplest approach to define new processes is to copy the structure of a module/process from a tool that has similar input or similar functionality as the new tool. 
For detailed information about how to define processes check out the nextflow documentation (https://www.nextflow.io/docs/latest/process.html).

- This workflow uses double-quoted script blocks, where $ signs are interpreted as Nextflow variables. To access a bash variable the $ sign must be escaped (\\$).

- If a process uses a script (python, perl, R, ...) place it in PickyBinder/bin/, then it can be called in the script block just with it's name.

- ```publishDir``` can be used to define if, where, and which output files should be published. 

- Use ```conda``` or ```container``` to use a conda env or a Singularity image respectively to run the process. For singularity containers add ```containerOptions``` to mount directories which need to be accessed (I/O) to run the process.

## params.config.in
	
- add parameters for locations of container/conda/tool dependencies
- add the tool name to `tools` list (if it should be run as a default tool)
- add cluster options for the new tool (check also nextflow.config)


## nextflow.config

- add resource definitions for the new processes to run with SLURM (check also params.config.in)


## main.nf

- define Channels, if additional input is needed (cf. DiffDock)
- add the new defined processes to the **include module** section
- add tool name to **define box parameters** section in the workflow, if a docking box is needed for the new tool
- add the docking process to the workflow: 
	* create the input channel as defined in the process input section
	* do the docking
	* create a channel with the files/values needed to extract the score given by the tool
- add an ost_scoring process for the new tool to the **include module** section
- do ost scoring for the tool in the ost scoring section of the workflow
- add the pocket centers if needed, to the ost score summary files (cf. vina/smina/gnina or tankbind)
- add the channel with the ost_score_summaries to the ost_score_summary task in the "create ligand score summary file" section
- add the channel with the tool_scores to the combine_all_scores task in the "combine tool scores with ost scores summary file" section

## combine_ost_scores.py
- add the new tool to the combine_scores function and define the name for the out_file


## get tool_scores.py
- add a function to extract the tool scores


## combine_all_scores.py
- add a section for the new tool to add the scores of the tool to the all_scores dataframe
