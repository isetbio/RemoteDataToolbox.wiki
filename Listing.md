List all the artifacts in the current remote path and its subdirectories.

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