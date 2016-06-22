The Maven site can be opened with the browser in two ways.  There is a the standard way in which you browse more or less as you might expect, viewing the directories and files.

    rd = RdtClient('isetbio');
    rd.openBrowser;

There is a fancy browser interface that lets you interact with the Artifacts and their properties.  Harder to understand at first, but gives you more ability to edit. 

    rd.openBrowser('fancy',true);

