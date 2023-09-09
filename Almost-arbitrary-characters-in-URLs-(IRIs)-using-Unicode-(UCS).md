
# Brief

Unicode /almost/  makes it possible to embed arbitrary characters in URLs without excessive quotification.

Actually,  disallowed for  legacy URLs, but allowed for modern [IRIs](https://en.wikipedia.org/wiki/Internationalized_Resource_Identifier).

supported by many web browsers, but not all tools.


# Verbose

Unicode /almost/  makes it possible to embed arbitrary characters in URLs without excessive quotification 
*  this is disallowed by the original relevant RFCs
*  many if not most modern web browsers allow "unicode URLs"
**  more accurately, UCS IRIs

However,  such wide character support is not universal yet.  Whether you want your wiki to be restricted is up to you.
* this topic started off as [[Wiki Page Name Syntax]], 
* but it could be generalized to  generic item syntax in a hypertext system -  which might be less concerned about connecting to obsolete web browsers



[IRIs (Internationalized Resource Identifiers)](https://en.wikipedia.org/wiki/Internationalized_Resource_Identifier),  however, extend [URIs (Uniform Resource Identifiers)](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier)
to use the [UCS (Universal Character Set)](https://en.wikipedia.org/wiki/Universal_Character_Set).
UCS and unicode are almost the same.
Includes the Basic Multilingual Plane and the Chinese characters in  GB18030.


Given UCS  support in IRI/URLs,  it might be reasonable to map


There are security issues  with respect to extended character sets in the URLs/IRIs, e.g.  Trojan horses, look-alikes
*  modern web browsers "solve" this  using mechanism such as coloring
Monoglot ASCII-centric  Anglo-Saxons  with a security bent often deprecate  extended character sets. 
You can guess my opinion of such bigots. 
But I understand  house security folk in a  corporate environment might have to deal with an environment of obsolete web browsers.

Punycode? ...


# GitHub wiki example of problems supporting non-ASCII characters

To my surprise,  the GitHub wiki supports  non-ASCII characters in URI/IRIs  in its usual half-assed way. 
* See [[Wiki page name syntax]]
   * original link, -dash  mishandled
      * [[Of course blank spaces should be allowed in wiki page names - also dashes and hyphens]]
   * working link after -dash  restored  in wiki page title 
      * [[Of course blank spaces should be allowed in wiki page names ‐ also dashes and hyphens]] 
* Spaces and dashes  in the original wiki link 
   * map to the same -hyphen character in the URL
   * and both map to space  in the page title
* But if the page title is manually edited to contain a -hyphen
   * Then the UTF-8  encoding for a -hyphen, "e2 80 90" U+2010  is placed in the URL
   * The original link is broken
   * and the GitHub wiki's  text box does not display this differently

Which is a good of the problems that can occur using unicode, and stupid software like the GitHub wiki.

Note: if  a UID is embedded in the URL  as well as the page name, the broken links described above would not have occurred.
See [[Renaming-Wiki-Pages]] (which is a wiki page link quite likely to break if I rename the page to include UID).


![Example visually similar URLs with invisible  unicode -dash](https://github.com/AndyGlew/HFIM-BS/assets/10249637/ecfabec7-d014-42d5-a8de-141b9ed41709)
Above is a  screen-clip of  the rendered current page showing the original link, which was  mishandled as mentioned above, 
and the new link resulting from manually editing  to place -dash  in the title.
They appear almost identical with respect to letters,  but they are obviously different in color because one is recognized  as a link to an existing page and the other is not. The original link was plain ASCII,  and was not round-tripped;  the new link contains UTF-8 non-ASCII, and can be round-tripped.