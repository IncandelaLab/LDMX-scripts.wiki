We are not root users at Pod so it's easier for us to run scripts within containers there. You only have to push a new Docker image or make a new .sif file when there are changes to the software. Othwerwise, you can run as many things as you like with the same .sif in your Pod directory.  ***This page assumes you've already installed ldmx-sw locally and have a Pod computing account.***

## Push Your Compiled Software as an Image to Docker Hub
NOTE: You should only do this if you've changed your installation of `ldmx-sw` in some way. If you do not need a customized installation of `ldmx-sw`, use one of the provided Docker images found [here](https://hub.docker.com/u/ldmx) to create a Singularity image file.
1) Navigate in your terminal window to where you've installed ldmx-sw and source the `ldmx-env.sh` script.
2) Make a `Dockerfile` in the directory containing ldmx-sw. The contents of the file should match below. Check that the `ARG DEV_TAG` is set to the tag you used to install ldmx-sw.
```
ARG DEV_TAG=latest
FROM ldmx/dev:${DEV_TAG}

# install ldmx-sw into the container at /usr/local
COPY . /code
RUN rm -rf /code/ldmx-sw/build &&\
    mkdir /code/ldmx-sw/build &&\
    ./home/ldmx.sh /code/ldmx-sw/build cmake -DCMAKE_INSTALL_PREFIX=/usr/local .. &&\
    ./home/ldmx.sh /code/ldmx-sw/build make install &&\
    rm -rf code

COPY ./ldmx-sw/scripts/docker_entrypoint.sh /home/docker_entrypoint.sh
RUN chmod 755 /home/docker_entrypoint.sh
ENTRYPOINT ["/home/docker_entrypoint.sh"]
```
3) Build and then push the Docker image to Docker Hub.
```
docker build . -t <docker_user_name>/<docker_repo_name>:<tag_name>
docker push <docker_user_name>/<docker_repo_name>:<tag_name>
```

## Make a Singularity Image File
1) SSH onto Pod and load Singularity
```
ssh <Pod_username>@pod-login1.cnsi.ucsb.edu
#after putting in your password and connecting
module load singularity
```
You will need to load Singularity every time you connect to Pod. You also need to be connected to UCSB's campus network to SSH to Pod so VPN in if you're off-campus.  

2) Make a Singularity image file from your (or the collaboration's) Docker image.
```
export LDMX_PRODUCTION_IMG=$(pwd -P)/<some_descriptive_name>.sif
singularity build ${LDMX_PRODUCTION_IMG} docker://<docker-user-name>/<docker-repo-name>:<tag-name>
```
The `ldmx/dev:<tag-name>` and `ldmx/pro:<tag-name>` Docker images are produced by the collaboration's software developers. If you do not need a customized installation of `ldmx-sw`, use one of the provided images found [here](https://hub.docker.com/u/ldmx). You only need to do this the first time you want to use that Docker image. The `.sif` file will be saved so you can point to it and use it again by setting `LDMX_PRODUCTION_IMG` to its location. You can also skip using the `LDMX_PRODUCION_IMG` variable but the group's batch submission scripts use it.

3) Run whatever scripts you like with your Singularity image!
```
singularity run --no-home <filepath_to_your_sif_here> .
```
You will need to preface any command with the above snippet INCLUDING THE PERIOD AT THE END. (Small and easy to miss but very much needed.)

## Submitting Batch Jobs
*work in progress section, forgot this may be relevant in the future* 😅

## Tutorial for Pod Workflow
All relevant files will be in `TutorialFiles`. Some of these files are modified versions of `pyEcalVeto` scripts.
1) Install v3.0.0 of ldmx-sw and make a Docker image.
2) Connect to Pod and make a `.sif` with that Docker image.
3) Produce a small trigger-skimmed v13 pn sample using the config file. This should run for about 5 minutes and outputs `100k_pn_testprod.root` when done.
``` 
singularity run --no-home <filepath_to_your_sif_here> . v3_v13_tskim_pn_config.py
```
4) Flatten the output tree to save only the BDT variables using `gabrielle_treeMaker.py`. Note that the script uses `ROOTmanager.py` so you need that in your working directory as well. This should finish near instantly and outputs `100k_pn_flatout.root` when done.
```
singularity run --no-home <filepath_to_your_sif_here> . python3 gabrielle_treeMaker.py -i <filepath_to_100k_pn_testprod.root_here> -o <filepath_to_output_directory> -g 100k_pn_flatout
```
5) Apply the v3 Gabrielle BDT on the output file using `gabrielle_bdtEval.py` and the pkl file. Note that the script uses `ROOTmanager.py` and `gabrielle_treeMaker.py` so you need both in your working directory as well. This should finish near instantly and outputs `100k_pn_evalout.root` when done.
```
singularity run --no-home <filepath_to_your_sif_here> . python3 gabrielle_bdtEval.py -i <filepath_to_100k_pn_flatout.root_here> -o <filepath_to_output_directory> -g 100k_pn_evalout
```