For a loop, we'll be dealing with two C structures as described below:

```
+-----------------------+          +-----------------------+
|    uv_loop_t          | <----    |    loop_data_t        |
+-----------------------+    --\-> +-----------------------+
|    ...                |   /   --*| SV *self              |
|    ...                |  /       | SV *user_data         |
|    ...                | |        | SV *on_walk           |
|    ...                | |        | int is_default        |
|    void *data         | *        | PerlInterpreter *perl |
+-----------------------+          +-----------------------+
```

Given any of the following scenarios:

```perl
# non-default loop:
my $loop = UV::Loop->new();
# default loop (singleton):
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

Now that we understand that part, let's explain how we deal with the default loop singleton.
We store a global variable ```default_loop``` but we never use the variable directly, we use: ```get_loop_singleton(aTHX)```

```c
static uv_loop_t *default_loop;
static uv_loop_t* get_loop_singleton(pTHX)
{
    loop_data_t *data_ptr;
    /*
       if we don't yet have the default loop, or it has been destroyed, let's
       ask libuv to give us a new one and set it up.
    */
    if (!default_loop) {
        default_loop = uv_default_loop();
        if (!default_loop) {
            croak("Error getting a new default loop");
        }
        data_ptr = (loop_data_t *)malloc(sizeof(loop_data_t));
        if (!data_ptr) {
            croak("Cannot allocate space for loop data.");
        }
        data_ptr->self = sv_bless(
            newRV_noinc(newSViv(PTR2IV(default_loop))),
            gv_stashsv(newSVpv("UV::Loop", 8), GV_ADD)
        );
        data_ptr->is_default = 1;
        data_ptr->user_data = NULL;
        data_ptr->on_walk = NULL;
        default_loop->data = data_ptr;
    }
    return default_loop;
}
```

Later on, in our actual XS Perl bindings, we provide the singleton object to the Perl ```UV::``` namespace via:

```c
MODULE = UV             PACKAGE = UV            PREFIX = p5uv_

PROTOTYPES: ENABLE

SV *p5uv_loop(...)
    ALIAS:
        UV::default_loop = 1
    PPCODE:
        uv_loop_t *loop = get_loop_singleton(aTHX);
        loop_data_t *data_ptr = (loop_data_t *)(loop->data);
        PERL_UNUSED_VAR(ix);
        if (loop && data_ptr && SvROK(data_ptr->self)) {
            PUSHs(SvREFCNT_inc((SV *)(data_ptr->self)));
        }
        else {
            croak("Cannot get information about the default loop");
            PUSHs(sv_newmortal());
        }
```

And we repeat ourselves for the ```UV::Loop``` namespace:

```c
MODULE = UV             PACKAGE = UV::Loop      PREFIX = p5uv_loop_

PROTOTYPES: ENABLE

SV *p5uv_loop_default(...)
    ALIAS:
        UV::Loop::default_loop = 1
    PPCODE:
        uv_loop_t *loop = get_loop_singleton(aTHX);
        loop_data_t *data_ptr = (loop_data_t *)(loop->data);
        PERL_UNUSED_VAR(ix);
        if (loop && data_ptr && SvROK(data_ptr->self)) {
            PUSHs(SvREFCNT_inc((SV *)(data_ptr->self)));
        }
        else {
            croak("Cannot get information about the default loop");
            PUSHs(sv_newmortal());
        }
```
