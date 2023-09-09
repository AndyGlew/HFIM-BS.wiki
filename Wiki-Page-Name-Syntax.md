Wiki page names are  nearly always used to construct the  URL for a page.

E.g.  in this GitHub wiki, the current page "Wiki Page Name Syntax" 
is used to construct the URL https://github.com/AndyGlew/HFIM-BS/wiki/Wiki-Page-Name-Syntax

It is desirable for wiki page names to be almost arbitrary human readable strings
* e.g. [[Should We Allow Wiki Page Names to Be Questions?]]
* [[Of course blank spaces should be allowed in wiki page names - also dashes and hyphens]]
* [[Ratios like 1/n should also be allowed in wiki page names]]

Unfortunately, URLs cannot contain arbitrary characters. It is necessary to sanitize  the  Wiki page names

Unfortunately, this GitHub wiki sanitizes wiki page names by converting  unsupported characters to -
