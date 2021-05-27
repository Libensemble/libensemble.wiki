The following is a moving summary of expected, potentially breaking, changes for libEnsemble v0.8. It is subject to change.

A major update will be to resource management and scheduling in order to support variable size resource assignment to workers. This will require some changes to allocation functions (at least to use this feature). There is also an effort to remove duplicated code in allocation functions.

### Resources to be separated from Executor.

Resource management will happen separately from the Executor and thus will be configured by `libE_specs` options instead of Executor arguments. The executor will still have access to resource information, but the user can also access resource information independently.

### sim_max/final send and return to persistent gen (to fill in)

Enhancement to enable sending final evaluated points to the generator, to update its model and
send back this information to the manager.


### H fields renaming and boolean to int (to fill in)

Includes name changes: e.g `given` could become `given_to_sim`

This attribute currently holds a boolean value, but may become
an integer count to better support multiple evaluations of the same point.


### Possible? Manager poll
Manager poll may be moved to a help function from executor.


### Possible? gen_specs['in']

For persistent gens, this could hold what we send each message to the gen, rather than having to hard-code in the allocation function.

### Minor API changes

Ref: [#529](https://github.com/Libensemble/libensemble/issues/529)

Function: 
- `Executor.register_calc()` -> `Executor.register_app()`

executor.submit() Arguments:
- `ranks_per_node` -> `procs_per_node`
- `wait_on_run` - `wait_on_start` (possible add a `wait_on_finish`)

Also plan to deprecate and remove:
- `sim` and `gen` options to executor set up. Use `app_name` instead.

In tools/gen_support:

- `get_mgr_worker_msg` to `recv_mgr_worker_msg`
    for consistency with send_mgr_worker_msg and sendrecv_mgr_worker_msg

