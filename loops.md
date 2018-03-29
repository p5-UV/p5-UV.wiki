# loops

libUV loops provide a way to attach data to a loop via a ```void pointer``` data member called ```data```.

This means we can create our own structure and store meta-data about the loop that we care about in that structure and stuff a pointer to the structure in that data member.

It will look something like this:

[[images/loop_straight_c.png]]
