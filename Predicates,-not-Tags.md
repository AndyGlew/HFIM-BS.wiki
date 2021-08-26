Imagine that I am using I am using a [[pseudo-folder]] or tabular  interface for tags,  for my email.

For example, I might want to have "folders"  with read and unread counts visible, either in a tree or in a table,  with different  age ranges,
for  of the mailing list that I try to monitor.

E.g. all riscv.org email, and also TG lists like tech-cmos@riscv.org or tech-virt-mem@riscv.org.

It is straightforward to  have rules that apply tags to  email as it is received, or after-the-fact.

But for the most part it is unnecessary to do so. Searching on the list name  is just as good, and less work to maintain.

Except...  sometimes discussions that are related to RISC-V  virtual memory do not occur on the virtual memory mailing list.  but I nevertheless want  to classify them as "topic RISC-V  virtual memory", if not  from the actual mailing list.

I would like to be able to easily find all  email related to RISC-V virtual memory
*  either,  automatically, from the virtual memory mailing list
*  or manually classified by me applying a tag.

I.e. tags are not the endpoint. Tags are just  an extension for searching,  or when the automatic searching is not good enough and you just need  classify it  manually.

The concept "topic RISC-V  virtual memory"  good not be implemented solely by tags, nor solely by queries on email addresses or content.

The concept "topic RISC-V  virtual memory" is a  PREDICATE function  that is computed by
*  stored tags
*  as well as searches like email addresses

The HFIM  system should make such predicates first-class.

[[Saved Search Folders]]  are in some ways predicates,  but usually are not first-class in most email systems.  you typically cannot have  a saved search folder be expressed as operations on other saved search folders.

It is highly desirable, i.e. natural, for there to be a manually applied tag associated with every predicate.   or the examples noted above, where a simple query on username or email address is not sufficient, and occasionally you need to manually apply a tag.

But more:   it is also desirable for there to be [[anti-tags]].    a predicate is a search or other query.  but sometimes a predicate will pick up off positives. An anti-tag is metadata that indicates that it should not be included in the corresponding predicate.
*  how many times have you done a search, and seeing the same items over and over again that you know you need to  ignore?
*  an anti-tag is a way of remembering  such false positive so that they don't bother you again.

---

[[pseudo-folder UI for tag/predicates]]

Predicates are depicted as [[pseudo-folder]]s.

If you drag and drop an item to a pseudo-folder  associated with a single predicate,  and that item is not naturally found by the function/query/search,  you automatically add  the tag associated with the predicate  to the item

If you drag and drop an item out of such a pseudo-folder  associated with a single predicate, you apply the anti-tag,  or remove the tag if it was manually applied

If  you drag-and-drop an item that has the anti-tag in, you remove the anti-tag. And so on.

--

Dragging items into a pseudo-folder associated with an OR of multiple predicates  might require the user to choose which positive tag to apply.

Dragging items into a pseudo-folder associated with an AND of multiple predicates  naturally requires applying all of the tags  that are not mapped by the component predicate functions.

Conversely for removing items, choosing anti-tags if necessary, or applying multiple anti-tags.

--

I must admit that I only recently came to this realization that we want [[Predicates, not Tags]].   for much of my discussion of things like pseudo-folder interfaces for HFIM  will just talk about tags, when  it should be generalized to talk about predicates.   for the most part the mapping is natural.

---

DESIGN  PRINCIPLE:
*  we don't want the user to have to mess around with tags all the time
*  but we do want the user to be able to use tags when  other mechanisms do not work

---

Predicates  solve some of the important problems with tagging over the long-term. such as [[terminology evolves,  and tags must also]].
Predicates can be age classified.

= [[Ownership, Tags, and Predicates]] =

One way in which tags and predicates differ may be in “ownership”, or where they are administered