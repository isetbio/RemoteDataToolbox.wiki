### Search for a remote artifact

You can search for artifacts using fuzzy matching on text.

    rd = RdtClient('vistasoft');
    txt = 'mrInit';  % We will get fuzzy match!
    a = rd.searchArtifacts(txt);

    aStr = struct2cell(a);
    ID = aStr(1,1,:); ID = squeeze(ID);
    RemPath = aStr(5,1,:);RemPath = squeeze(RemPath);
    Type = aStr(7,1,:);Type = squeeze(Type);
    T = table(ID,Type,RemPath);
    fprintf('\n***\n%d artifacts returned\n***\n',length(a));
    disp(T);

In this case notice that we get multiple file types

    rd = RdtClient('isetbio');
    txt = 'scene1';
    a = rd.searchArtifacts(txt);
    
    aStr = struct2cell(a);
    ID = aStr(1,1,:); ID = squeeze(ID);
    RemPath = aStr(5,1,:);RemPath = squeeze(RemPath);
    Type = aStr(7,1,:);Type = squeeze(Type);
    T = table(ID,Type,RemPath);
    fprintf('\n***\n%d artifacts returned\n***\n',length(a));
    disp(T);

You can restrict the search for specific file types

    a = rd.searchArtifacts(txt,'type','jpg');
    
    aStr = struct2cell(a);
    ID = aStr(1,1,:); ID = squeeze(ID);
    RemPath = aStr(5,1,:);RemPath = squeeze(RemPath);
    Type = aStr(7,1,:);Type = squeeze(Type);
    T = table(ID,Type,RemPath);
    fprintf('\n***\n%d artifacts returned\n***\n',length(a));
    disp(T);
