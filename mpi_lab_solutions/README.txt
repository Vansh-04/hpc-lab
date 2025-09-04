MPI Lab Solutions
-----------------

This folder contains C programs solving the given lab exercises using MPI.

Files:
1_pow_rank.txt            - Compute pow(x, rank)
2_hello_world.txt         - Even ranks print "Hello", odd ranks print "World"
3_calculator.txt          - MPI calculator with processes for each operation
4_toggle_string.txt       - Toggle string characters using rank index
add_wordcount_sort.txt    - Serial word count & sort by frequency
add_primes_mpi.txt        - Prime numbers [1-100] using 2 MPI processes

Compile (example):
    mpicc 1_pow_rank.txt -o pow_rank -lm

Run (example with 4 processes):
    mpirun -np 4 ./pow_rank
