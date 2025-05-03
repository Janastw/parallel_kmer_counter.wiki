Welcome to the kmer_counter wiki!

# Introduction
This project explores the design of scalable k-mer counting algorithms for large FASTA datasets, leveraging shared-memory parallelism (OpenMP) and distributed-memory parallelism (MPI). Focus: efficiency, scalability, and clean reproducibility.

This project implements several parallel versions of a k-mer counter for FASTA files:

Naive single-threaded C++ implementation
OpenMP parallel multithreaded implementation
OpenMP + MPI distributed memory parallel implementation
A k-mer counter is important in bioinformatics for tasks such as genome assembly, metagenomic analysis, and sequence alignment. Counting k-mers efficiently enables rapid comparison, error correction, and data compression of sequencing data.

### Continuous Integration (CI)
- Current CI currently tests the Naive, Openmp, and MPI/OpenMP implementations with basic google tests. 
