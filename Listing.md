There are tools to help you navigate the remote paths.

### List the remote paths

The listRemotePaths function lists just the paths that are inside of the current remote path.

```
rd = RdtClient('isetbio');
rd.crp('/resources/scenes/hyperspectral/stanford_database')
rd.listRemotePaths('print',true);
```

If you want the whole set of remote paths in the repository, not just within the subpath, you can use the 'all' parameter.

    rd.listRemotePaths('print',true),'all',true);


### List the artifacts in all the subdirectories of the current remote path

```
rd = RdtClient('isetbio');
rd.crp('/resources/scenes/hyperspectral/stanford_database')
a = rd.listArtifacts;
fprintf('A total of %d artifacts were found\n',length(a));
```
```
% List artifacts under a remote path.
            %   artifacts = obj.listArtifacts() % remotePath = pwrp()
            %   artifacts = obj.listArtifacts('remotePath', remotePath)
            %   artifacts = obj.listArtifacts('sortField', field); % default is sort by artifactId
            %   artifacts = obj.listArtifacts('printID',true);
            %
            %   This function calls rdtListArtifacts
            %
            % Example
            %   a = obj.listArtifacts('printID',true,'type','mat');
            %
```