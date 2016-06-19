The RdtClient object implements methods for changing into remote directories, listing the artifacts in those directories, downloading from the artifacts.  We describe the methods here.

**Change remote path**

    rd.crp('/resources/scenes')

Note the initial slash.
Describe the directory notion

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

rd.listArtifacts(parameter,value, ...)

Parameter/Value pairs
'artifactId',string

'remotePath',string - if empty, the routine iterates over all remote paths and returns a cell array
'type', string
'sortField', logical,
'printID', logical
'version'
'pageSize'
 
**Read artifacts**

**Publish artifacts**

**Open Browser**

'whichURLorArtifact' - brings you to the artifact you request
'fancy' - Use the fancy browser facility on the site.  But we just take you to the site root, not a specific artifact

**credentialsDialog**

**disp**
Print object parameters to the command window

