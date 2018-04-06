Our loop data structure is fairly simple:

```c

/* data to store with a LOOP */
typedef struct loop_data_s {
    SV *self;
    int is_default;
    int closed;
    /* callbacks available */
    AV *events;
    HV *callbacks;
} loop_data_t;

```

# Table of Contents

* [Attributes](#attributes)
  * [callbacks](#callbacks)
  * [closed](#closed)
  * [events](#events)
  * [is_default](#is\_default)
  * [self](#self)
* [Constructors](#constructors)
  * [loop_data_new](#loop_data_new)
* [Destructors](#destructors)
  * [loop_data_destroy](#loop_data_destroy)

# Attributes

Our data structure has the following attributes:

## callbacks

```c

/* get our data_ptr */
loop_data_t *data_ptr = (loop_data_t *)(loop->data);

/* get the on_walk callback and do something with it */
SV **callback;
callback = hv_fetchs(data_ptr->callbacks, "on_walk", FALSE);
if (callback && SvOK(*callback)) {
    do_something_with(*callback);
}

/* set the on_walk callback to undef */
hv_store(data_ptr->callbacks, "on_walk", 7, newSV(0), 0);

```

We use the callbacks hash to store a ```CODE``` reference which we use to store what the end-user wants us to do when certain events fire. We allow this hash to be edited on the Perl side via a reference. This allows us to mix and match working on the data structure in Perl and C. In Perl, we'd do something akin to:

```perl

sub set_loop_walk_callback {
    my $loop = shift;
    my $cbs;

    my $err = do { # catch
        local $@;
        eval {
            $cbs = $loop->_callbacks();
            # this die should never happen:
            die("Invalid callbacks hash") unless $cbs && CORE::ref($cbs) eq 'HASH';
            1;
        }; # try
        $@;
    };
    Carp::croak("Unable to grab callbacks: $err") if ($err);

    # set the walk callback to whatever code ref we were given, otherwise
    # make it undef
    $cbs->{on_walk} = ($_[-1] && CORE::ref($_[-1]) eq 'CODE')? pop: undef;
}

```

## closed

```c

/* get our data_ptr */
loop_data_t *data_ptr = (loop_data_t *)(loop->data);

/* is this loop closed? */
if (data_ptr->closed) {
    warn("This loop is closed already!!!");
}

data_ptr->closed = 1; /* set the value to true */
data_ptr->closed = 0; /* set the value to false */

```

The closed attribute just lets us know if the current loop has already been closed. It is a boolean attribute that should only be set to ```1``` or ```0```. The default value is false (```0```).

## events

```c

/* get our data_ptr */
loop_data_t *data_ptr = (loop_data_t *)(loop->data);

/* Add an event to listen for */
av_push(data_ptr->events, newSVpv("walk", 0));

```

We use the events array to keep a known list of events that this object should listen for and possibly have a callback for. We allow this array to be edited on the Perl side via a reference. This allows us to mix and match working on the data structure in Perl and C. In Perl, we'd do something akin to:

```perl

sub add_loop_event {
    my ($loop, $event) = @_;
    return undef unless $event;
    my $events;

    my $err = do { # catch
        local $@;
        eval {
            $events = $loop->_events();
            # this die should never happen:
            die("Invalid events array") unless $events && CORE::ref($events) eq 'ARRAY';
            1;
        }; # try
        $@;
    };
    Carp::croak("Unable to grab events: $err") if ($err);

    # add an event to the array if it doesn't already exist!
    unless (grep {$_ eq $event} @{$events}) {
        push @{$events}, $event;
    }
}

```

## is_default

```c

/* get our data_ptr */
loop_data_t *data_ptr = (loop_data_t *)(loop->data);

/* is this loop the default UV loop? */
if (data_ptr->is_default) {
    warn("This loop is the default loop");
}

data_ptr->is_default = 1; /* set the value to true */
data_ptr->is_default = 0; /* set the value to false */

```

The is_default attribute just lets us know if the current loop is the same as what you would get from calling [uv_loop_default](http://docs.libuv.org/en/v1.x/loop.html#c.uv_default_loop). It is a boolean attribute that should only be set to ```1``` or ```0```. The default value is false (```0```).

## self

```c

/* get our data_ptr */
loop_data_t *data_ptr = (loop_data_t *)(loop->data);

/* set the self */
data_ptr->self = sv_bless(
    newRV_noinc(newSViv(PTR2IV(loop))),
    gv_stashsv(class, GV_ADD)
    /* class above is an SV containing the class name passed in from ->new */
);

/* We'd return the invocant to Perl land via: */
return SvREFCNT_inc( (SV *)(data_ptr->self) );

```

The self attribute is the most complex of our attributes. It allows us to return the given loop back to Perl user-land more easily for things like providing the invocant to a callback and whatnot.

# Constructors

Yes, I know. This is C and we don't have OO in C. However, handling the creation and initialization in one function seemed like a good idea and to call such a function a constructor is what I wanted to do, so get over it. :)

To create a new ```loop_data_t``` pointer, we've got a convenience function to initialize the data pointer object for you.

## loop_data_new

```c
loop_data_t *data_ptr = loop_data_new(aTHX);
```

This will initialize all of our [attributes](#attributes) listed above after allocating enough space for the data structure.

# Destructors

Again, the same disclaimer about the fact that I _know_ this isn't C remains in place.

## loop_data_destroy

```c
loop_data_t *data_ptr = (loop_data_t *)(loop->data);
loop_data_destroy(aTHX data_ptr);
loop->data = NULL;
```

Rather than worrying about destroying the data properly in every place in which you might want/need to do so, we have a convenience function that frees up all of the [attributes](#attributes) listed above as well as the memory allocated for the data structure itself.
