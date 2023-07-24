# How to add a new tool to the pipeline

Integration of a new tool demands several adaptions:

* Defining **processes** to run the tool
* Adding needed parameter values to the **params.config.in** file
* Adding resource requirements to the **nextflow.config** file
* Integrate the processes to the workflow in **main.nf**
* Adapt the **combine_ost_scores.py**, **get tool_scores.py**, and **combine_all_scores.py** scripts to integrate the scores from the new tool to the summary files. 


***


## Create a module and define processes

TBD

## params.config.in
	
- add container/conda/tool locations 
- add tool name to `tools` list (if wanted to run as a default tool)
- add cluster options for new tool (check also nextflow.config)


## nextflow.config

- add resource definitions for the new processes to run with SLURM (check also params.config.in)


## main.nf

- define Channels, if additional input is needed (cf. DiffDock)
- add the new defined processes to the **include module** section
- add tool name to **define box parameters** section in the workflow, if a docking box is needed for the new tool
- add the docking process to the workflow: 
	* create the input channel as defined in the process input section
	* do the docking
	* 
- add an ost_scoring process for the new tool to the **include module** section
- add ost scoring for the tool in the workflow
- add the pocket centers if needed, to the ost score summaries 
- add the tool scores 

## combine_ost_scores.py
- add tool to a section or add an additional one if needed (check combine_scores & out_file name)


## get tool_scores.py
- add a function to get the tool scores


## combine_all_scores.py
- 