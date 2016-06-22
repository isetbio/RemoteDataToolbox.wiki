There are tools to help you navigate the remote paths.

### List the remote paths

The listRemotePaths function lists just the paths that are inside of the current remote path.

```
rd = RdtClient('isetbio');
rd.crp('/resources/scenes');
rd.listRemotePaths('print',true);
```

If you want the whole set of remote paths in the repository, not just within the subpath, you can use the 'all' parameter.

    rd.listRemotePaths('print',true,'all',true);

### List the artifacts in all the subdirectories of the current remote path

```
rd = RdtClient('isetbio');
rd.crp('/resources/scenes/hyperspectral/stanford_database')
a = rd.listArtifacts('print',true);
fprintf('A total of %d artifacts were found\n',length(a));
```
