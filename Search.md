### Search for a remote artifact

You can search for artifacts using fuzzy matching on text.

    rd = RdtClient('vistasoft');
    txt = 'mrInit_p';
    a = rd.searchArtifacts(txt);
    
    fprintf('\n***\n%d artifacts returned\n***\n',length(a));
    for ii=1:length(a)
      fprintf('[artifactId: %s] in [remote path %s]\n',a(ii).artifactId,a(ii).remotePath);
    end

Or

    rd = RdtClient('isetbio');
    txt = 'scene1';
    a = rd.searchArtifacts(txt);
    
    fprintf('\n***\n%d artifacts returned\n***\n',length(a));
    for ii=1:length(a)
      fprintf('[artifactId: %s] in [remote path %s]\n',a(ii).artifactId,a(ii).remotePath);
    end