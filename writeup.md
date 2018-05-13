# LOOPS

Loops will be the basic object we're dealing with. My guess is that users will be dealing with the default loop structure 99% of the time, but there does exist a way to generate a non-default loop if you need to loop in another thread or something.

Let's start by breaking down the structures behind the loop object.

## TWO STRUCTURES

For a loop, we'll be dealing with two C structures as described below:

```
  defined in libUV                    our meta-data
+-----------------------+          +-----------------------+
|    uv_loop_t          | <----    |    loop_data_t        |
+-----------------------+    --\-> +-----------------------+
|    ...                |   /   --*| SV *self  (weak?)     |
|    ...                |  /       | SV *user_data         |
|    ...                | |        | SV *on_walk           |
|    ...                | |        | int is_default        |
|    void *data         | *        |                       |
+-----------------------+          +-----------------------+
```

### TWO-WAY LINK

So, now you're wondering why we'd bother with a reference to each structure from the other in such a way.

1. The first reason is, or should be, obvious. Given any ```uv_loop_t *loop``` we should be able to access our meta-data struct ```loop_data_t *data_ptr``` via ```data_ptr = (loop_data_t *)(loop->data)```.
1. The second is a bit more opaque. We sometimes need to return the very object reference we're working with. This happens in callbacks when we provide the invocant, etc. In these situations, we can't rely on the built-in ```T_PTROBJ``` as it re-calculates the ```newSViv(PTR2IV(loop))``` pattern and generates a different pointer object reference. Sameness is required in these situations, so we control it by storing our own. We return this as the invocant via: ```return SvREFCNT_inc( (SV *)(data_ptr->self) );```

## C TO PERL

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
data_ptr->self = newSV(0);
sv_setref_pv(data_ptr->self, "UV::Loop", loop);
loop->data = data_ptr;
```

## SCOPES

The difference between the singleton (default loop) and the constructor
(non- default) loops will be that we push the singleton object onto the stack
and it's not destructed until the end of the application. New non-default
loops should be mortal and should destruct when their scope exits.

## DEFAULT LOOP SINGLETON

We store a global variable ```_default_loop``` but we never use the variable directly, we use: ```loop_singleton(aTHX)```

```c
static uv_loop_t *_default_loop = NULL;
static int loop_complete(pTHX_ const uv_loop_t *loop)
{
    /*
        Reasons a loop isn't complete:
            !loop
            !loop->data || !((loop_data_t *)(loop->data))
            !SvOK((SV *)((loop_data_t *)(loop->data)))
    */
    if (!loop) return 0;
    if (!loop->data) return 0;
    /* now make sure the structures are good */
    if (!((loop_data_t *)(loop->data))) return 0;
    if (!SvOK((SV *)((loop_data_t *)(loop->data)))) return 0;
    return 1;
}
static loop_data_t *loop_data_init(pTHX)
{
    loop_data_t *data_ptr;
    Newx(data_ptr, 1, loop_data_t);
    if (NULL == data_ptr) {
        Perl_croak(aTHX_ "Unable to allocate space for loop metadata");
    }
    data_ptr->is_default = 0;
    data_ptr->user_data = NULL; /* undef */
    data_ptr->on_walk = NULL; /* undef */
    data_ptr->self = NULL; /* undef */
    return data_ptr;
}
static uv_loop_t *loop_singleton(pTHX)
{
    loop_data_t *data_ptr;
    if (loop_complete(aTHX_ _default_loop)) {
        return _default_loop;
    }

    /* We either don't have a good loop, or we have one without data */
    data_ptr = loop_data_init(aTHX);
    _default_loop = uv_default_loop();
    if (!_default_loop) {
        Safefree(data_ptr);
        croak("Error getting a new default loop");
    }
    _default_loop->data = NULL;
    data_ptr->self = newSV(0);
    sv_setref_pv(data_ptr->self, "UV::Loop", _default_loop);
    data_ptr->is_default = 1;
    _default_loop->data = data_ptr;
    return _default_loop;
}
```

### UV:: NAMESPACE ACCESSORS

Later on, in our actual XS Perl bindings, we provide the singleton object to the Perl ```UV::``` namespace via:

```c
MODULE = UV             PACKAGE = UV            PREFIX = p5uv_

PROTOTYPES: ENABLE

SV *p5uv_loop(...)
    ALIAS:
        UV::default_loop = 1
    CODE:
    {
        uv_loop_t *loop = loop_singleton(aTHX);
        PERL_UNUSED_VAR(ix);
        RETVAL = newSVsv(((loop_data_t *)(loop->data))->self);
    }
    OUTPUT:
    RETVAL
```

### UV::Loop NAMESPACE ACCESSORS

And we repeat ourselves for the ```UV::Loop``` namespace:

```c
MODULE = UV             PACKAGE = UV::Loop      PREFIX = p5uv_loop_

PROTOTYPES: ENABLE

SV *p5uv_loop_default(...)
    ALIAS:
        UV::Loop::default_loop = 1
    CODE:
    {
        uv_loop_t *loop = loop_singleton(aTHX);
        PERL_UNUSED_VAR(ix);
        RETVAL = newSVsv(((loop_data_t *)(loop->data))->self);
    }
    OUTPUT:
    RETVAL
```
