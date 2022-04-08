We are not root users at Pod so it's easier for us to run scripts within containers there. ***This page assumes you've already made a Docker container with ldmx-sw and have a Pod computing account.***
## Make a Singularity image file to use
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

## Practice Tutorial for Pod Workflow!
Relevant files will be in the tutorial folder.
1) Install v3.0.0 of ldmx-sw and make a Docker image.
2) Connect to Pod and make a `.sif` with that Docker image.
3) Produce a small trigger-skimmed v13 pn sample using the config file in `TutorialFiles`.
``` 
singularity run --no-home <filepath_to_your_sif_here> . v3_v13_tskim_pn_config.py
```
4) Flatten the output tree to save only the BDT variables using treeMaker.py in `pyEcalVeto`. 
**WIP** need to run the workflow on pod
5) Run the v3 Gabrielle BDT on the output file using the pkl file in `TutorialFiles`.
**WIP** need to run the workflow on pod
6) **WIP** Produce a plot of the BDT discriminator value using the plotting script in `TutorialFiles`.