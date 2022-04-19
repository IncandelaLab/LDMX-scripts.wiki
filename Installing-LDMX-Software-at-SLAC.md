This is a tutorial that will walk you through setting up your workspace at SLAC.

## Installing ldmx-sw

1) Start by logging in to a CentOS machine at SLAC and navigating to your user directory. You will need to enable the developer's toolset every time you log in.
```
ssh -XY <USER>@centos7.slac.stanford.edu
<ENTER PASSWORD>
scl enable devtoolset-8 bash
cd /nfs/slac/g/ldmx/users/<USER>
```

2) Make a directory to host your workspace and clone the LDMX-Software repository with ```git clone```. Do not forget the ```--recursive``` tag!
```
mkdir ldmx-sw-tutorial
git clone --recursive https://github.com/LDMX-Software/ldmx-sw.git -b v3.0.0
```