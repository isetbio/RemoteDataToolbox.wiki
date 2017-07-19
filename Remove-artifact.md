
The RdtClient method removeArtifacts is used to delete artifacts from the remote server.

A simple script that uploads an artifact and deletes it is in examples/t_rdtRemove.m.
```
%login
rdt = RdtClient('isetbio');
rdt.credentialsDialog;

%% List the artifacts 
rdt.crp('/resources/data/cmosaics')
rdt.listArtifacts('print',true);

%% Create and publish the deleteme.jpg file
data = rand(32,32,3); imwrite(data,'deleteme.jpg'); thisFile = fullfile(pwd,'deleteme.jpg');
rdt.publishArtifact(thisFile);
delete(thisFile);

% Show that deleteme is published
a = rdt.listArtifacts('print',true);

%% Remove the deleteme artifact
% Find the artifactId named deleteme 
[~,idx] = ismember('deleteme',{a(:).artifactId});
rdt.removeArtifacts(a(idx));

% Show the artifacts 
rdt.listArtifacts('print',true);
```


