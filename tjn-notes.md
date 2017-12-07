TJN Notes
---------

## 2017.12.07 ##
 - [OpenMP 4.5 Specification](http://www.openmp.org/wp-content/uploads/openmp-4.5.pdf)
 - [LLVM OpenMP Runtime Library Interface (pdf)](https://openmp.llvm.org/Reference.pdf)

 - `OMP_PLACES` info
    - predefined place definitions: `sockets`, `cores`, `threads`
    - general syntax: `{<location>:<number>[:<stride>]}` 
        - If `<stride>` is omitted, will assume one greater for integral type
    - PLACES Examples:
        - Assuming 2 sockets, 8 cores each (below are equivelent)
            - `OMP_PLACES=sockets`
            - `OMP_PLACES="{0:8:1},{8:8:1}"`
        - Assuming 2 sockets, 8 cores each (below are equivelent)
            - `OMP_PLACES=cores`
            - `OMP_PLACES="{0},{1},{2},{3},{4},{5},{6},{7},{8},{9},{10},{11},{12},{13},{14},{15}"`

 - `OMP_PROC_BIND`
    - binding options: `false`, `true`, `master`, `close`, `spread`
        - `false` no binding
        - `true` will avoid OS migration of threads but otherwise use defaults
        - `master` colocates threads with master thread
        - `close` keep threads close together
        - `spread` place threads far apart

 - `KMP_AFFINITY=verbose,scatter`

 - Calling paths for `__kmp_partition_places()` in `runtime/src/kmp_runtime.cpp`
    - `__kmp_allocate_team()` -> `__kmp_partition_places()`
    - `__kmp_fork_team_threas()` -> `__kmp_partition_places()`

    - notes...
        - `__kmp_fork_call()`
            - `__kmp_serialized_parallel()`
                - **`__kmp_allocate_team()`**
                    - `__kmp_partition_places()`
        - `__kmp_allocate_thread()`
            - **`__kmp_allocate_team()`**
                - `__kmp_partition_places()`
        - `__kmp_register_root()`
            - **`__kmp_allocate_team()`**
                    - `__kmp_partition_places()`
        - `__kmp_initialize_root()`
            - **`__kmp_allocate_team()`**
                - `__kmp_partition_places()`

        - ... **`__kmp_fork_team_threas()`**
            - `__kmp_partition_places()`

 - Display default place list by setting `OMP_DISPLAY_ENV=true` (but not set
   `OMP_PLACES`), example:

   ```
		OPENMP DISPLAY ENVIRONMENT BEGIN
		   _OPENMP='201611'
		  [host] OMP_CANCELLATION='FALSE'
		  [host] OMP_DEFAULT_DEVICE='0'
		  [host] OMP_DISPLAY_ENV='TRUE'
		  [host] OMP_DYNAMIC='FALSE'
		  [host] OMP_MAX_ACTIVE_LEVELS='2147483647'
		  [host] OMP_MAX_TASK_PRIORITY='0'
		  [host] OMP_NESTED='FALSE'
		  [host] OMP_NUM_THREADS: value is not defined
		  [host] OMP_PLACES: value is not defined
		  [host] OMP_PROC_BIND='false'
		  [host] OMP_SCHEDULE='static'
		  [host] OMP_STACKSIZE='4M'
		  [host] OMP_THREAD_LIMIT='2147483647'
		  [host] OMP_WAIT_POLICY='PASSIVE'
		OPENMP DISPLAY ENVIRONMENT END
   ```

 - Setting `OMP_DISPLAY_ENV=verbose` example:

   ```
		OPENMP DISPLAY ENVIRONMENT BEGIN
		   _OPENMP='201611'
		  [host] KMP_ABORT_DELAY='0'
		  [host] KMP_ADAPTIVE_LOCK_PROPS='1,1024'
		  [host] KMP_ALIGN_ALLOC='64'
		  [host] KMP_ALL_THREADPRIVATE='128'
		  [host] KMP_ALL_THREADS='2147483647'
		  [host] KMP_ATOMIC_MODE='2'
		  [host] KMP_A_DEBUG='0'
		  [host] KMP_BLOCKTIME='200'
		  [host] KMP_B_DEBUG='0'
		  [host] KMP_CONSISTENCY_CHECK='none'
		  [host] KMP_CPUINFO_FILE: value is not defined
		  [host] KMP_C_DEBUG='0'
		  [host] KMP_DEBUG_BUF='FALSE'
		  [host] KMP_DEBUG_BUF_ATOMIC='FALSE'
		  [host] KMP_DEBUG_BUF_CHARS='128'
		  [host] KMP_DEBUG_BUF_LINES='512'
		  [host] KMP_DETERMINISTIC_REDUCTION='FALSE'
		  [host] KMP_DIAG='0'
		  [host] KMP_DISP_NUM_BUFFERS='7'
		  [host] KMP_DUPLICATE_LIB_OK='FALSE'
		   KMP_DYNAMIC_MODE: value is not defined 
		  [host] KMP_D_DEBUG='0'
		  [host] KMP_E_DEBUG='0'
		  [host] KMP_FORCE_REDUCTION: value is not defined
		  [host] KMP_FOREIGN_THREADS_THREADPRIVATE='TRUE'
		  [host] KMP_FORKJOIN_BARRIER='2,2'
		  [host] KMP_FORKJOIN_BARRIER_PATTERN='hyper,hyper'
		  [host] KMP_FORKJOIN_FRAMES='TRUE'
		  [host] KMP_FORKJOIN_FRAMES_MODE='3'
		  [host] KMP_F_DEBUG='0'
		  [host] KMP_GTID_MODE='3'
		  [host] KMP_HANDLE_SIGNALS='FALSE'
		  [host] KMP_HOT_TEAMS_MAX_LEVEL='1'
		  [host] KMP_HOT_TEAMS_MODE='0'
		  [host] KMP_INHERIT_FP_CONTROL='TRUE'
		  [host] KMP_INIT_AT_FORK='TRUE'
		  [host] KMP_INIT_WAIT='2048'
		  [host] KMP_ITT_PREPARE_DELAY='0'
		  [host] KMP_LIBRARY='throughput'
		   KMP_LOAD_BALANCE_INTERVAL=1.000000
		  [host] KMP_LOCK_KIND='queuing'
		  [host] KMP_MALLOC_POOL_INCR='1M'
		  [host] KMP_NEXT_WAIT='1024'
		  [host] KMP_NUM_LOCKS_IN_BLOCK='1'
		  [host] KMP_PLAIN_BARRIER='2,2'
		  [host] KMP_PLAIN_BARRIER_PATTERN='hyper,hyper'
		  [host] KMP_REDUCTION_BARRIER='1,1'
		  [host] KMP_REDUCTION_BARRIER_PATTERN='hyper,hyper'
		  [host] KMP_SCHEDULE='static,balanced;guided,iterative'
		  [host] KMP_SETTINGS='FALSE'
		  [host] KMP_SPIN_BACKOFF_PARAMS='4096,100'
		  [host] KMP_STACKOFFSET='64'
		  [host] KMP_STACKPAD='0'
		  [host] KMP_STACKSIZE='4M'
		  [host] KMP_STORAGE_MAP='FALSE'
		  [host] KMP_TASKING='2'
		  [host] KMP_TASKLOOP_MIN_TASKS='0'
		  [host] KMP_TASK_STEALING_CONSTRAINT='1'
		  [host] KMP_TOPOLOGY_METHOD='all'
		  [host] KMP_VERSION='FALSE'
		  [host] KMP_WARNINGS='TRUE'
		  [host] KMP_YIELD_CYCLE='TRUE'
		  [host] KMP_YIELD_OFF='1'
		  [host] KMP_YIELD_ON='10'
		  [host] OMP_CANCELLATION='FALSE'
		  [host] OMP_DEFAULT_DEVICE='0'
		  [host] OMP_DISPLAY_ENV='VERBOSE'
		  [host] OMP_DYNAMIC='FALSE'
		  [host] OMP_MAX_ACTIVE_LEVELS='2147483647'
		  [host] OMP_MAX_TASK_PRIORITY='0'
		  [host] OMP_NESTED='FALSE'
		  [host] OMP_NUM_THREADS: value is not defined
		  [host] OMP_PLACES: value is not defined
		  [host] OMP_PROC_BIND='false'
		  [host] OMP_SCHEDULE='static'
		  [host] OMP_STACKSIZE='4M'
		  [host] OMP_THREAD_LIMIT='2147483647'
		  [host] OMP_WAIT_POLICY='PASSIVE'
		  [host] KMP_AFFINITY='noverbose,warnings,respect,granularity=core,none'
		OPENMP DISPLAY ENVIRONMENT END
   ```

## 2017.12.06 ##
 - Check library path with `ldd <executable>`!!! 
   (I was getting libomp from system dirs instead of **my** clang install.)

 - Enable OpenMP debug tracing (`KA_TRACE()` spots) with debug build

    ```
      export KMP_A_DEBUG=5
      orterun -n 1 ./mpi_omp_hello
    ```

 - Note: build scripts at [t3ompix](https://code-int.ornl.gov/3t4/t3ompix)
    - OMPIX Stack
        - 1. run `build_ompix.sh`
        - Note: This include various options to skip pieces or skip the
                download steps for pieces (see Usage info below).

    - LLVM Stack
        - 1. run `llvm_setup_git.sh`  (only need to run this once)
        - 2. run `llvm_build_git.sh`  (this actually configures/builds)
