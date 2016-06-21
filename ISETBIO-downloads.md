This code block shows how to download an ISETBIO scene.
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

If you would like to download a jpg image, you can do this

```
rd.crp('/resources/scenes/hyperspectral/stanford_database/fruit');
rgb = rd.readArtifact('FreshFruit_Cx','type','jpg');
imshow(rgb);
```

If you know the artifactId name, you can download it specifically. But you must still be in the proper remote path. 

```
% We know the artifactId, so no listing and selecting
rd.crp('/resources/scenes/hyperspectral/stanford_database/fruit');
sData = rd.readArtifact('FreshFruit_Cx','type','mat');
scene = sceneFromBasis(sData);
ieAddObject(scene); sceneWindow;
```

Sometimes, you want a remote file written locally.  In that case, you can specify the destination of the remote file.

```
rd.crp('/resources/scenes/hyperspectral/stanford_database/fruit');
rd.readArtifact('FreshFruit_Cx','type','jpg','destinationFolder',pwd);
rgb = imread('FreshFruit_Cx.jpg');
vcNewGraphWin; imshow(rgb);
```
