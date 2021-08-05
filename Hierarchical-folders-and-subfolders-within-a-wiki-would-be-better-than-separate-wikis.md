I have said it many times:

I wish that I were using a wiki that had hierarchy, directories and folders and subfolders, like a file system.

Many if not most wikis do not have such hierarchy - they just have a flat set of pages. 
Some wikis have separate name spaces, but only one level of hierarchy.

Although one can establish naming conventions 
like separating "path elements" by syntax like / or :: 
even if not reported by underlying storage like a file system
this is not at all satisfactory
* if it does not allow simple short Relatives names to be you
* and even if it provides namespaces, if the manager of the facility must look at a flat undifferentiated mass of pages

Hierarchy is about managing the namespace. Permitting short relative names. Facilitating management of groups, folders and subtrees.
And providing a convenient place for permissions and access controls.

---

I'm staring at a perfect example right now:

I started with the current https://github.com/AndyGlew/HFIM-BS/wiki.

But I am creating the https://github.com/AndyGlew/SW-HW-notes-and-reviews/wiki.

The two are very much related. The former is more abstract, the latter more detailed.

Discussions starting as notes about particular software products will often evolve to become more abstract.
It should be possible to have short relative links between these detailed and abstract wiki pages.

However, because they are being put in separate repo+wikis, short relative name cannot be used. 
At least not on GitHub.
At least not for many of the wiki syntax is supported by GitHub, which do not understand the notion of
having a compact wiki style link outside of the current wiki.
The underlying HTML links support relative links <A href="../../SW-HW-notes-and-reviews/wiki">../../SW-HW-notes-and-reviews/wiki</A>.
Some wiki/markdown syntaxes allow HTML links, to be used, but many do not.
And even here, You can't use the natural syntax ../sibling, for such "sibling" wikis.
Must instead traverse ../.. to the grandparent, o that what should be a sibling looks more like am uncle or aunt. 

---

See:
* [[Q: What should relative links be relative to]]

[[Aside/In-passing]]:
* [[Object names should support all characters and symbols]] - especially question marks!!!
