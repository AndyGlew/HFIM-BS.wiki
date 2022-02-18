One of my biggest complaints about modern text processing systems
Is that it is hard to copy/paste text between them.
Much manual formatting is required.
Sometimes automatic conversion tools exist.
But overall it is just friction.

It is more often (although probably not than not)
that you can copy/paste formatted HTML-based text between
HTML oriented systems like Outlook and OneNote and Gmail and Atlassian.

It is frequent that you cannot do this between [[MarkUpDown]]
plaintext ASCII systems like the formats supported by the GitHub wiki
like Markdown, MediaWiki, reStructuredText.
Unless a conversion for exists, you have to fix it by hand.

Bitching about this, thinking about the common problems, leads me to the following thoughts
that might be used by yet another new MarkUpDown syntax that might be a little bit friendlier 
to such interchange.

== Support plaintext indented lists ==

1 of the things I most commonly need to fix moving between MarkUpDown syntaxes is indented lists.
In some MarkUpDown systems sublist items are indented by blanks:
 * L1
   * L2
      * L3
 * L1
Some by tabs.
Some by multiple +s or stars
* L1
** L2
*** L3
* L1

Unfortunately blank in tab and indentation is often used as an indication of code blocks, unformatted blocks of text.
Which leads to ugliness. Wide horizontal lines.

SUGGESTION: this interchange friendly MarkUpDown syntax might 
* Should support unformatted blocks like asking indented lists 
   * But without making them look ugly, e.g. without shading Or boxing
   * Of course this should be optional - some sort of indication at the beginning of the list to distinguish box vs unboxed unformatted blocks
* Similarly have an indication that the preformatted block should line graph. I.e. the preformatting should only apply to the left edge rather than the write edge.  Line wrapping would be to a left fill column beginning at the ordinary text.

SUGGESTION: the usual indented list bullets *-+

SUGGESTION: the usual Indented list numbers or letters 1. 2. 3. a. b. c.



 
 



