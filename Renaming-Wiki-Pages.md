It is a really really really good idea to have a mechanism for renaming wiki pages.

Not just global edit  of the wiki content.

* e.g.  Global editing fails if somebody else has external links to your wiki, using old page names.
*  or if you permit [[off-line disconnected editing]]

[[UIDs are the best way to handle page renaming]]
*  true UIDs solve the page renaming problem
   *  however  issues remain "page splitting"  and/or  UID missing
Actually, given [[UID problems with off-line disconnected editing]]
* When I say [[UIDs]]  
   * I will nearly always mean [[randomized pseudo-UIDs]]
   *  with special mechanisms to handle  the existence of colliding UIDs
   *  and circumstances  when an expected UID  may not exist.

---

Case Studies: Renaming Pages

| Case Studies | | |
| Package | Feature | Support |
|---|---|---|
| GitHub wiki |  renaming pages |  nonexistent,  links break |
| GitHub wiki | UIDs  |  none |
| Mediawiki  |  renaming pages |  some (global edit),  but AFAIK no UIDs  |
|  MediaWiki | UIDs  |  none |
|  Confluence  |  renaming pages |  good - UIDs + edit |
|   Confluence | UIDs  |  yes |


