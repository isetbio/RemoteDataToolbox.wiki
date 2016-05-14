The RdtClient object implements methods for changing into remote directories, listing the artifacts in those directories, downloading from the artifacts.  We describe the methods here.

**Change remote path**

    rd.crp('/resources/scenes')

**Print remote path**

    rd.pwrp <br>
    ans = <br>
      resources/scenes

**List remote paths** (seems to list them all, wherever the current path is)

    p = rd.listRemotePaths; <br>
    p\{1\} <br>
    ans = <br>
      resources/data/cones

**List artifacts**

**Read artifacts**

**Publish artifacts**

**Open Browser**

**Print**

#### Credentials

