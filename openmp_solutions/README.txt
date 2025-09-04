README — OpenMP C Programs (with line‑by‑line explanations)
===========================================================

How to compile (GCC/Clang):
---------------------------
Linux/macOS (Clang or GCC):
  gcc -fopenmp -O2 -std=c11 filename.c -o program

Windows (MinGW-w64):
  gcc -fopenmp -O2 -std=c11 filename.c -o program.exe

Windows (MSVC):
  Use the LLVM/Clang toolchain that supports OpenMP, or install the Microsoft OpenMP runtime and compile with /openmp:llvm.

How to run and set threads:
---------------------------
Use the OMP_NUM_THREADS environment variable or call omp_set_num_threads() inside the program.

Examples:
  # Run with 4 threads (Linux/macOS)
  OMP_NUM_THREADS=4 ./program

  # Run with 8 threads (Windows PowerShell)
  $env:OMP_NUM_THREADS=8; .\program.exe

Speedup and Efficiency:
-----------------------
Speedup  S = T_serial / T_parallel
Efficiency E = S / p  (where p is the number of threads)

Several programs print timings you can copy into a spreadsheet/CSV.
Run each program multiple times with different OMP_NUM_THREADS (e.g., 1,2,4,6,8).
For plotting, use your preferred tool (Excel/Google Sheets/Matplotlib) to plot S vs Threads and compute E.

File List:
----------
1a_fork_join_single_parallel.txt
1b_fork_join_multiple_parallel.txt
1c_spmd_basic.txt
2_pow_i_x.txt
3_sum_even_odd.txt
4_calculator_ops.txt
5_primes_range.txt
6_toggle_by_threadid.txt
7_fibonacci_spmd.txt
8_matvec_speedup.txt
9_matrix_row_replace.txt
10_matrix_nonborder_ones_complement.txt
11_reverse_digits.txt
