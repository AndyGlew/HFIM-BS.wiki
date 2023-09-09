Wiki page names are  nearly always used to construct the  URL for a page.

E.g.  in this GitHub wiki, the current page "Wiki Page Name Syntax" 
is used to construct the URL https://github.com/AndyGlew/HFIM-BS/wiki/Wiki-Page-Name-Syntax

It is desirable for wiki page names to be almost arbitrary human readable strings
* e.g. [[Should We Allow Wiki Page Names to Be Questions?]]
* [[Of course blank spaces should be allowed in wiki page names - also dashes and hyphens]]
    * The link above led to the creation of a page where the dash was elided  in the page title
    *  Restoring the data in the page title broke the original link  in a way that I was unable to fix easily 
    * [[Of-course-blank-spaces-should-be-allowed-in-wiki-page-names-‐-also-dashes-and-hyphens]]
    * [[Of course blank spaces should be allowed in wiki page names ‐ also dashes and hyphens]]
* [[Ratios like 1/n should be allowed in wiki page names]]
* [[Punctuation like colons: allow or disallow in wiki page names?]]


Unfortunately, URLs cannot contain arbitrary characters. It is necessary to sanitize or quotify the  Wiki page names

Unfortunately, this GitHub wiki sanitizes wiki page names by converting spaces to hyphens or dashes "-". 
* But is also passes through dashes and hyphens, so "A B" and "A-B"  both become "A-B"
**  with disappointing results such as the new page name not including dashes

Sanitizing spaces in wiki page names is  ubiquitous:
* space ->  -dash  as in this GitHub wiki =>  problems as above
* space -->  +plus  as in Atlassian Confluence 
**  fewer problems than -,  since mixtures of + and - are less common: "A - B" => "A+-+B"
** IIRC early versions of Confluence mapped blank space to %20,  but many user complaints led to  changing this
* space -->  _underscore =>  reasonably natural, although it causes problems for Programming_Languages

Quotify-ing  characters like Blank space --> %20 and a question mark "?" --> %3F is not unreasonable, but... deriving the URL from the page name has nice properties such as
*  one can often guess a URL given a likely page name
*  one can often copy/paste  the page name part of the URL and make a perfectly human readable  string in some completely different editing system
*  and overall, it's nice if things are human readable.

IMHO lossy sanitization of wiki page names to URLs should be avoided.  
* The user should be allowed to create any reasonable wiki page name, e.g. any  string that might reasonably used in a section header and ordinary text.
* Certainly, the system should not allow the user to create a page name, and then change it  without immediately telling the user

Overall,  quotification cannot be avoided :-(
* although minimizing it for the purposes of human readability is nice
* the wiki system should provide a tool,  e.g. a web form, that mapped between  wiki page names and URL syntax
* inconsistent handling of quotification  is bad

---

See [[Almost arbitrary characters in URLs (IRIs) using Unicode (UCS)]]

Note: [[Github wiki is such a good example of bad wiki behavior that it is almost unfair]]
