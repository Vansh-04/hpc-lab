MPI Lab 3 Solutions
--------------------
Files included (all .txt contain C MPI programs with comments):
1_sync_toggle.txt
2_master_send_standard.txt
3_buffered_even_square_odd_cube.txt
4_chain_increment_point_to_point.txt
add_search_root_and_proc.txt
add_primes_N_processes.txt
add_series_factorial_sum.txt

Compile examples:
 mpicc 1_sync_toggle.txt -o sync_toggle
 mpicc 2_master_send_standard.txt -o master_send
 mpicc 3_buffered_even_square_odd_cube.txt -o buffered_ops -lm

Run example:
 mpirun -np 2 ./sync_toggle
 mpirun -np 4 ./buffered_ops

Notes:
 - These programs are written to be simple and demonstrative.
 - You may rename .txt to .c before compiling or compile directly with mpicc specifying the .txt filename.
