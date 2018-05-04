# LOOPS DESTRUCTING UNTIMELY

The building of loops is more or less described [in this writeup](writeup).

The difference I want to discuss here is for non-default loops. With non-default loops, we don't use the singleton default loop and these loops should die with the Perl object goes out of scope. However, I'm building them incorrectly somehow and they don't destruct until Perl exits (much like the default loop).

## HOW THEY'RE MADE

Much like the default loop, but we have to allocate space and then use the ```uv_loop_init``` function rather than the simpler method of just calling the ```uv_default_loop``` function which handles space allocation for us.

```c
static loop_data_t *loop_data_init(pTHX)
{
    loop_data_t *data_ptr;
    Newx(data_ptr, 1, loop_data_t);
    if (NULL == data_ptr) {
        croak("Unable to allocate space for loop metadata");
    }
    data_ptr->is_default = 0;
    data_ptr->user_data = newSV(0); /* undef */
    data_ptr->on_walk = newSV(0); /* undef */
    data_ptr->self = newSV(0); /* undef */
    return data_ptr;
}
static uv_loop_t *loop_init(pTHX_ const char *classname)
{
    int ret;
    uv_loop_t *loop;
    loop_data_t *data_ptr = loop_data_init(aTHX);
    if (!data_ptr) {
        croak("Error getting loop data");
    }
    Newx(loop, 1, uv_loop_t);
    if (NULL == loop) {
        Safefree(data_ptr);
        croak("Unable to allocate space for loop");
    }
    ret = uv_loop_init(loop);
    if (0 != ret) {
        Safefree(loop);
        croak("Error initializing loop (%i): %s", ret, uv_strerror(ret));
    }
    data_ptr->self = sv_bless(
        newRV_noinc(newSViv(PTR2IV(loop))),
        gv_stashpv(classname, GV_ADD)
    );
    loop->data = data_ptr;
    return loop;
}
```


## C TO PERL

Given the following scenario:

```perl
# non-default loop:
my $loop = UV::Loop->new();
```

The variable ```$loop``` will be a blessed reference to a C pointer object.
That object is the ```uv_loop_t``` object. I think I'm inadvertently adding it to the stack so it never gets cleaned up until the end.

### UV::Loop NAMESPACE CONSTRUCTOR

Here's where we construct the new object for Perl:

```c
MODULE = UV             PACKAGE = UV::Loop      PREFIX = p5uv_loop_

PROTOTYPES: ENABLE

SV *new(SV *class, ...)
    PREINIT:
        int iStack;
        const char* classname;
        const char* key;
        SV *val;
        uv_loop_t *loop;
        loop_data_t *data_ptr;
    PPCODE:
        if (sv_isobject(class)) {
            classname = sv_reftype(SvRV(class), 1);
        }
        else {
            if (!SvPOK(class))
                croak("Need an object or class name as first argument to the constructor.");
            classname = SvPV_nolen(class);
        }
        loop = loop_init(aTHX_ classname);
        data_ptr = (loop_data_t *)(loop->data);

        if (items > 1) {
            /* if @_ - 1 (for $class) is even: most compilers probably convert items % 2 into this, but just in case */
            if (items & 1) {
                for (iStack = 1; iStack < items; iStack += 2) {
                    key = SvPV_nolen(ST(iStack));
                    val = newSVsv(ST(iStack+1));
                    if (strEQ(key, "data")) {
                        data_ptr->user_data = val;
                    }
                    else if (strEQ(key, "on_walk")) {
                        if (SvTYPE(SvRV(ST(iStack+1))) == SVt_PVCV) {
                            data_ptr->on_walk = SvREFCNT_inc(ST(iStack+1));
                        }
                        else if (NULL == ST(iStack+1) || &PL_sv_undef == ST(iStack+1)) {
                            data_ptr->on_walk = newSV(0);
                        }
                        else {
                            warn("Invalid value. Events should be a code reference.");
                            data_ptr->on_walk = newSV(0);
                        }
                    }
                }
            } else {
                croak("Uneven number of arguments to constructor.");
            }
        }
        PUSHs((SV *)(data_ptr->self));
```

To see the timing of loop destruction, the destructor has some debug statements in it:

```c
void DESTROY(uv_loop_t *loop)
    INIT:
        loop_data_t *data_ptr;
    CODE:
        if (!loop || !loop->data) return;
        data_ptr = (loop_data_t *)(loop->data);
        if (data_ptr && data_ptr->self) {
            data_ptr->on_walk = NULL;
            data_ptr->user_data = NULL;
            data_ptr->self = NULL;
            loop->data = NULL;
            if (data_ptr->is_default) {
                DEBUG_PRINT("This is the default loop. Don't free\n");
            }
            else {
                DEBUG_PRINT("This isn't the default loop. FREE\n");
                Safefree(loop);
            }
            DEBUG_PRINT("Freeing the loop_data_t\n");
            Safefree(data_ptr);
        }
        else {
            DEBUG_PRINT("What happened to our self?!?\n");
        }
```

## MISBEHAVING TESTS

To see if I've done something wrong, I have a very simple test that should show the loop being cleaned up in a timely manner. However, it seems to show the loop being cleaned up at the end of the script's execution rather than the end of the scoped block.

```perl
use strict;
use warnings;

use Devel::Peek qw(Dump);
use Test::More;
use UV ();
use UV::Loop ();

diag("Testing loop death");
{
    my $loop = UV::Loop->new();
    isa_ok($loop, 'UV::Loop', 'got a loop');
    warn "Loop should die now";
}
warn "Loop should already be gone.";

done_testing();
```

The results of that test script are:

```log
$ perl -Mblib t/loop_destruct.t
# Testing loop death
ok 1 - 'got a loop' isa 'UV::Loop'
Loop should die now at t/loop_destruct.t line 14.
Loop should already be gone. at t/loop_destruct.t line 16.
1..1
C -- lib/UV.xs:189:XS_UV__Loop_DESTROY(): This isn't the default loop. FREE
C -- lib/UV.xs:192:XS_UV__Loop_DESTROY(): Freeing the loop_data_t
```

This is contrary to what I see when doing a simple Perl object with two subs, ```new``` and ```DESTROY```

```
$ perl foo.t 
New Foo at lib/Foo.pm line 9.
Should destroy foo here at foo.t line 9.
Destroy Foo at lib/Foo.pm line 15.
foo should already be destroyed at foo.t line 12.
1..0
```
