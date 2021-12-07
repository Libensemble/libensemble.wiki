Former defaults (prior to libEnsemble v0.8.0) for returning values to generator in
example persistent allocation functions are shown below. These defaults have been
removed in v0.8.0 for improved transparency.

These fields, or a subset of them, should now be specified in:

```python

    gen_specs['persis_in']

```

The example calling scripts show usage of `'persis_in'` in v0.8.0 onward.

----------------------------------------------------------------------------------------

### persistent_aposmm_alloc.py

Alloc func: persistent_aposmm_alloc:

```python
        persis_info['fields_to_give_back'] = ['f'] + [n[0] for n in gen_specs['out']]

        if 'grad' in [n[0] for n in sim_specs['out']]:
            persis_info['fields_to_give_back'] += ['grad']

        if 'fvec' in [n[0] for n in sim_specs['out']]:
            persis_info['fields_to_give_back'] += ['fvec']
```

Example calling scripts:
* [test_persistent_aposmm_nlopt.py](https://github.com/Libensemble/libensemble/blob/main/libensemble/tests/regression_tests/test_persistent_aposmm_nlopt.py)
* [test_persistent_aposmm_with_grad.py](https://github.com/Libensemble/libensemble/blob/main/libensemble/tests/regression_tests/test_persistent_aposmm_with_grad.py)

----------------------------------------------------------------------------------------

### start_fd_persistent.py

Alloc func: finite_diff_alloc:


```python
    list(set(gen_specs['in'] + sim_specs['in'] + [n[0] for n in sim_specs['out']] + [('sim_id')]))
```

Example calling scripts:
* [test_persistent_fd_param_finder.py](https://github.com/Libensemble/libensemble/blob/main/libensemble/tests/regression_tests/test_persistent_fd_param_finder.py)

----------------------------------------------------------------------------------------

### start_only_persistent.py

Alloc func: only_persistent_gens:


```python
    sim_specs['in'] + [n[0] for n in sim_specs['out']] + [('sim_id')]
```

Example calling scripts:
* [test_persistent_sim_uniform_sampling.py](https://github.com/Libensemble/libensemble/blob/main/libensemble/tests/regression_tests/test_persistent_sim_uniform_sampling.py)
* [test_deap_nsga2.py](https://github.com/Libensemble/libensemble/blob/main/libensemble/tests/regression_tests/test_deap_nsga2.py)

----------------------------------------------------------------------------------------

### start_persistent_local_opt_gens.py

Alloc func: start_persistent_local_opt_gens:

```python
    sim_specs['in'] + [n[0] for n in sim_specs['out']]
```

Example calling scripts:
* [test_uniform_sampling_then_persistent_localopt_runs.py](https://github.com/Libensemble/libensemble/blob/main/libensemble/tests/regression_tests/test_uniform_sampling_then_persistent_localopt_runs.py)
