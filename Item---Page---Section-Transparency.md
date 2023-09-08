It should be possible to trivially refactor a wiki page or pages into sections and lists.

Unfortunately, this is not the case in most wikis,  and with most  Wiki markup syntax.

e.g. consider taking an H1 heading 
  
     = H1 heading in MediaWiki =
     Some text

and making it into a page.  In the GitHub wiki the contents of the H1 heading  must be copy/pasted  into  a special form entry for the page title.

If it were just that,  editing macros would suffice.

but what if you want  transclusion?   usually you want the page name to be a heading name where included.   But not always.

If the page name is indicated in the markup, then handling such transclusion issues boils down to  whatever conditional mechanism you  should already have.   But if not, then you need a special mechanism.

 My whole goal is to make it as easy as possible to do these refactoring's without a lot of trivial manual editing





