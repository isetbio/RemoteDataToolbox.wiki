### Search for a remote artifact

You can look for artifacts with fuzzy matching for to the search text.

    rd = RdtClient('vistasoft');
    txt = 'mrInit_params';
    a = rd.searchArtifacts(txt);
    fprintf('\n\n%d artifacts returned\n\n',length(a));
    for ii=1:length(a)
      fprintf('artifactId: %s, found in remote path %s\n',a(ii).artifactId,a(ii).remotePath);
    end

