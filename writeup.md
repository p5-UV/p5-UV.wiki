For a loop, we'll be dealing with two C structures as described below:

```ascii
+-----------------------+          +-----------------------------+
|    uv_loop_t          | <----    |    loop_data_t              |
+-----------------------+    --\-> +-----------------------------+
|    ...                |   /   --*| SV *self                    |
|    ...                |  /       | SV *user_data               |
|    ...                | |        | SV *_on_walk                |
|    void *data         | *        | int is_default              |
+-----------------------+          +-----------------------------+
```

Given any of the following scenarios:

```perl
# non-default loop:
my $loop = UV::Loop->new();
# default loop:
my $loop = UV::default_loop();
my $loop = UV::loop();
my $loop = UV::Loop->default();
my $loop = UV::Loop->default_loop();
```

The variable ```$loop``` will be a blessed reference to a C pointer object.
That object is the ```uv_loop_t``` object. It is generated via:

```c
uv_loop_t *loop;
loop_data_t *data_ptr;
/*
   The allocation and initialization of that loop is based on if it's the
   default singleton being requested or another loop entirely.
   The data_ptr may already exist in the case of the default loop. Otherwise
   we'll allocate space and initialize here...
   Let's assume both structs have been setup correctly.
*/
data_ptr->self = sv_bless(
    newRV_noinc(newSViv(PTR2IV(loop))),
    gv_stashsv(classname, GV_ADD)
);
loop->data = data_ptr;
```

So, now you're wondering why we'd bother with a reference to each structure
from the other in such a way.

Given any ```uv_loop_t *loop``` we should be able to access our meta-data
struct ```loop_data_t *data_ptr``` via ```data_ptr = (loop_data_t *)(loop->data)```.

Given any ```loop_data_t *data_ptr``` we should be able to return the Perl
blessed pointer object back to the user (sameness is required for providing
the proper invocant to callbacks, etc.). We provide that back to the user as
a reference: ```return SvREFCNT_inc( (SV *)(data_ptr->self) );```
