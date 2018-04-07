# loops

libUV loops provide a way to attach data to a loop via a ```void pointer``` data member called ```data```.

This means we can create our own structure and store meta-data about the loop that we care about in that structure and stuff a pointer to the structure in that data member.

It will look something like this:

[[images/loop_straight_C.png]]

Here's the documentation for our [loop data structure](loop-data-C)

# Table of Contents

* [Attributes](#attributes)
  * [data](#data)
* [Constructors](#constructors)
  * [loop_new](#loop_new)
* [Callbacks](#callbacks)
  * [loop_walk_cb](#loop_walk_cb)
  * [loop_walk_close_cb](#loop_walk_close_cb)
* [Functions](#functions)
  * [loop_close](#loop_close)

# Attributes

Our loop structure has the following attributes:

## data

```c
loop_data_t *data_ptr = (loop_data_t *)(loop->data);

```

This attribute is a ```void *``` pointer as seen in the diagram above. This allows us to store whatever we like to keep along with the loop structure. We store a [loop_data_t *](loop-data-C) structure.

# Constructors

Yes, I know. This is C and we don't have OO in C. However, handling the creation and initialization in one function seemed like a good idea and to call such a function a constructor is what I wanted to do, so get over it. :)

## loop_new

```c
/* Start us off with a non-default loop */
uv_loop_t *loop = loop_new(aTHX_ newSVpv("UV::Loop", 8), 0);
/* Start us off with a default loop */
uv_loop_t *loop = loop_new(aTHX_ newSVpv("UV::Loop", 8), 1);

/* uv_loop_t * loop_new(pTHX_ SV *class, int want_default) */
```

This function creates a new ```uv_loop_t``` pointer or grabs the current ```uv_default_loop```. It ensures there's a new [loop_data_t *](loop-data-C) pointer and makes sure it's in the [data](#data) attribute.

# Callbacks

Callback functions can be added to from the Perl end of things using the ```->on(foo => sub {say "bar"})``` syntax. Our loop structure makes use of the following callback functions:

## loop_walk_cb

```c
loop_data_t *data_ptr = loop_data(loop);
SV **callback = hv_fetchs(data_ptr->callbacks, "on_walk", FALSE);

SV *cb = NULL;
if (callback && SvOK(*callback)) cb = *callback;

uv_walk(loop, loop_walk_cb, (void *)cb);
```

Use our callback function when the loop should walk over its handles. This function will call provide the current ```UV::Handle``` object to the callback from Perl if we've provided one and allow us to perform a task at that point in time on the Handle provided.

## loop_walk_close_cb

```c
/* call this to destroy a loop object. only call it at GC time for the loop or on loop->close */
void loop_destroy(uv_loop_t *loop)
{
    loop_data_t *data_ptr;
    if (!loop) return;
    data_ptr = (loop_data_t *)(loop->data);
    if (data_ptr) {
        /* 1. the default loop shouldn't be freed by destroying it's perl loop object */
        /* 2. not doing so helps avoid many global destruction bugs in perl, too */
        if (data_ptr->is_default) {
            if (PL_dirty) {
                if (0 != uv_loop_alive(loop)) {
                    uv_walk(loop, loop_walk_close_cb, NULL);
                    uv_run(loop, UV_RUN_DEFAULT);
                    uv_loop_close(loop);
                }
                loop_data_destroy(aTHX_ data_ptr);
                loop->data = NULL;
            }
        }
        else {
            if (0 != uv_loop_alive(loop)) {
                uv_walk(loop, loop_walk_close_cb, NULL);
                uv_run(loop, UV_RUN_DEFAULT);
                uv_loop_close(loop);
            }
            loop_data_destroy(aTHX_ data_ptr);
            loop->data = NULL;
            Safefree(loop);
        }
    }
}
```

Closing or destroying a loop object leave things in a broken state. We mustn't do that willy-nilly. Instead, when destroying or closing a loop, we should walk that loop and close out all of its referenced ```UV::Handle``` objects first. That way, when we destroy the loop, there aren't any dangling bits left behind.

This particular version of the ```walk``` event will not worry about our normal walk event callback because we aren't really performing that task in earnest. We are solely walking the loop to close the loop and the loop offers no such close event.

# functions

Loops are funny things. There are many ways to upset a ```UV::Loop``` object, especially since we're battling with Perl garbage collection and C data structures. Normalizing some of those prickly bits out into nicer functions allows Perl developers not to have to be as concerned about the sharp corners as they've been mitigated ahead of time in our overridden function calls:

## loop_close

```c
int p5uv_loop_close(uv_loop_t *loop)
    CODE:
        int res = UV_EBUSY;
        loop_data_t *data_ptr = loop_data(loop);
        if (loop && data_ptr) {
            res = uv_loop_close(loop);
            if (res == 0) {
                loop->data = NULL;
                data_ptr->closed = 1;
                if (data_ptr->is_default) {
                    default_loop = NULL;
                }
                loop_data_destroy(data_ptr);
            }
        }
        RETVAL = res;
    OUTPUT:
    RETVAL

```

Closing a loop causes the UV library to basically get rid of any pertinent data for the given loop. Once a loop is closed, you can't do anything else to it because it's no longer really a loop anymore. On a non-default loop, this does not ```free``` the structure, but on a default loop, it also handles the memory for you. You should not attempt to ```free``` a default loop.

So, when we close a loop, we must give the rest of the functions a way to know that the loop is closed and no longer usable. We should clear up and free the ```loop_data_t``` object. When we do this, any subsequent loop function called will try first to see if the loop is closed. If it can't find the ```loop_data_t``` object, then it knows the loop is closed. If it's the default loop, we need to null out the ```default_loop``` singleton object we keep around so that it will get re-generated on the next default loop call. Craziness here lies.
