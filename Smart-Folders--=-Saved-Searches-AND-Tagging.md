It is of course highly desirable to be able to save searches.  Especially complicated searches, that are a pain to reenter..

And as mentioned in [[Organizing Email Saved Searches]],  it is a really good idea to be able to  organize such saved searches 
* not just as a flat list,
* nor just as  a tree structured list with indentation and hiding of subtrees
* but potentially also as tables -  where the rows and columns of the table correspond to parameters of the saved search

We can progress beyond simple "saved searches"
to  "smart folder" objects in a GUI as follows

* reading / display: 
** the "smart folder"  when opened shows the messages that match the  saved search criteria
** when  unopened, the smart folder might display the   unread/total message counts satisfying the saved search criteria
***  real-time update of message counts may be a pain, so stale values may be acceptable,  with a mechanism to update

* active:  when  messages are dragged onto a "smart folder" icon or other GUI object
** tag(s)  associated with such a smart folder would be applied to the message

e.g. one might have a  smart folder that  searches for one and only one tag
*  reading/display =>  obviously messages with that tag
*  dragging messages to the smart folder => apply the tag

e.g. one might have a  smart folder that  searches for AND  combination of tags
*  reading/display =>  obviously messages with  all of those tags
*  dragging messages to the smart folder => apply  all of those tags

e.g. one might have a  smart folder that  searches for OR combination of tags
*  reading/display =>  obviously messages with  at least one of those tags
*  dragging messages to the smart folder => ??
** DO NOT:  apply all of the tags
** DO:  gives the user the option of specifying which tag(s)  to apply
***  if the user declines,  error (unless there is some reasonable default)


e.g. a  smart folder that searches for a tag OR a non-tag
* e.g. search for all messages from:an-email-address-of-John-Doe OR tag:from-John-Doe
**  e.g. if John Doe sends any mail address from his wife's email account, saying "I'm borrowing Jane's phone to send this" 
* dragging messages  to such a folder  that does not match the nontax search obviously  can apply the tag

e.g. one might have a  smart folder that is just a saved search  for something that is not a tag 
* e.g. search for all messages from:sender-name
* dragging messages to  such a search that only smart folder  
** obviously not very useful  and should be failed, since there is no tag to apply
**  but this might be an occasion to create a new tag

e.g.  smart folder search: AND(non-tag,tag) 
**  dragging a message that already satisfies the non-tag search obviously just applies the tag
**  dragging a message that does not satisfy the non-tag part
***  obviously should be failed if/since there is no tag to apply
***  but this might be an occasion to create a new top level OR-tag
**** smart folder search  possibilities:
***** OR(tag',AND(non-tag,tag))
***** AND(OR(new tag, non-tag),tag))

In such a world,  many "smart folders" would correspond to  the OR  combination of a non-tag and a tag search.
Such OR-combionation tags  extend the non-tag searches  to handle cases  where a simple search using data inside the  message headers is not sufficient.

Note  that in general there may be  multiple tag-extension for search criterion. This is not extension, but contraction

In such a system we  would almost certainly want not just to combine tag and non-tag searches 
-  we would want to provide logical combinations of the  saved/smart folder searches,  to take into account the tags that  are applied to "extend".

I.e.  saved search folders should be usable as sub expressions of other searches.













e.g. one might have a  smart folder that is just a saved search:
*  search for all messages from:some-address
*  the reading/display behavior can obviously be satisfied


