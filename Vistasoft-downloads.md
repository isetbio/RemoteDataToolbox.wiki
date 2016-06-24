### Vistasoft repository

** Under construction **

Vistasoft has a directory named rdt, at the top level. That directory contains the configuration file (rdt-config-vistasoft.json) needed to configure a remote data toolbox object.  When Vistasoft is on your path, you create the object using

    rd = RdtClient('vistasoft')

To browse the remote data for both Vistasoft and AFQ  

    rd.openBrowser

The 'vistadata' remote path includes the validation data we use for Vistasoft.  The AFQ remote path contains AFQ templates and example data sets.

### Vistasoft

#### Matlab files

#### '.nii.gz' files

#### bvec and bval files

### AFQ

To list the remote AFQ data paths

    rd.crp('/AFQ/data');
    rd.listRemotePaths('print',true);

And here are the mat-files that are templates

    rd.crp('/AFQ/templates');
    rd.listArtifacts('print',true);

#### Mat files

AFQ has an important mat-file 'afq.mat'.  You can read it this way

    rd.crp('/AFQ/data/');
    d = rd.readArtifact('afq','type','mat');
    afq = d.afq;


#### Templates

#### Example subject data





