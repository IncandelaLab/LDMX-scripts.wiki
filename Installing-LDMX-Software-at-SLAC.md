This is a tutorial that will walk you through setting up your workspace at SLAC.

## Installing ldmx-sw

1) Start by logging in to a CentOS machine at SLAC and navigating to your user directory. You'll need to enable the developer's toolset every time you log in.
```
ssh -XY <USER>@centos7.slac.stanford.edu
<ENTER PASSWORD>
scl enable devtoolset-8 bash
cd /nfs/slac/g/ldmx/users/<USER>
```

2) Make a directory to host your workspace and clone the LDMX-Software repository. Don't forget the ```--recursive``` tag! For this tutorial, we'll be installing v3.0.0 which is the most stable version of the software for which we have plenty of samples. In principle though, you can install any version of the software with the ```-b``` tag.
```
mkdir ldmx-sw-v3.0.0
cd ldmx-sw-v3.0.0
git clone --recursive https://github.com/LDMX-Software/ldmx-sw.git -b v3.0.0
```

3) Set up the environment by sourcing the setup script. You'll need to re-run this command every time you open up a new terminal.
```
source ldmx-sw/scripts/ldmx-env.sh
```

4) Make a build directory and configure the build.
```
cd ldmx-sw
mkdir build
cd build
ldmx cmake ..
```

5) Build and install ldmx-sw. Don't be surprised if you see a few warnings. As long as no fatal errors occur, everything should be installed correctly.
```
ldmx make install
```

## Installing LDMX-scripts and Dependencies

1) Start by ```pip``` installing ```numpy```, ```matplotlib```, and ```xgboost``` to your user directory.

2) Clone the LDMX-scripts repository. You may be asked to enter your GitHub username and password.
```
cd /nfs/slac/g/ldmx/users/<USER>/ldmx-sw-v3.0.0
git clone https://github.com/IncandelaLab/LDMX-scripts.git
```
