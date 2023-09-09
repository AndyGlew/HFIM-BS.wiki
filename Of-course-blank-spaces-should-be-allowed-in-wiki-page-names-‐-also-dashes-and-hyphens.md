# Wikis frequently have trouble handling page names that contain blanks and dashes

This may be one reason why  Ward Cunningham's original wiki used CamelCase  for the simplest wiki links.
Nevertheless,  demand is very high for wiki page names  that contain blanks and other punctuation like question marks.

# GitHub (mis)handling of page names with blanks and dashes

Original link  in page [[Wiki Page Name Syntax]]

| Context | Input and result |
|--|--|
| Original Wiki Link | [[Of course blank spaces should be allowed in wiki page names - also dashes and hyphens]] |
| result: URL | Of-course-blank-spaces-should-be-allowed-in-wiki-page-names---also-dashes-and-hyphens |
|           | [[Of-course-blank-spaces-should-be-allowed-in-wiki-page-names-‐-also-dashes-and-hyphens]] |
| result: Page Title | Of course blank spaces should be allowed in wiki page names also dashes and hyphens |
| edit page title | Of course blank spaces should be allowed in wiki page names ‐ also dashes and hyphens |
|    | => broke original link  [[Of course blank spaces should be allowed in wiki page names - also dashes and hyphens]]  |
|    |  look-alike link  containing  non-ASCII characters [[Of course blank spaces should be allowed in wiki page names - also dashes and hyphens]]  |
| copying link | Of-course-blank-spaces-should-be-allowed-in-wiki-page-names-%E2%80%90-also-dashes-and-hyphens |
|              | [...](Of-course-blank-spaces-should-be-allowed-in-wiki-page-names-%E2%80%90-also-dashes-and-hyphens)  |
| | [[Of course blank spaces should be allowed in wiki page names - also dashes and hyphens]] |
| | [[Of course blank spaces should be allowed in wiki page names - also dashes and hyphens]] |
|           | [[Of-course-blank-spaces-should-be-allowed-in-wiki-page-names-‐-also-dashes-and-hyphens]] |
|           | [[Of course blank spaces should be allowed in wiki page names-‐-also dashes and hyphens]] |
|           | [[Of course blank spaces should be allowed in wiki page names - also dashes and hyphens]] |


IMHO  it is decidedly suboptimal that  page name created from the  original wiki link lost its dash. Worse,  I managed to "lose" the page  as a result of these non-round-trip  transformations of the page name. And at the moment, I cannot easily create an ordinary  double square bracket  wiki link to this page.  this happening because when I edit title, the resulting URLs contain  non-ASCII characters  that appear invisible in this wiki systems text editor:

| format | values |
|---|---|
| hex | 20  e2  80  90  20 |
| od -c | sp  342 200 220 sp |
| cat -v | ' M-bM-^@M-^P ' |     

The UTF-8 byte sequence, hex, "20 e2 80 90 20" represents the string " - " (space, hyphen, space):
* hex 20 -> ASCII character for a space.
* hex e2 80 90 ->  represents the Unicode character U+2010, which is a hyphen ("-").

Now, this might very well be a particular configuration:  GitHub wiki, Markdown syntax,  but Markdown doesn't normally allow double square bracket  wiki links, so GitHub specific extension.  Probably, almost certainly fixable. But it's certainly a time waster.

MORAL:  round tripping, reversible, wiki page name/URL transformations should be supported. Not lossy  sanitization.

---

BTW, I am of mixed mind as to whether it is "fair"  to use this GitHub wiki as example of poor behavior. 
* It is undoubtedly 1 of the worst wikis around,  with some of the worst behavior with respect to sanitizing (not quotifying)  wiki page names.
* Other wikis  are better behaved (e.g.  Atlassian Confluence, the real MediaWiki installed on Wikipedia rather than the MediaWiki syntax on GitHub)
But the GitHub wiki is definitely a good example of bad behavior.






