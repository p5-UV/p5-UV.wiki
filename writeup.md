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

1. The first reason is, or should be, obvious. Given any ```uv_loop_t *loop``` we should be able to access our meta-data struct ```loop_data_t *data_ptr``` via ```data_ptr = (loop_data_t *)(loop->data)```.
1. The second is a bit more opaque. We sometimes need to return the very object reference we're working with. This happens in callbacks when we provide the invocant, etc. In these situations, we can't rely on the built-in ```T_PTROBJ``` as it re-calculates the ```newSViv(PTR2IV(loop))``` pattern and generates a different pointer object reference. Sameness is required in these situations, so we control it by storing our own. We return this as the invocant via: ```return SvREFCNT_inc( (SV *)(data_ptr->self) );```
