some systems use cryptographic ashes as the unique identifiers. Advantage: this is inherently and integrity check. 

Disadvantage: every version of an object really has a different unique identifier. While you can trace the evolution of versions of a file, you were doing that, a trace.

in a single user trusted system integrity is much less of a concern. We don’t need to worry about people trying to forge unique identifiers

In a multi user system or a system with different privileges of beans, and some since we do need to worry about a malicious user forging a Version of the document, representing it as associated with a given unique identifier

this implies that the association of a UID and valid versions of the document be preserved. WLOG we can represent this as tuples (uid,contentHashOfVersion)

since there can be many versions of a document, many such tuples. probably arranged in some directed graph corresponding to edit history.

Any such data structure, from individual to (uid,contentHashOfVersion)
can itself be integrity checked

note: I want the unique ID to be separate from the constant hash, because I want to have the most-recent Dash editor 


concept of two different objects having exactly the same content.

we can talk about hashes over the contact, and hashes Over data structures that involve do you need IDs and the lower level contact hashes

…. Man, dictating this is a real hassle…

Unique ids and content hashes are separate concepts, but may be stored together in the same filesystem object. which may itself have its own integrity code. (Tortoises all around). (tbd: illuminating redundant hashes)

so much for hash is used for integrity checks

now Combine with signatures. Necessarily of the form
Most recent editor ID/public key, document unique ID, content hash, signed by the most recent editor

we have already discussed Hal the unique identifier for a document may be associated with multiple versions of the document. With the implicit understanding that there is a latest version, and an Authority diversion at any point in time. That understanding is insufficient

In a multi user system timer a document unique ID may be associated with multiple versions signed by different users. Not all of them are necessarily trusted. there needs to be a choosing policy.

once again, multi user considerations reflect back onto single-user. Even a single user may have multiple fort or diverse versions of the same document, associated with the same document unique ID. There is a choosing function. History is obviously part of such a choosing function, but in the presence of 14 there may be multiple valid copies to be merged.

when a link target a particular document unique identifier, there may be multiple potential target versions, possibly from multiple users. 

just like I want there to be a particular version number associatable with any document uniq ID.  so a reference may be made to the latest and greatest version of a document unique ID, a particular version, or A set of several possible candidates, possibly produced by multiple users.

which is quite similar to what happens when a document it’s self is split, not by unfrosted users, but into separate conceptual topics. The old unique ID my map to two new different unique IDs, or me map to the original unique ID with a new version number and a new unique ID that points back to the parent read average version, allowing such tracking as objects split (and potential merge)

…

This looks doable. Handling both integrity hashes and attestation signatures, in a world where unique IDs are essentially random numbers not directly drive from content.

But for my shorter term goals, I don’t really need to worry about this too much, so I can just talk about unique IDs omit the integrity/hash/signature considerations, in the interest of reducing verbiage

—-


let me try to get some terminology:

objects are associated with supposedly unique identifiers

different objects with different object unique identifiers  can have exactly the same content

there may be multiple instances or versions of any given object, All associated with the same object unique identifier

these instances/versions will probably usually have different content, but occasionally will have the same. E.g. original, edited, reverted to original

some of these instances will be organized into version history graphs, not necessarily fully connected.

simplest case is when there is one and only one object instance/version valid at any particular time or point in history.

but it can also happen that multiple instances will be candidates for the preferred or authoritative the version I have any particular point in time

while I centralized HFIM system may have a single concept of preferred/authoritative version, in a D centralized system different users may have different preferences.

A reference to an object may be to a particular instance, or to any of the valid instances at any point in time, disambiguated


these considerations are very similar to the mercurial DVCS’s concept of multiple heads

