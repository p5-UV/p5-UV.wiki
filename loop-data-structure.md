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
