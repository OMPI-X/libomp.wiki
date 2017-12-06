TJN Notes
---------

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
