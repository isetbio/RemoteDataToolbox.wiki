Here are some instructions you can use to obtain the Remote Data Toolbox and try it out.  There are some extra steps because the latest code lives in Git working branches, not the master branches.

You can:
 - Get the Remote Data Toolbox and run the included demos.
 - Get isetbio and the Unit Test Toolbox and run full validations with data access via Remote Data Toolbox (no Dropbox).

It's also possible to publish data from the Unit Test Toolbox, via the Remote Data Toolbox.  We can add those instructions later, once we know things are working for everyone.

## Get Remote Data Toolbox
The latest version of the Remote Data Toolbox lives in a branch called [bshApi2](https://github.com/isetbio/RemoteDataToolbox/tree/bshApi2).  You should clone the Remote Data Toolbox with Git, then check out this branch:

```
git clone https://github.com/isetbio/RemoteDataToolbox.git
cd RemoteDataToolbox
git checkout bshApi2
```

Then add the `RemoteDataToolbox` folder and sub-folders to your Matlab path.  This branch makes a lot of changes to the toolbox, so you should do this even if you already have Remote Data Toolbox.

## Run Remote Data Toolbox Included Demos
There are 4 example scripts you can read and run.

### `examples/brainard-archiva/rdtExamplePublishData.m`
This example shows how you can create an image locally, upload it to our [demo repository](http://52.32.77.154/#browse~demo-repository), and view the data in your web browser.

### `examples/brainard-archiva/rdtExampleReadData.m`
This example follows the previous.  It shows how you can download data from our demo repository -- in this case the image you just created.

### `examples/brainard-archiva/rdtExampleQueryRepository.m`
This example shows how you can use the Remote Data Toolbox to list and query artifacts that live in our demo repository.

### `RemoteDataToolbox/examples/maven-central/rdtExampleMavenCentral.m`
This example shows that Remote Data Toolbox can access other data repositories, not just our own server.  In this case it accesses a repository called "Maven Central" which stores lots of open-source Java stuff.

## Get isetbio and Unit Test Toolbox

## Run isetbio Full Validation via Remote Data Toolbox
