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
* [Destructors](#destructors)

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
/* the class is just the class name, most likely always "UV::Loop" */
SV *class = newSVpv("UV::Loop", 8);
int want_default = 0;
uv_loop_t *loop = loop_new(pTHX_ class, want_default);
```

This function creates a new ```uv_loop_t``` pointer or grabs the current ```uv_default_loop```. It ensures there's a new [loop_data_t *](loop-data-C) pointer and makes sure it's in the [data](#data) attribute.


# Destructors

Again, the same disclaimer about the fact that I _know_ this is C remains in place. 
