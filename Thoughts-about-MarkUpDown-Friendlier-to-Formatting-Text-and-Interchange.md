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

# A modest proposal? Left indentation & Right Line break wrapping

SUGGESTION: left indentation/right wrapping? And no other formatting

Much of what I would like with respect to interchange of plaintext ASCII preserving reasonable indentation and line wrapping might amount to providing a mode or command that Performs line wrapping on the write to a fill column specified by the leftmost nonwhite space ( or bullet like)

SUGGESTION: in fact, a way of turning off nearly all formatting except leftmost pre-formatting/rightmost wrapping

Essentially I am suggesting an even more primitive than MarkUpDown syntax for exchange of plaintext ASCII.
A syntax that is designed, I hope, to allow different MarkUpDown syntaxes to be imported into other MarkUpDown systems
with minimal edit work necessary,
but still preserving minimal readability via indentation.

What might be a name for this interchange friendly not really MarkUpDown syntax?
how about unMarkUpDown, or Minimal-Markdown



# Support plaintext indented lists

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



SUGGESTION: Left side preformatted blocks wrapping on right-sided: have an indication that the preformatted block should line graph. I.e. the preformatting should only apply to the left edge rather than the write edge.  Line wrapping would be to a left fill column beginning at the ordinary text.

The above addresses MarkUpDown1 list syntaxes that are whitespace indented.
It won't necessarily be recognized by MarkUpDown2 As a proper list,
but at least it will look like a list in ordinary ASCII.

It does not necessarily address the */**/*** style of indented lists. 
But it is not that onerous to go and indent those by a blank space.
Plus of course you could always create a block type.


SUGGESTION: the usual indented list bullets *-+

SUGGESTION: the usual Indented list numbers or letters 1. 2. 3. a. b. c.


# Heading

There are section heading syntaxes like 
* Left count: # H1, ## H2, ### H3
* Surround: = H1 =, == H2 ==, === H3 ===
* Twiki: ---+ H1, ---++ H2, ---++ H3
less often
   Title
   *****
and also did used heading level as in AsciiDoc and to some extent reStructuredText.

SUGGESTION: make it easy to leave these headers unformatted, and still functional as headers

This basically requires a simple pre-formatting indication.
Whitespace indentation => Code block is reasonable, as for indented lists,
as long as the blocks are not unavoidably colored or framed.
Such coloring or framing is appropriate for co-blocks, but really makes headers look ugly.

SUGGESTION: whitespace indentation => preformatted block, unframed

SUGGESTION: a simple nonwhite space preformatted indication, like 1st character online is a single quote or tick or |

# Line Wrapping

One of the most annoying problems when interchanging MarkUpDown syntax is line wrapping.
E.g. a leftmost */**/*** list being wrapped as a paragraph.

As above

SUGGESTION: A simple indication of per line pre-formatting like leftmost 'single-quote.

# Line and Paragraph Breaking

MarkUpDown languages may perform wrapping of arbitrarily long lines
but they typically also wrap across line boundaries
when there is no vertical whitespace,
because otherwise the plaintext ASCII can be really hard to read in an ordinary text editor.

That's OK...  But people also often want to use hardline breaks WITHIN paragraphs.

Or conversely they want to distinguish between paragraphs that have no vertical spacing
and paragraphs that have a line of vertical spacing.

SUGGESTION: provide a simple way of indicating that 2 paragraphs should have no vertical spacing between.
Here "paragraph" is simply a line wrapping boundary.

SUGGESTION: As indicated above line wrapping boundaries indicated by leftmost whitespace indentation
or things like 'Single-quote in the leftmost column

Essentially, this is putting headings and indented lists on the same level.


Failing a simple way of indicating line wrapping break without vertical spacing

SUGGESTION: triple Empty lines => Vertically separated paragraphs

SUGGESTION: Double Empty lines => paragraph Great but not vertically separated





# Bolding, italics, etc.

Although it is widespread to have *bold words* and /italic words/
It is by no means universal.

SUGGESTION: provide a way of turning off

# Unicode

It might be nice to permit unicode.

Not just the ASCII forms like U+003C < LESS-THAN SIGN (HTML &#60; · &lt;, &LT;)

But also the UTF-8 or UTF-16 numeric encodings.

Preferably UTF-8, since that seems to be most common in web browsers etc.
And can commonly be moved around by copy/paste

The GitHub wiki seems to support this: ± <-- Unicode plus minus


# Links

There are too many link formats \[Single bracket links\],
\[\[Double bracket links\]\].

For plain ASCII interchange mostly we want a way of disabling links.
The link syntax wrapped around the link text is usually pretty readable.
Although it often doesn't hurt to convert something that is Not a link into a link
to a missing page, at least it's readable, although it looks ugly

Because I'm a programmer I prefer that  \[Single bracket links\]
Not be the link syntax - I like simple code examples like
array[index] That do not get messed up.

Similarly for curly braces.

# HTML \<tags\>

1 of the biggest pains in moving plaintext ASCII between MarkUpDown systems is the handling of <, less than.

1st, mathematics  A < B

2nd, it is really disconcerting when an \<html_tag/\> completely disappears when copied to a new MarkUpDown system.
Such complete disappearance can happen
* if the new MarkUpDown system supports some HTML tags 
* but not the tag in particular
* Often because of security holes

SUGGESTION: accept < and other Characters that might be HTML special characters, but completely quote them when generating HTML output

It is similarly annoying when the new MarkUpDown system actually supports an \<html_tag/\>
That the original document was trying to use as example text.
There needs to be a simple way of indicating sample text

SUGGESTION: White space between < and the tag => Not a tag. E.g. \< tag / \>

A step towards more portable HTML embedding:

SUGGESTION: \<\<tag/>/> or {{tag}} for simple in line HTML tags.  E.g. {{br/}} and {{p}} --> \<br/> and \<p>

SUGGESTION: the standard preformatted blocks do not expand HTML \<tags>



# Unlikely: colors

I think it is very unlikely that there could be an interchange friendly plaintext ASCII color syntax.

Lacking that, I like the good old <red>red text</red> Pseudo-HTML indication,
Which IMHO is more readable and MarkUpDown that CSS like < p style="color:red" >

# Unlikely: Tables

I think it is unlikely that there could be an interesting friendly plaintext ASCII table syntax.

There are too many table syntaxes in MarkUpDown systems.

SUGGESTION: preformatted text blocks.




 
 








