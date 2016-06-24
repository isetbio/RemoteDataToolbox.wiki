### Search for a remote artifact

You can search for artifacts using fuzzy matching on text.

    rd = RdtClient('vistasoft');
    txt = 'mrInit';  % We will get fuzzy match!
    a = rd.searchArtifacts(txt);
    T = rdtPrintArtifactTable(a);

In this case notice that we get multiple file types

    rd = RdtClient('isetbio');
    txt = 'scene1';
    a = rd.searchArtifacts(txt);
    T = rdtPrintArtifactTable(a);

You can restrict the search for specific file types

    rd = RdtClient('isetbio');
    txt = 'scene1';
    a = rd.searchArtifacts(txt,'type','jpg');
    T = rdtPrintArtifactTable(a);

