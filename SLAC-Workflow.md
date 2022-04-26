In the past, much of our analysis was done either through direct changes to the software or through the kickstart repository `ldmx-analysis`. Frequent software changes made this workflow untenable, so a Python-based analysis framework emerged within our group in the interest of being immune to chaotic development periods. This tutorial will walk you through analyzing a collection of input files using `pyEcalVeto`.

**NOTE**: There are plans to refactor the code for `pyEcalVeto` in the interest of being more user-friendly and to enhance code readability. This section will be updated appropriately once this is done.

## Installing ldmx-sw

1) Start by logging in to a CentOS machine at SLAC and navigating to your user directory. You'll need to enable the developer's toolset every time you log in.
