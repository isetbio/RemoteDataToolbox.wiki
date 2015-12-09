Here are some instructions you can use to obtain the Remote Data Toolbox and try it out.  There are some extra steps because the latest code lives in Git working branches, not the master branches.

You can:
 - Get the Remote Data Toolbox and run the included demos.
 - Get isetbio and the Unit Test Toolbox and run full validations with data access via Remote Data Toolbox (no Dropbox).

It's also possible to publish data from the Unit Test Toolbox, via the Remote Data Toolbox.  We can add those instructions later, once we iron out any wrinkles encountered so far.

## Get Remote Data Toolbox
The latest version of the Remote Data Toolbox lives in a branch called [bshApi2](https://github.com/isetbio/RemoteDataToolbox/tree/bshApi2).  You should clone (or pull) the Remote Data Toolbox with Git, then check out the `bshApi2` branch:

```
git clone https://github.com/isetbio/RemoteDataToolbox.git
cd RemoteDataToolbox
git checkout bshApi2
```

Then add the `RemoteDataToolbox` folder and sub-folders to your Matlab path.  This branch makes a lot of changes to the toolbox, so you should do this even if you already have Remote Data Toolbox.

## Run Remote Data Toolbox Included Demos
There are 4 example scripts you can read and run.  These live in the `RemoteDataToolbox/examples` folder.

`brainard-archiva/rdtExamplePublishData.m` shows how you can create some data locally, upload it to our <a href="http://52.32.77.154/#browse~demo-repository">demo repository</a>, and view the data in your web browser.  This example uses image data, so it's easy to view.

`brainard-archiva/rdtExampleReadData.m` follows the previous.  It shows how you can download data from our demo repository -- in this case the image you just created.

`brainard-archiva/rdtExampleQueryRepository.m` shows how you can use the Remote Data Toolbox to list and query artifacts that live in our demo repository.

`maven-central/rdtExampleMavenCentral.m` shows that Remote Data Toolbox can access other data repositories, not just our own server.  In this case it accesses a repository called "Maven Central" which stores lots of open-source Java stuff.

## Get isetbio and Unit Test Toolbox
We have versions of [isetbio](https://github.com/isetbio/isetbio/tree/rdtValidation) and the [Unit Tests Toolbox](https://github.com/isetbio/UnitTestToolbox/tree/rdtValidation) modified slightly to work with the Remote Data Toolbox.  These live in branches called `rdtValidation`.

You should clone (or pull) these repositories and check out the `rdtValidation` branch in each repository. 

For isetbio:
```
git clone https://github.com/isetbio/isetbio.git
cd isetbio
git checkout rdtValidation
```

For Unit Test Toolbox:
```
git clone https://github.com/isetbio/UnitTestToolbox.git
cd UnitTestToolbox
git checkout rdtValidation
```

Then add the `isetbio` and `UnitTestToolbox` folders and sub-folders to your Matlab path if you haven't already.

## Run isetbio Full Validation via Remote Data Toolbox
We now have isetbio "full" and "fast" validation data hosted in our own <a href="http://52.32.77.154/#browse~isetbio/validation">isetbio repository</a>.

#### Configuration Overview
So now we can configure the Unit Test Toolbox to fetch data from the repository on demand, instead looking in a local folder managed by Dropbox.  The necessary configuration appears in the [ieSetUnitTestPreferencesTemplate](https://github.com/isetbio/isetbio/blob/rdtValidation/validation/ieSetUnitTestPreferencesTemplate.m) script.

Here are configuration highlights:
```
'alternateFastDataDir',  '',  ...
'alternateFullDataDir',  '', ...
'useRemoteDataToolbox',  true, ...
'remoteDataToolboxConfig', 'isetbio', ...
```

`useRemoteDataToolbox` tells Unit Test Toolbox to fetch data from our remote repository instead of looking in a local folder.  `remoteDataToolboxConfig` tells the Remote Data Toolbox the name of a [JSON file](https://github.com/isetbio/isetbio/blob/rdtValidation/validation/rdt-config-isetbio.json) with details about our repository.

When using the Remote Data Toolbox, we can omit `alternateFastDataDir` and `alternateFullDataDir` because we are not using a local data folder.

#### Run Your Configuration!
You should set your local configuration as described above.  You might just execute `ieSetUnitTestPreferencesTemplate`.  Or, you might modify your own configuration script like above, then execute that.  Either way, make sure to *execute your configuration script*.  At least two of us have found it easy to forget this step.

#### Validation
Finally, try an isetbio full validation run:
```
ieValidateFullAll
```

This may take a couple minutes and should produce lots of output.  For various reasons, not every test may pass.  But you should see some tests passing with `FAST` and `FULL` validation, indicating that the toolboxes successfully fetched data from our remote repository.  For example:
```
[ 20] 'v_wvfSpatialSampling': ... Internal validation: PASSED ; Runtime status: NO EXCEPTION RAISED ; Fast validation: PASSED ; Full validation: PASSED ; 
```

You should also see various urls in the test output which point at our remote repository.  For example:
```
Ground truth url : http:/52.32.77.154/repository/isetbio/validation/fast/wavefront/wvfSpatialSampling
-----------------------------------------------------------------------------------------------------
Ground truth url : http:/52.32.77.154/repository/isetbio/validation/full/wavefront/wvfSpatialSampling
```
You can visit these urls in your browser to see where the data live: [fast](http:/52.32.77.154/repository/isetbio/validation/fast/wavefront/wvfSpatialSampling), [full](http:/52.32.77.154/repository/isetbio/validation/full/wavefront/wvfSpatialSampling).