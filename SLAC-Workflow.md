In the past, much of our analysis was done either through direct changes to the software or through the kickstart repository `ldmx-analysis`. Frequent software changes made this workflow untenable, so a Python-based analysis framework emerged within our group in the interest of being immune to chaotic development periods. This part of the tutorial will walk you through analyzing a collection of ROOT files using `pyEcalVeto`.

**NOTE**: There are plans to refactor the code for `pyEcalVeto` in the interest of being more user-friendly and enhancing code readability. This section will be updated appropriately once this is done.

## Processing ROOT Files Interactively

1) The ROOT files for this tutorial are provided under `inputs` in the `TutorialFiles` folder. Start by navigating to the directory containing `pyEcalVeto` and examine `treeMaker.py`. This is the script that we'll be using to analyze the files.
```
cd /nfs/slac/g/ldmx/users/<USER>/ldmx-sw-v3.0.0/LDMX-scripts/pyEcalVeto
ldmx python3 $PWD/treeMaker.py --help
```

