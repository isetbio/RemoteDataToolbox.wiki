In which our heros insert code examples for reading and displaying ISETBIO data from the Maven repository.

```
% Create the client
rd = RdtClient('isetbio');

% Change to the remote path
rd.crp('/resources/scenes/hyperspectral/stanford_database/fruit');

% List all the artifacts
a = rd.listArtifacts('type','mat');

%% Read the first artifact
sData = rd.readArtifact(a(1));
scene = sceneFromBasis(sData);

% Visualize the scene
ieAddObject(scene); sceneWindow;

```

If you know the artifactId you want, you can download it specifically, but you must still be in the proper remote path.  If you are not in the remote path, the software will throw an error.

```
% We know the artifactId, so no listing and selecting
sData = rd.readArtifact('FreshFruit_Cx','type','mat');
scene = sceneFromBasis(sData);
ieAddObject(scene); sceneWindow;
```
