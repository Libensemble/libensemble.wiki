## API change review


* Move scheduler options to libE_specs.

* BalsamMPIExecutor -> LegacyBalsamMPIExecutor
* Feature/balsam7 #729

* exit_criteria `elapsed_wallclock_time` -> `wallclock_max`
  *  Feature/new wallclock term test #750 (with a deprecation warning)
  *  SH: Would `wallclock` be sufficient?


## API additions

* funcX
* BalsamExecutor
* resources.worker_resources.match_slots
* Executor support for concurrent.futures (cancel(), cancelled(), done(), running(), result(), exception() and context manager)

Todo:
* PBS support


