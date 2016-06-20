The RdtClient object implements methods for changing into remote directories, listing the artifacts in those directories, downloading from the artifacts.  We describe the methods here.

**Change remote path**

    rd.crp('/resources/scenes')

Note the initial slash.
Describe the directory notion

**Print remote path**
```
    rd.pwrp 
    ans =
      resources/scenes
```

**List remote paths** (seems to list them all, wherever the current path is)

    p = rd.listRemotePaths;
    p{1}
    ans = 
      resources/data/cones

**List artifacts**

The RemoteDataToolbox refers to files as 'artifacts' for reasons that pertain to the underlying software. Files with the same base file name are typically stored as part of the same database object. Thus, there might be a Matlab file (scene1.mat) and a jpg file in the same artifact that is an image of the scene (scene1.jpg).  Furthermore, there might be several versions of scene1 ('version' is a string).

We request a list of the artifacts in the current remote path using `rd.listArtifacts(parameter,value, ...)`.

```
rd.crp('/resources/scenes/hyperspectral/stanford_database/fruit');
a = rd.listArtifacts('printID',true);
   Artifact ID		  Name
	#1:		FreshFruit_Cx
	#2:		FreshFruit_Cx
	#3:		FruitMCC_Cx
	#4:		FruitMCC_Cx
	#5:		FruitScene1FruitVNIR_Cx
	#6:		FruitScene1FruitVNIR_Cx
	#7:		FruitScene1MCCVNIR_Cx
	#8:		FruitScene1MCCVNIR_Cx
	#9:		FruitScene1VNIR_Cx
	#10:		FruitScene1VNIR_Cx
	#11:		FruitScene2ChartsVNIR_Cx
	#12:		FruitScene2ChartsVNIR_Cx
	#13:		FruitScene2FruitVNIR_Cx
	#14:		FruitScene2FruitVNIR_Cx
	#15:		RottenFruit_Cx
	#16:		RottenFruit_Cx
```

Parameter/Value pairs
'artifactId',string - This is the base name of the file, and it will return all file types.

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

