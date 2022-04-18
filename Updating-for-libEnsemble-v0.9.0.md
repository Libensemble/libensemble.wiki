## API change review


* Move scheduler options to libE_specs.

* BalsamMPIExecutor -> LegacyBalsamMPIExecutor
* Feature/balsam7 #729

* exit_criteria `elapsed_wallclock_time` -> `wallclock_max`
  *  Feature/new wallclock term test #750 (with a deprecation warning)
  *  SH: Would `wallclock` be sufficient?

* Many changes in default libEnsemble field names to align with sim/gen wording.

The following crosswalk can help any users with gens/sims/allocs using these fields in `H`
- `last_gen_time`/`gen_time`  -> `gen_ended_time`
- `given` -> `sim_started`
- `given_time` -> `sim_started_time`
- `returned` -> `sim_ended`
- `returned_time` -> `sim_ended_time`
- `given_back` -> `gen_informed`
- `gen_back_time` -> `gen_informed_time`

Also, we have added `gen_start_time` as this would be needed (for example) to cancel long-running gens. (It is available in libE_info.)

## API additions

* funcX
* BalsamExecutor
* resources.worker_resources.match_slots
* Executor support for concurrent.futures (cancel(), cancelled(), done(), running(), result(), exception() and context manager)

Todo:
* PBS support


