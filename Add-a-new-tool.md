## Add a new tool to the pipeline

### create a module and define the needed processes

	- params.OUTPUT: use this to define the directory, where to store the output of all processes of the module
	
	- process definition:

		- publishDir: 

		-script: bash $ need to be escaped --> \$


### params.config.in
	
	- add container/conda/tool locations 
	- add tool name to tools list (if wanted for default tool)
	- add cluster options for new tool


### nextflow.config

	- add process options for slurm


### main.nf

	- define Channels, if additional input is needed (eg files from the tool)
	- add processes to the include module section
	- add tool name to define box parameters im a docking box is needed
	- add docking process: define input, do docking
	- add an ost_scoring process for the new tool to the "include the modules" section
	- ost scoring
	- add pocket centers if needed
	- add tool scores


### combine_ost_scores.py
	- add tool to a section or add an additional one if needed (check combine_scores & out_file name)


### get tool_scores.py
	- add a function to get the tool scores


### combine_all_scores.py
	- 