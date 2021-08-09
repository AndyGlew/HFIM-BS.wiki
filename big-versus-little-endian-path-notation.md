Most of us are familiar with "Big Endian"  path notation:
* root / step1 / step2 / ... / stepN
* root / step1 / step2 / ... / stepN / ... / leaf

I find it often  pleasant to reverse this with a "Little Endian" path notation:

* leaf \ ... \ stepN \ ... \ step2 \ step1 \ root 
* stepN \ ... \ step2 \ step1 \ root 

i.e. using  forward slash / as the  big endian path separator,
and  backward slash \  as the little endian packed separator.

alternate notation: > and <  as the big and little endian path separators respectively
* root > ... > leaf
* leaf < ... < root

--

See also:

[[path notation for generic graph]]