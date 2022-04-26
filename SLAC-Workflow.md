In the past, our analysis was done either through direct changes to the software or through the kickstart repository `ldmx-analysis`. Frequent software changes made this workflow untenable, so a Python-based analysis framework emerged within our group to hopefully be more immune to chaotic development periods. This part of the tutorial will walk you through analyzing a collection of ROOT files using `pyEcalVeto`.

**NOTE**: There are plans to refactor the Python code in the interest of being more user-friendly and enhancing readability. This section will be updated once this is done.

## Processing ROOT Files Interactively
1) The ROOT files for this tutorial are provided under `inputs` in the `TutorialFiles` folder. Start by navigating to the directory containing `pyEcalVeto` and examining `treeMaker.py`. This is the script that we'll use to analyze the files. Let's also make a directory to hold whatever gets output later.
```
cd /nfs/slac/g/ldmx/users/<USER>/ldmx-sw-v3.0.0/LDMX-scripts/pyEcalVeto
ldmx python3 $PWD/treeMaker.py --help
mkdir outputs
```
The second command above should have brought up some useful information on how to use the script. You can read more about what each argument does in the `pyEcalVeto` README.

2) Now we'll have the analysis script run over each file directory and output the results from the first 1000 events of each file group. We'll also label each file group by process. The following command does all of this.
```
ldmx python3 $PWD/treeMaker.py --indirs $PWD/../TutorialFiles/inputs/0.001 $PWD/../TutorialFiles/inputs/0.01 $PWD/../TutorialFiles/inputs/0.1 $PWD/../TutorialFiles/inputs/1.0 $PWD/../TutorialFiles/inputs/bkg -g 0.001 0.01 0.1 1.0 bkg -o $PWD/outputs $PWD/outputs $PWD/outputs $PWD/outputs $PWD/outputs -m 1000
```
Once the script finishes processing the files, you can go ahead and delete the newly created scratch directory manually. Sometimes it isn't able to do this on its own, but this will hopefully be fixed in the future.

3) Navigate to the output directory and open up the 0.001 GeV signal file in ROOT. Let's examine the number of reconstructed hits read out from the detector.
```
cd outputs
root 0.001_unsorted.root
new TBrowser()
```
Browse through the file and select the leaf "nReadoutHits" under the EcalVeto branch. It should be the first leaf. If all goes well, you should see the following histogram of values.

![](https://github.com/IncandelaLab/LDMX-scripts/blob/master/TutorialFiles/Images/nReadoutHits_ROOT.png)

## Submitting Batch Jobs
