# LOOPS

[Loops](http://docs.libuv.org/en/v1.x/loop.html) will be the basic UV structure we'll deal with. We need to be able to traverse from the Perl hashref-based object the users interact with down to the UV loop structure and back. This can get complicated to think about, especially since we'll be dealing with the possibility of threads and multiple loops.

How do we keep up with thread-safety? We'll store some meta-data about our UV loop in a structure of our own making:

```c
typedef struct loop_data_s {
    SV* obj_ref;
    uv_loop_t* loop;
#ifdef USE_ITHREADS
    perl_mutex count_mutex;
    perl_mutex data_mutex;
    PerlInterpreter* owner;
    perl_cond cond;
    int count;
#endif
} loop_data_t;
```

My guess is that users will be dealing with the default loop structure 99% of the time, but there does exist a way to generate a non-default loop if you need to loop in another thread or something. Having two loops in the same thread is... pointless.

Each individual loop should only be acted upon within the [same thread in which it was created](https://github.com/libuv/help/issues/17).

## PERL TO C

Given that above, if we start with a Perl object:

```perl
package UV::Loop;
sub new {
    my $self = bless {}, shift;
    return $self;
}
```

We now seemingly have no way to know what C ```uv_loop_t``` structure this is making use of. We'll be tying our meta-data structure ```loop_data_t``` into our Perl object using [magic](https://perldoc.perl.org/perlguts.html#Magic-Variables). The magic will keep the underlying meta-data structure completely hidden from the Perl code's viewpoint. When we call an object method that needs to know about the C structure, we'll get the ```loop_data_t``` structure from that object's magic, and from that structure, we'll be able to access the ```uv_loop_t``` structure if we need to.

If this sounds crazy, that's because it is.

## C TO PERL

Going the opposite direction, from the ```uv_loop_t``` structure back to the Perl object is also a bit complex. The ```uv_loop_t``` structure provides us with a usable ```void *data``` [data member](http://docs.libuv.org/en/v1.x/loop.html#c.uv_loop_t.data). This void pointer is guaranteed not to be used by libuv and thus we're free to abuse it to store a reference to our Perl object.

```
uv_loop_t->data   --->  Perl obj ---->  loop_data_t in magic
   ^                                            |
   |                                            |
   ---------------------------------------- loop_data_t->loop
```
