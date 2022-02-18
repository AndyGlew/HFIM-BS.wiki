One of my biggest frustrations with the GitHub wiki - indeed, with many systems, the GitHub wiki seems to be particularly handicapped in this regard.

When I am copy pasting between email and GitHub wiki, and other wiki such as the KnowBrainer forum, I end up having to reformat every time.

This is just friction, waste of time, and it ends up in me not putting stuff into the wiki that probably should be there take advantage of the goodness of wikis.

Most of us have access to tools that allow some forms of text formatting:
* HTML
* Gmail
* Outlook
* OneNote
* Atlassian Confluence
beyond the [[MarkUpDown]] plain ASCII systems

Intermediate 
* emacs Org mode
which is mostly Plaintext, but which uses Emacs faces and hidden text To be less ugly.
However, for the point of view of copy paste formatted text Org mode amounts to [[MarkUpDown]] 

NB: by "text formatting" I mean
* mostly bulleted lists
* section headings
** I especially like being able to assemble Tables Of Contents (TOC) summaries of wiki pages etc.
* sometimes links (E.g. from TOC sections)
* in my dreams tables
* in my fantasies drawings
* and I do rather like bolding and colors
** I find colors more useful in emphasizing content than I do bolding

Sure, the original standard wikis "simplified" this by making all markup be plain ASCII.
And to some extent plain ASCII markup is readable in Gmail or OneNote or whatever.
As long as the linebreaks don't wrap.

Whereas going from 1 of the fancier text formatting systems,
typically With HTML underneath,
more frequently loses information when cut and pasted into a plain ASCII wiki like GitUp.

However, things are just much more readable with colors and bullets

Markup/Markdown/Mark wiki sideways formats are readable as bullets.
So again plain asking Markdown -> HTML and work, though it looks ugly.

But more annoying is movement between different playing ASCII Markdown systems
is inconsistent. Line wrapping. That's my bugbear.

Fortunately, many plain ASCII Markdown wiki systems provide code blocks,
and do not do line wrapping if the line begins with a blank. Or a tab.
Except when it requires a ~~~ block.
But of course if most of your wiki pages are ugly code blocks, they are ugly and unreadable and hard to use.
Worse, going from an HTML text formatted to plain ascii wiki leads to extremely long lines, white pages that require horizontal scrolling.
Worse still, the GitHub wiki like many others does not take full advantage of a really wide page. I am editing this in a text box that only uses half the width of my 38 inch monitor.

There is a fundamental mismatch between the nicer text formatting systems like HTML, where paragraphs do not have linebreaks, 
and the Plaintext ASCII Markdown systems where paragraphs are expected to have linebreaks that the system will ignore,
typically with 2 empty lines separating paragraphs. This might not be so bad, except that you nearly always get extraneous vertical separation.
And often times, e.g. when you are using indented lists without using the Markdown list option the extraneous vertical space leads to crappy pages.

It is sometimes possible to copy formatted text from an HTML system to a plaintext Markdown system
and have the bullets be inserted as Unicode characters that's not so bad, except for the line wrapping and vertical spacing issues.
But of course the GitHub wiki does not seem to accept Unicode characters. :-(

Sometimes I don't use any of the systems lists, and just use bullets like ASCII +/-, or if I'm feeling lucky But even when the "formatting" is just Unicode characters, you usually can't copy/paste into any or at least most of GitHub wikis.

If you are doing this sort of DIY list, you might be able to get away with the bullet +/- and rarely unicode,
but indenting is a whole slew of other issues.
Some wikis make some items blank indented.
Some tab indented ( which consumes page with really quickly)
Some have L1 items *, L2 **, L3 *** - which IMHO not only looks ugly when read as text, but which also line your apps in many other Markdown languages.

---

I know, I know: all I need to do is use pandoc or some other toolchain to convert Markdown to MediaWiki and maybe to rich text or HTML.

And I've done it. So many times. And so many times they are incompatible. Even when the target system is supposedly the same, version differences.

I've had more luck composing the page (painfully) in plain text wiki, and then copy/paste thing HTML as displayed into systems that accept more flexible formatting like Gmail or Outlook or Atlassian Confluence. But that often doesn't work. And when it does work, it often leads to "HTML" that cannot be edited using the Gmail or Outlook or Atlassian's supposedly WYSIWYG editor.

---

I know, I know: this is not just a problem with the GitHub wiki. I have similar problems just going between HTML systems like Gmail and Outlook and Atlassian.

But I swear that the GitHub wiki suffers these problems more than other systems.

You might think that the GitHub wiki avoided some of these problems by supporting so many different markup/Markdown syntaxes.
[[MarkUpDown]]

Possibly I encountered these problems more often BECAUSE the GitHub wiki supports so many different Markdown/markup syntaxes.
Possibly because sometimes in refactoring I need to merge pages written in different formats, e.g. Markdown and MediaWiki.
Possibly because I often convert from one to the other, e.g. to get the TOC support from the MediaWiki syntax
that the Markdown is lacking.
Possibly, almost certainly, because the GitHub wiki is often using out of date and not fully featured version of any particular markup down syntax.

---

This is just a flame and a bitch.

But the net outcome is that I really hate using the GitHub wiki.

I don't like any modern wiki. 
Atlassian Confluence comes closest perhaps,
since you can often paste formatted HTML like text into it.
But Atlassian Confluence is proprietary, no free sites.

This is just the flame and bitch
but getting it off my chest leads me to some of the following thoughts
[[Thoughts about MarkUpDown Friendlier to Formatting Text and Interchange]].


