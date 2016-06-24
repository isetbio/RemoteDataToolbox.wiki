### Search for a remote artifact

You can search for artifacts using fuzzy matching on text.

    rd = RdtClient('vistasoft');
    txt = 'mrInit_p';
    a = rd.searchArtifacts(txt);
    aStr = struct2cell(a);
    ID = aStr(1,1,:); ID = squeeze(ID);
    RemPath = aStr(5,1,:);RemPath = squeeze(RemPath);
    Type = aStr(7,1,:);Type = squeeze(Type);
    T = table(ID,Type,RemPath);
    disp(T);

Or

    rd = RdtClient('isetbio');
    txt = 'scene1';
    a = rd.searchArtifacts(txt);
    
    fprintf('\n***\n%d artifacts returned\n***\n',length(a));
    for ii=1:length(a)
      fprintf('[artifactId: %s] in [remote path %s]\n',a(ii).artifactId,a(ii).remotePath);
    end