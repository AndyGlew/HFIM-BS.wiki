It is a really really really good idea to have a mechanism for renaming wiki pages.

Not just global edit  of the wiki content.

* e.g.  Global editing fails if somebody else has external links to your wiki, using old page names.
*  or if you permit [[off-line disconnected editing]]

IMHO [[UIDs]]  are the best, actually the only really scalable way,  to handle page renaming.

UID,  of course,  stands for "Unique Identifier".  but how do you allocate unique identifiers when you permit off-line disconnected editing?

If such is reality, then  the best you can do is really  a pseudo-UID,  pseudo-unique or fairly unique identifiers.

Basically,  use a random number generator.  hopefully generate different random IDs  when off-line and disconnected.

But we must always handle the possibility of collision.

Links are of the form .../Page-Name-UID
and additional metadata may be embedded in  the page
and in the  overall wiki metadata.

Disambiguation of a link such as .../Page-Name-UID
may involve
*  if there is only one page with UID,  then you are done (usually),  even if the Page-Name  part does not match
*  if there is more than one page with the same UID
** prefer the page that has matching Page-Name  to one that does not
**  take the opportunity to uniqify the UID
***  but save the old conflicting UID  for further disambiguation
*  if there is no page with that UID
**  see if there is a page that has that UID in its history,  i.e. which *had*  that UID at some point in time
** prefer matching Page-Name,  even if UID does not match
**  if therre is no currently matching page name, but if the page name matched in history (whether of current page or of any page in the  database)...

When a page title is changed,  the unique ID remains the same.
*  page links using the old page title will still be connected, because they keep the UID
**  but it is nice to  give the user the option of updating existing links to use the new page name
**  and it is good to remember the old page title for disambiguation as above

When a page is "forked",  there are several options. WLOG  consider the case of forking into 2 new pages

*  1 of the new pages may use the old  UID
**  but the UID of the new page should also be recorded for disambiguation,  e.g. in case a link to the old Page-Name-UID  should really be to the new page that has a different UID
*  or none of the new pages may use the old UID
**  but in any case,  the old UID should be recorded for disambiguation based on history

*  1 of the new pages may keep the original page name
**  this probably indicates that it should keep the original UID
**  and probably means that old links should remain to

* or,  none of the new pages keep the original page name
**  wwhich may or may not indicate whether  all-new UIDs should be allocated



