In using the Pod workflow, many of your edits and changes begin locally and it's a good idea to test that everything is running before you push a Docker image. There also may be occasions where it is easier to run a script on your own computer, as we have less control over the dependencies installed at SLAC and Pod. **The environment script requires that you're using a bash shell.**  
*Included here are instructions for installing ldmx-analysis. You almost certainly do not need to do this section as the group has made our own python-based analysis scripts.*

## Install Software Locally Using Docker
1) Install Docker if you do not have it already -- https://docs.docker.com/get-docker/  -- and make a Docker account.
2) Install the version of ldmx-sw that you need (change the GitHub branch/tag).
```
git clone -b <insert branch name here> --recursive https://github.com/LDMX-Software/ldmx-sw.git
source ldmx-sw/scripts/ldmx-env.sh
ldmx pull [dev/pro/local] <insert tag name here>      #optional, changes container used to install ldmx-sw
cd ldmx-sw; mkdir build; cd build;
ldmx cmake ..
ldmx make install
```
If you are trying to change the container used to install ldmx-sw and you get an error with the `ldmx pull` line, look into the `ldmx-env.sh` file. It's possible the syntax has just changed a bit.

You can find more details in the **official tutorial from LDMX document**: https://ldmx-software.github.io/Building-ldmx-sw.html

*OPTIONAL/OBSOLETE: Install the version of ldmx-analysis that works with the version of ldmx-sw you have*
```
git clone https://github.com/LDMX-Software/ldmx-analysis.git
git reset --hard <insert_commit_hash_number_here> ***optional***
git checkout <insert branch name here> ***optional***
cd ldmx-analysis; git submodule update —init —recursive [added the submodule update to handle “could not find load file: BuildMacros”]
mkdir build; cd build
ldmx cmake ..
ldmx make install
```
3) Make any changes you need to ldmx-sw. Changes should be tested by rebuilding ldmx-sw.
```
#in the ldmx-sw/build/ directory
ldmx cmake ..
ldmx make install
```

## Setup a New Terminal Window
Most of the workflow is the same as Pod or SLAC but there are a few key things to remember.
1) You have Docker installed and running.
2) You have sourced the `ldmx-env.sh` script in your terminal already. Every time you open a new terminal, you must do this step again.
3) You have the correct image pulled.  
If you've built your own image locally and want to use it, you can change the environment variable `LDMX_DOCKER_TAG` to `<docker_user_name>/<docker_repo_name>:<tag_name>` to use it.  
4) You preface your commands with `ldmx` to run them inside the container.  

Here is a typical sequence of commands to get yourself ready to run things in a new terminal window.

```
cd <directory_with_ldmx-sw>
source ldmx-sw/scripts/ldmx-env.sh
ldmx config                                           #optional, good practice to know what container you'll use
ldmx pull [dev/pro/local] <insert tag name here>      #optional, changes container you'll use
export LDMX_DOCKER_TAG="<docker_user_name>/<docker_repo_name>:<tag_name>"      #optional, changes to non-ldmx container
```
If you're getting errors trying to use `ldmx config` or `ldmx pull` commands, look into the `ldmx-env.sh` file. It's possible the syntax has just changed a bit.

## Tutorial for Local Workflow
All relevant files will be in `TutorialFiles`. Some of these files are modified versions of `pyEcalVeto` scripts.
1) Install v3.0.0 of ldmx-sw.
3) Produce a small trigger-skimmed v13 pn sample using the config file. This should run for about 5 minutes and outputs `100k_pn_testprod.root` when done.
``` 
ldmx fire v3_v13_tskim_pn_config.py
```
4) Flatten the output tree to save only the BDT variables using `gabrielle_treeMaker.py`. Note that the script uses `ROOTmanager.py` so you need that in your working directory as well. This should finish near instantly and outputs `100k_pn_flatout.root` when done.
```
ldmx python3 gabrielle_treeMaker.py -i <filepath_to_100k_pn_testprod.root_here> -o <filepath_to_output_directory> -g 100k_pn_flatout
```
5) Apply the v3 Gabrielle BDT on the output file using `gabrielle_bdtEval.py` and the BDT file `gabrielle_train_out_v3_weights.pkl`. Note that the script uses `ROOTmanager.py` and `gabrielle_treeMaker.py` so you need both in your working directory as well. This should finish near instantly and outputs `100k_pn_evalout.root` when done.
```
ldmx python3 gabrielle_bdtEval.py -i <filepath_to_100k_pn_flatout.root_here> -o <filepath_to_output_directory> -g 100k_pn_evalout
```
6) Look at the output trees (`100k_pn_testprod.root` and `100k_pn_evalout.root`) using a ROOT TBrowser.
```
ldmx root
new TBrowser
```