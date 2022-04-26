In the past, our analysis was done either through direct changes to the software or through the kickstart repository `ldmx-analysis`. Frequent software changes made this workflow untenable, so a Python-based analysis framework emerged within our group to hopefully be more immune to chaotic development periods. This part of the tutorial will walk you through analyzing a collection of ROOT files using `pyEcalVeto`.

**NOTE**: There are plans to refactor the Python code in the interest of being more user-friendly and enhancing readability. This section will be updated once this is done.

## Processing ROOT Files Interactively

1) The ROOT files for this tutorial are provided under `inputs` in the `TutorialFiles` folder. Start by navigating to the directory containing `pyEcalVeto` and examining `treeMaker.py`. This is the script that we'll use to analyze the files.
> ```
> cd /nfs/slac/g/ldmx/users/<USER>/ldmx-sw-v3.0.0/LDMX-scripts/pyEcalVeto
> ldmx python3 $PWD/treeMaker.py --help
> ```
> The last command above should bring up some useful information on how to use the script. You can read more about what each argument does in the README. Let's also make a directory to hold whatever gets output by `treeMaker.py`.
```
mkdir outputs
```

2) 
```
ldmx python3 $PWD/treeMaker.py --indirs $PWD/inputs/0.001 $PWD/inputs/0.01 $PWD/inputs/0.1 $PWD/inputs/1.0 $PWD/inputs/bkg -g 0.001 0.01 0.1 1.0 bkg -o $PWD/outputs $PWD/outputs $PWD/outputs $PWD/outputs $PWD/outputs -m 1000
```