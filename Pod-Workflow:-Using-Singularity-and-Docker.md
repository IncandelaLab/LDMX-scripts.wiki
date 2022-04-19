We are not root users at Pod so it's easier for us to run scripts within containers there. ***This page assumes you've already made a Docker container with ldmx-sw and have a Pod computing account.***
## Make a Singularity Image File
1) SSH onto Pod and load Singularity
```
ssh <Pod_username>@pod-login1.cnsi.ucsb.edu
#after putting in your password and connecting
module load singularity
```
You will need to load Singularity every time you connect to Pod. You also need to be connected to UCSB's campus network to SSH to Pod so VPN in if you're off-campus.  

2) Make a Singularity image file from your Docker image.
```
export LDMX_PRODUCTION_IMG=$(pwd -P)/<some_descriptive_name>.sif
singularity build ${LDMX_PRODUCTION_IMG} docker://<docker-user-name>/<docker-repo-name>:<tag-name>
```
You only need to do this the first time you want to use that Docker image. The `.sif` file will be saved so you can point to it and use it again by setting `LDMX_PRODUCTION_IMG` to its location. You can also skip using the `LDMX_PRODUCION_IMG` variable but the group's batch submission scripts use it.

3) Run whatever scripts you like with your Singularity image!
```
singularity run --no-home /home/aminali/ldmx_dev_latest.sif .
```
You will need to preface any command with the above.

## Tutorial for Pod Workflow
Relevant files will be in the tutorial folder.
1) Install v3.0.0 of ldmx-sw and make a Docker image.
2) Connect to Pod and make a `.sif` with that Docker image.
3) Produce a small trigger-skimmed v13 pn sample using the config file in `TutorialFiles`. This should run for about 5 minutes and outputs `100k_pn_testprod.root` when done.
``` 
singularity run --no-home <filepath_to_your_sif_here> . v3_v13_tskim_pn_config.py
```
4) Flatten the output tree to save only the BDT variables using `gabrielle_treeMaker.py` in `TutorialFiles`. Note that the script uses `ROOTmanager.py` so you need that in your working directory as well. This should finish near instantly and outputs `100k_pn_flatout.root` when done.
```
singularity run --no-home <filepath_to_your_sif_here> . gabrielle_treeMaker.py -i <filepath_to_100k_pn_testprod.root_here> -o <filepath_to_output_directory> -g 100k_pn_flatout
```
5) Apply the v3 Gabrielle BDT on the output file using `gabrielle_bdtEval.py` and the pkl file in `TutorialFiles`. Note that the script uses `ROOTmanager.py` and `gabrielle_treeMaker.py` so you need both in your working directory as well. This should finish near instantly and outputs `100k_pn_flatout.root` when done.
```
singularity run --no-home <filepath_to_your_sif_here> . gabrielle_treeMaker.py -i <filepath_to_100k_pn_testprod.root_here> -o <filepath_to_output_directory> -g 100k_pn_flatout
```
6) **WIP** Produce a plot of the BDT discriminator value using the plotting script in `TutorialFiles`.