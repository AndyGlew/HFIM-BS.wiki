One way in which tags and predicates differ may be an ownership, or where they are administered

Wwe typically think of tags as being properties of the object. E.g. when you are looking at the object browser or editor, you see the tags being applied to the object.

where is predicates, Queries, or search functions are typically administer separately.

Furthermore, in a multiuser environment, like the web, any user could write his own searches, but it would probably be a security hole if any user could apply tags objects that he does not own or have privilege for.

From a single use your point of view, this maybe just a question of UI: if the user has a pool Of queries/searches/predicates, it would be reasonable, In an object browser/editor, to show which queries are valid for an object as well as which tags have been manually applied

But in a multiuser environment, apart from the security implications, there might simply be the question of scale: e.g. on the web, if there are a large number of users, geographically separated, it would be unreasonable to have to go and search them all to find out which of their predicates  apply to an object

this suggests that from the object owner’s point of you the tags that the owner has applied and a set of predicates, some of which are owned by the owner, and some of which may be provided by others, will be displayed in the object browser/Editor

obviously this would be constrained by permissions. If person a has a predicate/query/search, he has to give the right to person be to look at it, or to attach it to a browser/editor view of object

this is not just in multiuser consideration: the object owner may similarly wish to divide his predicates into those that are automatically displayed and those that are not. This might even be specified on a per object basis. (Especially desirable yes tag/products are organized hierarchically: one might only want to display the leaf tag/predicate and not all of the “enclosing“ or linked tag/predicates)

observe: jumping between single-user and multiuser considerations: often a multiuser consideration applies to a single use or consideration, even if not considered at first glance

so much for predicate/query/searches. What about tags and ownership?

As discussed in [[Predicate, not Tags]] tags and predicates are dual. tags are just used to extend predicate/query/searches manually. If so why should there be this distinction in ownership/place were administered? Above already argues that it should be possible to administer or review  predicates both at the object or separately. What about tags?

we naturally think of tags being administered or viewed at the object. Although obviously if we can search all objects that have a tag and edit that tag, that is a separate administration.

but what about having a user applying a tag to an object that he does not own? again, obviously a security hole… but IMHO [[Security holes need privilege if feature desirable, not prohibition]].

so there should be a privilege that controls whether a user can apply a tag to an object he does not own. A tag that is visible to most browsers/users

what about a user applying a tag to an object that he does not have the “tag and object“ privilege for? Put another way: the user is just trying to manually extend predicate functions that he has privilege for.

if we consider tags not to be properties of an object, but members of a relationship or mapping between objects and tags, then a user can create his own such mapping and use it. I.e. a user can create his own object/tag mapping in his own such mapping relation table, and then view it in his own object editor/browser

Open paren or if we wish we can imagine that there is a global such object/tag relation lash mapping table, and that users have particular rights entries. but although this might be conceptual, it is clumsy and inconvenient and has its own security problems. I.e. who can edit a mapping object/tag in such a table…)

so colon users can define collections of predicate functions/query/searches, and relations/Maps between objects and tags. All of these things are themselves objects: predicate functions are objects, tags are objects, pools of predicate functions are objects, and objects/tag relational mass or objects.

it’s objects, all the way down! :-)

obviously we need ((unique identifiers]] for such objects.

and unique identifiers have their own privilege/ownership issues.

see [[Unique identifier ownership & privilege issues]]

See also: [[acronym for unique identifiers versus user IDs]]
