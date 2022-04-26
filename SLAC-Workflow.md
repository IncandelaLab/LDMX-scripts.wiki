In the past, our analysis was done either through direct changes to the software or through the kickstart repository `ldmx-analysis`. Frequent software changes made this workflow untenable, so a Python-based analysis framework emerged within our group in the interest of being immune to chaotic development periods. This part of the tutorial will walk you through analyzing a collection of ROOT files using `pyEcalVeto`.

**NOTE**: There are plans to refactor the code for `pyEcalVeto` in the interest of being more user-friendly and enhancing code readability. This section will be updated once this is done.

## Processing ROOT Files Interactively

1) The ROOT files for this tutorial are provided under `inputs` in the `TutorialFiles` folder. Start by navigating to the directory containing `pyEcalVeto` and examining `treeMaker.py`. This is the script that we'll use to analyze the files.
```
cd /nfs/slac/g/ldmx/users/<USER>/ldmx-sw-v3.0.0/LDMX-scripts/pyEcalVeto
ldmx python3 $PWD/treeMaker.py --help
```
The last command above should bring up the following:
```
usage: treeMaker.py [-h] [--batch] [--sep] [-i INFILES [INFILES ...]]
                    [--indirs INDIRS [INDIRS ...]]
                    [-g GROUP_LABELS [GROUP_LABELS ...]] [-o OUT [OUT ...]]
                    [--notlist] [-s STARTEVENT] [-m MAXEVENTS]

optional arguments:
  -h, --help            show this help message and exit
  --batch               Run in batch mode [Default: False]
  --sep                 separate events into different files [Default: False]
  -i INFILES [INFILES ...]
                        input file(s)
  --indirs INDIRS [INDIRS ...]
                        Director(y/ies) of input files
  -g GROUP_LABELS [GROUP_LABELS ...], -groupls GROUP_LABELS [GROUP_LABELS ...]
                        Human readable sample labels e.g. for legends
  -o OUT [OUT ...], --out OUT [OUT ...]
                        output files or director(y/ies) of output files
  --notlist             return things without lists (to make things neater for
                        1 sample runs
  -s STARTEVENT, --start STARTEVENT
                        event to start at
  -m MAXEVENTS, --max MAXEVENTS
                        max events to run over for EACH group
```
Let's parse through this. `--batch` tells the script whether or not to submit the analysis as a batch job. This is useful for when we have a large number of files to run over. `--sep` tells the script whether or not to separate events by fiducial category. `-i` and `--indirs` are for specifying inputs either as a list of files or as a list of directories containing files to run over. `-g` is for specifying the names that we want to assign to each file group. `-o` is for specifying outputs, again either as a list of files or as a list of directories. `--notlist` just streamlines the code structure under the hood, so we don't need to worry about it much. `-s` is for specifying which event to start at and `-m` is for specifying how many events to run over for each file group.

2) 