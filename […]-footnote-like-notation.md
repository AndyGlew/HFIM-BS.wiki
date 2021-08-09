==  Marking Footnotes and Endnotes ¹²*†[1][2][*][**]... ==
We are all familiar with using symbols like  asterisks and daggers and  numbers to refer to footnotes and endnotes.
Possibly  super scripted,  possibly enclosed like [*], [1].  referring to footnotes and endnotes and other reference sections.

== Some wikis support  footnote and endnote links ==

Some wikis have support for footnotes and endnotes. 

If you think about it, footnotes and endnotes are just links with a level of indirection:  instead of linking directly to an external object,   the link inline links to a more detailed description which itself may link somewhere else.

Input text  might look like:
<UL>
Ideally, that support might look like [long-name1],  a different [long-name2] and elsewhere again [long-name1],  where the tool would take responsibility for allocating the footnote number.
</UL>
Producing
<UL>
Ideally, that support might look like [1],  a different [2] and elsewhere again [1],  where the tool would take responsibility for allocating the footnote number.<br/>
⋮ <br/>
⋮ and somewhere below <br/>
⋮ <br/>
Notes<br/>
* [1] - long-name1 - ...<br/>
* [2] - long-name2 - ...
</UL>

where the notes section might be produced at the bottom of the current page,
at the bottom of the cold section in a long page,
or potentially in a completely different  automatically generated page 
--  allowing it to be shared between multiple source pages.

---

And we  of the general notation for links that don't get indirect into such a local section, 
`[[target|display]]` as in  MediaWiki, or similar.

But it is a pain to have to choose meaningful display names for such " directly out of the page links.
* and we don't always have the option of using a footnote or endnote section, automatic or by hand.
* It is confusing to have  multiple different targets have the same short dsiplay name, [target1|*] [target2|*]  both displaying as [*].
**  particularly  given the convention mentioned at the top of using things like [*] to refer to footnotes

 hence, for this wiki I'm going to start using […]  as an anonymoous display name.   a display name that might be reused arbitrarily  often for arbitrarily different targets.

It's not really different than using [*]  anonymous directly  out of page links,  but it's just an attempt to avoid colliding with a well-known convention.

The character […] in "Unicode horizontal Ellipsis U+2026".

I am sure that eventually I will regret using it, probably because some wiki system will not field handle unicode.

a more  important reason to regret using horizontal ellipsis  is that although it's not universal,  horizontal ellipsis  is often used as an indication of  hidden content in the current page.   if that is a problem I might use
* […] HORIZONTAL ellipses
* [⋮] Vertical  ellipsis
* [⋰] Up Right ellipsis
* [⋱] Down Right diagonal ellipsis
or possibly some funky dotted arrow

NOTE:  this is more a local wiki mechanics page (TBD: move)
although it is possibly some value to HFIM.
I might just have used [*>]  as my directly out indication, but the GitHub wiki does not handle pages with > in their names properly.






