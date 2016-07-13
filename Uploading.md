To upload requires that you have a password on the Remote Data site.  You can sign in using the credentialsDialog ...

    rd = RdtClient('isetbio');
    rd.credentialsDialog

This will bring up a window that asks you for your name and password.  When you are credentialed, this rd object will remember that you are signed in.

### Uploading a directory

Frequently, we create a collection of files, store them in a directory, and then upload the collection of files to the remote site.  To do this upload, we need to specify the local folder with files and the remote path where the files should be stored.  The command to do this is 'publishArtifacts' (note the 's' at the end).  

    artifact = rd.publishArtifacts(fullPathFolder)
    %   ( ... 'remotePath', remotePath) remotePath instead of pwrp()
    %   ( ... 'version', version) version instead of default '1'
    %   ( ... 'type', type) restrict to type

To upload the Matlab files in a local folder to a remote path, the general command might be

    rd.crp('/isetbio/your/upload/path');
    fullPathFolder = fullfile(pwd,'localFolder');
    rd.publishArtfacts(fullPathFolder,'type','mat');

Rather than using the rd.crp() command, you can specify the upload path as a parameter

    rd.publishArtifacts(fullPathFolder,'remotePath','/isetbio/<remote path>');

If this is the 2nd version of the data you would like to upload, you can use

    rd.publishArtifacts(fullPathFolder,'remotePath','/isetbio/<remote path>','version','2');

Note that the version is a string, not a number.

### Uploading a file

When you upload a file, you must choose also specify the file and the remote path. Hence, the procedure looks like this:

     artifact = obj.publishArtifact(fullPathFile);

Note that there is no 's' at the end.  You can still specify the parameter value pairs

     %   ( ... 'remotePath', remotePath) remotePath instead of pwrp()
     %   ( ... 'artifactId', artifactId) artifactId instead of name
     %   ( ... 'version', version) version instead of default '1'

Here is an example

     rd.crp('/resources/data/istim');
     fullPathFile = fullfile(pwd,'barMovie.mat');
     artifact = rd.publishArtifact(fullPathFile);


