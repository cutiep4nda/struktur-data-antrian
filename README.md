# Hospital Priority Queue

A C++ simulation of a hospital reception queue, built twice to compare a doubly linked list with a dynamic array (`std::vector`).

## Overview

Patients are called by priority: emergency, elderly, then general. The same queue is implemented with two data structures, and a separate benchmark program measures how they perform on the same data.

The program menus are in Indonesian.

## Features

- Add patients with one of three priority levels, and call the next patient
- Search by patient ID and update a patient's status; finished patients are removed from the queue
- Reject duplicate patient data
- Load patients from a text file
- Hash table for finding patients by ID in the linked list version
- Generator for sample files with 1,000, 10,000, and 100,000 patients
- Benchmark for insert, search, update, delete, and memory use

## Data Structures

| Operation | Doubly linked list | Vector |
|---|---|---|
| Insert | O(1), after the head node of its priority | Amortized O(1), at the end |
| Find by ID | O(1) on average with the hash table | O(n) |
| Find next patient | O(1), sections are ordered by priority | O(n), scans for each priority |
| Remove a known item | O(1) | O(n), later items are shifted |

The benchmark uses its own simplified versions of both structures with a linear search, so its search results do not include the hash table.

## Getting Started

You need a C++17 compiler such as GCC.

```bash
git clone https://github.com/cutiep4nda/struktur-data-antrian.git
cd struktur-data-antrian
g++ -std=c++17 double-linked-list.cpp -o linked-list
g++ -std=c++17 kode-antrean-vector.cpp -o vector-queue
g++ -std=c++17 ComplexityAnalysis.cpp -o benchmark
```

Run `./linked-list` or `./vector-queue` for the interactive menu, or `./benchmark` for the comparison. Choose menu 5 and enter `dummy_1000.txt` to load sample patients.

## Project Structure

```text
double-linked-list.cpp     Queue with a doubly linked list and hash table
kode-antrean-vector.cpp    Queue with std::vector
ComplexityAnalysis.cpp     Benchmark
generator.cpp              Sample data generator
dummy_*.txt                Generated sample data
```

## Course Context and Contributors

Group project for the Data Structures course (Struktur Data), semester 4.

**My role:** I wrote the original vector version of the queue (`kode-antrean-vector.cpp`).

Other contributors: [viPipar](https://github.com/viPipar) (linked list, hash table, and data generator), farisasambyar (duplicate checks), and Winnythephuu (benchmark).
