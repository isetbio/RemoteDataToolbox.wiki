Create an remote data object using the command

    rd = RdtClient('isetbio');

This provides you guest access for reading from the repository.  You need an account if you wish to upload.  Please contact us if you want to add something.

The rd object contains basic information

    rd = 
      repositoryName:     isetbio
      repositoryUrl:      http://52.32.77.154/repository/isetbio/
      serverUrl:          http://52.32.77.154/
      workingRemotePath:  Root
      username:           guest
      password:           ****
      verbosity:          0

The RdtClient class implements a set of methods for interacting with the database, that are described in Methods.

You might try running `rd.openBrowser` to check that the URLs in the object are correct.  To check downloading, continue on to the [Downloading (ISETBIO)  page](https://github.com/isetbio/RemoteDataToolbox/wiki/ISETBIO-downloads).

### Credentials

Most people only use the site for downloading and don't need a password.

If you need to upload to the site, contact one of us for permission.  To login, we use 

    rd.credentialsDialog

