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

```ASCII
+-----------------------+          +-----------------------------+
|    uv_loop_t          | <----    |    loop_data_t              |
+-----------------------+    --\-> +-----------------------------+
|    ...                |   /   --*| SV *self                    |
|    ...                |  /       | SV *user_data               |
|    ...                | |        | SV *_on_walk                |
|    void *data         | *        | int is_default              |
+-----------------------+          +-----------------------------+
```

So, now you're wondering why we'd bother linking the two
