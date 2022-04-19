This is a tutorial that will walk you through setting up your workspace at SLAC.

## Installing ldmx-sw

1) Start by logging in to a CentOS machine at SLAC and navigating to your user directory. You will need to enable the developer's toolset every time you log in.
```
ssh -XY <USER>@centos7.slac.stanford.edu
<ENTER PASSWORD>
scl enable devtoolset-8 bash
cd /nfs/slac/g/ldmx/users/<USER>
```