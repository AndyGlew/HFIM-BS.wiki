Unfortunately, this GitHub wiki maps character + name in user link `[[A+B=C]]` to `A-B%3DC` in page URL,
and then to `A B=C` in actual page title.  I.e. the transformation is not reversible, and the page title produced is misleading. 

---

See [[Object-names-should-support-all-characters-and-symbols]]

[[tag:#UXN]] Fortunately this GitHub wiki supports question mark and colon many other characters in wiki page names.

Unfortunately, this GitHub wiki does not preserve all special characters in page names.

See: example of this GitHub wiki's handling of 
<A href="https://github.com/AndyGlew/HFIM-BS/wiki/Special-characters-in-page-name:-comma-,-period-.-slash---backslash-%5C-lt---gt---question-mark-%3F-exclamation-mark-!-colon-:-semicolon-;-quote-'-%22-braces-%7B%7D-brackets-%5B%5D-parens-()-pipe-%7C-plus---minus---underscore-_-backtick-%60-tilde-~-at-@-sharp-%23-dollar-sign-$-percent-sign-%25-caret-%5E-ampersand-&-asterisk-*">
Special characters in page name: comma , period . slash / backslash \ lt < gt > question mark ? exclamation mark ! colon : semicolon ; quote ' " braces {} brackets [] parens () pipe | plus + minus   underscore _ backtick ` tilde ~ at @ sharp # dollar sign $ percent sign % caret ^ ampersand & asterisk *
</A>

For example, this GitHub wiki converts characters like colon ":" to %3A, which is reversible.
But unfortunately it converts blank spaces and also "<>+" to "-", which are not reversible.

