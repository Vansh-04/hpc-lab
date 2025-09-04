OpenMP Lab 2 Solutions
----------------------

This folder contains C programs solving the given lab exercises using OpenMP.

Files:
1_selection_sort.txt - Parallel Selection Sort
2_sequential_search.txt - Parallel Sequential Search
3_vector_operations.txt - Vector add/sub/mul with tasks
4_sum_constructs.txt - Sum with critical, atomic, reduction, master, locks
5_sum_scheduling.txt - Summation with static/dynamic/guided schedules
6_pi_montecarlo.txt - Monte Carlo approximation of Pi
7_tokenizer.txt - Multi-threaded tokenizer for text file
8_histogram.txt - Histogram generation

Compile (example):
    gcc -fopenmp 1_selection_sort.txt -o selection_sort

Run:
    ./selection_sort

For speedup and efficiency:
    - Run with different input sizes (n)
    - Run with different number of threads: export OMP_NUM_THREADS=2,4,8
    - Measure execution time using omp_get_wtime()
    - Compute Speedup = T_serial / T_parallel
    - Efficiency = Speedup / #threads
