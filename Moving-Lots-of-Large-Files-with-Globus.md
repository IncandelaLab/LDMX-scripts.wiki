When moving files and the overall transfer size isn't too large (< 10gb or so), it's usually easiest to just use the `scp` command in a terminal. However, it's often useful for our group to store a version of the large SLAC production files here on our local cluster, Pod. This is a massive transfer of data and a perfect situation for Globus, an online research data management system.  
  
The overall instructions for accessing Pod, SLAC, and your own laptop follow the same pattern. If this is your first time using Globus and you need to connect to your own laptop or SLAC, there are additional setup instructions below. (CNSI also has a [set of instructions](https://csc.cnsi.ucsb.edu/docs/globus-v5-new) that include some pictures. They suggest using drag and drop and show the single panel version of the page. I don't really like this setup and find it easier to have the two panels to connect the two endpoints.)
## Moving Files on the Globus Site
1. Go to the Globus website -- https://app.globus.org -- and log in with the "Use your existing organizational login" option. Find UCSB, hit continue, and then log in with your usual UCSB credentials.
2. Click the "Collection" search bar and find the endpoint you want to move from. For Pod and SLAC, you will be asked to log in with your cluster credentials
> * Pod: `Pod Cluster`
> * SLAC: `slac#osg`
> * Laptop: *whatever you named your endpoint in setting it up, can also click "Your Collections" and select it there*
3. You should automatically be taken back to the File Manager menu with the collection selected. Navigate in the path box to the location of the files of interest. Click the checkbox on the left of all the files you want to move.
> * Pod: `/your_pod_username/rest/of/filepath`
> * SLAC: *defaults to `/~/` which is already your own directory*
> * Laptop: *depends on the structure of your files but hopefully you recognize where you start*
4. Click the "Collection" search bar on the other side and find the endpoint you want to move to. Select it and navigate to the location you want to put the files.
5. Double check all the correct files are selected and the correct destination is open. Click the "Start" button ***with the arrow facing the direction of file movement***. You should see a popup that indicating the transfer has started. You can see the transfer progress in the "Activity" tab on the left.

## Setting Up Your Laptop Endpoint
1. Install Globus Connect Personal by following the instructions for your operating system available [here](https://www.globus.org/globus-connect-personal).
2. That's it! From now on, you can move files via Globus to/from your local laptop's storage. Just make sure that you have the software running for the endpoint to be accessible on the Globus site.

## Getting Access to the slac#osg Collection
NOTE: This is not something everyone needs! There should be limited numbers of large files from SLAC being copied over and it's likely you already have files you can use on Pod.
1. Ask (one of) the computing coordinators for your account (include your username) to be given access. Currently (April 2023), the coordinators are Valentina and Lene Kristian.
2. That's it! From now on, you can move files via Globus to/from SLAC.