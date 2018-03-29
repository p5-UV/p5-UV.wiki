# Loop Data Structure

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
