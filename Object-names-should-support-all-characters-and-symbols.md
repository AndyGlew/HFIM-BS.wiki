== [[DESIGN PRINCIPLE]]: HFIM systems like wikis and tags should allow natural and standard notation ==

HFIM system objects often have names or titles.
It should be possible to give such objects any name that might reasonably be given to a book or folder or an article or a paper.

For example 
* Many wiki pages pose and answer questions like [[Should question mark be allowed in an object title? A: yes!]]
* Common terminology should be supported, such as [[A/B testing]].
* Mathematical notation....


=== name to URL transformations should be complete-> and reversible <-> ===

[[DESIGN PRINCIPLE]]: the user name/title <-> URL transformations should be complete and reversible
* all characters accepted
* reversible - except possibly truncation or compression if too long
* i.e. name <-> URL, not name -> URL

Note, however, that we may also want to provide
[[User specified transformations for page (object) names]].
But these are not specifically name<->URL transformations,
more like Link-String --> Standardized Page Name/Title <--> URL.

The transformation Link-String --> Standardized Page Name/Title does not need to be reversible.
Although it would be nice if all LHS could be enumerated for any given RHS.


=== GitHub wiki name handling falls short ===

[[tag:UXN]]

Unfortunately, some wikis do not support this.
Unfortunately, the GitHub wiki that I am writing this does not support this.
In this wiki I cannot reliably put a question mark in a page name/title.

Most wikis apply a transformation to the user side page name or title to obtain a URL.
For example, this wiki converts characters like colon %3A, which is reversible.
But unfortunately it converts blank spaces and also "<>+" to "-", which is not reversible.

See: example of this GitHub wiki's handling of 
<A href="https://github.com/AndyGlew/HFIM-BS/wiki/Special-characters-in-page-name:-comma-,-period-.-slash---backslash-%5C-lt---gt---question-mark-%3F-exclamation-mark-!-colon-:-semicolon-;-quote-'-%22-braces-%7B%7D-brackets-%5B%5D-parens-()-pipe-%7C-plus---minus---underscore-_-backtick-%60-tilde-~-at-@-sharp-%23-dollar-sign-$-percent-sign-%25-caret-%5E-ampersand-&-asterisk-*">jjj</A>

[[Special characters in page name: comma , period . slash / backslash \ lt < gt > question mark ? exclamation mark ! colon : semicolon ; quote ' " braces {} brackets [] parens () pipe | plus + minus - underscore _ backtick ` tilde ~ at @ sharp # dollar sign $ percent sign % caret ^ ampersand & asterisk *]]

[[Special-characters-in-page-name:-comma-,-period-.-slash---backslash-%5C-lt---gt---question-mark-%3F-exclamation-mark-!-colon-:-semicolon-;-quote-'-"-braces-%7B%7D-brackets-%5B%5D-parens-()-pipe-%7C-plus---minus---underscore-_-backtick-%60-tilde-~-at-@-sharp-%23-dollar-sign-$-percent-sign-%25-caret-%5E-ampersand-&-asterisk-* Special characters in page name: comma , period . slash / backslash \ lt < gt > question mark ? exclamation mark ! colon : semicolon ; quote ' " braces {} brackets [] parens () pipe | plus + minus - underscore _ backtick ` tilde ~ at @ sharp # dollar sign $ percent sign % caret ^ ampersand & asterisk *]]


=== Look-alike fakery not good ===

[[tag:UXN]]

Some web.posts suggest using Unicode characters that have the same visual appearance as a character that is lost in the name-->URL transformation.
E.g. a true unicode hyphen instead of the standard ASCI minus hyphen that this wiki converts to space when going from URL-->name.

This is better than nothing, but still not ideal:
* typing such names is difficult
* the user may not know about the alternate character, and may therefore search for the wrong character
* plus, such visual mappings have been a copious source of security issues


