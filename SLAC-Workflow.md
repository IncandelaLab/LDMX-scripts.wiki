In the past, our analysis was done either through direct changes to the software or through the kickstart repository `ldmx-analysis`. Frequent software changes made this workflow untenable, so a Python-based analysis framework emerged within our group to hopefully be more immune to chaotic development periods. This part of the tutorial will walk you through analyzing a collection of ROOT files using `pyEcalVeto`.

**NOTE**: There are plans to refactor the Python code in the interest of being more user-friendly and enhancing readability. This page will be updated once this is done.

## Processing ROOT Files Interactively
1) The ROOT files for this tutorial are provided under `inputs` in the `TutorialFiles` folder. Start by navigating to `pyEcalVeto` and examining `treeMaker.py`. This script processes each event and calculates a whole slew of kinematic variables, some of which we feed to a machine learning algorithm called a boosted decision tree (BDT). For now, we'll just use this script to analyze the files we've been given. Let's also make a directory to hold whatever gets output later.
```
cd /nfs/slac/g/ldmx/users/<USER>/ldmx-sw-v3.0.0/LDMX-scripts/pyEcalVeto
ldmx python3 treeMaker.py --help
mkdir outputs
```
The second command should have brought up some useful information on how to use the script. A quick rundown: Specify your inputs either as a list of files with the `-i` flag or as a list of directories with the `--indirs` flag, label each group of files with the `-g` flag, specify your outputs with the `-o` flag, and tell the script how many events to process for each file group with the `-m` flag. You can read more about what each argument does in the readme. 

2) Now we'll have the analysis script run over each file and output the results from the first 500 events of each file. We'll also label each output file by its process. The following command does all of this.
```
ldmx python3 treeMaker.py -i $PWD/../TutorialFiles/inputs/0.001_input.root $PWD/../TutorialFiles/inputs/0.01_input.root $PWD/../TutorialFiles/inputs/0.1_input.root $PWD/../TutorialFiles/inputs/1.0_input.root -g 0.001 0.01 0.1 1.0 -o $PWD/outputs $PWD/outputs $PWD/outputs $PWD/outputs -m 500
```
Once the script finishes processing the files, you can go ahead and delete the newly created scratch directory. Sometimes it isn't able to do this on its own, but this will hopefully be fixed in the future.

3) Navigate to the output directory and open up the 0.001 GeV signal file in ROOT. Let's examine the number of reconstructed hits read out from the detector.
```
cd outputs
root 0.001_unsorted.root
new TBrowser()
```
Browse through the file and select the `nReadoutHits` leaf under the `EcalVeto` branch. It should be the first leaf. If all goes as expected, you should see the following histogram.

![](https://github.com/IncandelaLab/LDMX-scripts/blob/master/TutorialFiles/images/nReadoutHits_hist.png)

## Submitting Batch Jobs

1) Oftentimes you'll need to run over a large number of files. This is where batch submission comes into play. You can just submit the command as a batch job and let another machine do all the calculations while you work on something else! Start by setting `LSB_JOB_REPORT_MAIL=Y` to receive email updates about the job's progress. You'll need to set this variable every time you open up a new terminal if you want to receive updates.
2) Navigate to your workspace and submit a batch job. This is done through the `bsub` command. You can set which queue to submit the job to with the `-q` flag (Available options are `short`, `medium`, and `long`), specify how long the job is expected to run in minutes with the `-W` flag, and set how many cores you want to use with the `-n` flag. Let's have the analysis script run over each file as before, and we'll process all of the events this time. We'll tell `treeMaker.py` that this is a batch job with the `--batch` flag, and we'll submit the job to the `short` queue with an expected run time of 10 minutes using just a single core.
```
cd /nfs/slac/g/ldmx/users/<USER>/ldmx-sw-v3.0.0
bsub -q short -W 10 -n 1 -R "select[centos7] span[hosts=1]" singularity run --home $PWD $PWD/ldmx_dev_latest.sif . python3 $PWD/LDMX-scripts/pyEcalVeto/treeMaker.py --batch -i $PWD/LDMX-scripts/TutorialFiles/inputs/0.001_input.root $PWD/LDMX-scripts/TutorialFiles/inputs/0.01_input.root $PWD/LDMX-scripts/TutorialFiles/inputs/0.1_input.root $PWD/LDMX-scripts/TutorialFiles/inputs/1.0_input.root -g 0.001 0.01 0.1 1.0 -o $PWD/LDMX-scripts/pyEcalVeto/outputs $PWD/LDMX-scripts/pyEcalVeto/outputs $PWD/LDMX-scripts/pyEcalVeto/outputs $PWD/LDMX-scripts/pyEcalVeto/outputs
```
It's crucial that you run this last command from the directory where your singularity image file (.sif) is located. If your image has a different name than the one shown here, make sure to point the command to the correct file. You'll also notice the judicious application of absolute file paths. This is good practice when working with the container, as it can be a little finicky about the locations of files at times.
