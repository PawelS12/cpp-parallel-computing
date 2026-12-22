# Modern C++ Parallel Programming

[![CI](https://github.com/PawelS12/cpp-parallel-computing/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/PawelS12/cpp-parallel-computing/actions/workflows/ci.yml)
[![version](https://img.shields.io/badge/version-1.0.0-blue)](CHANGELOG.md)
[![License: MIT](https://img.shields.io/github/license/PawelS12/cpp-parallel-computing)](LICENSE)

> **Engineering thesis, completed in January 2026.** The code is final and kept as it was submitted. In December 2026 the repository was only adapted to [dev-workflow](https://github.com/PawelS12/dev-workflow), my shared release tooling: a CMake build, CI, a changelog with versioned releases, the MIT license and this documentation.

## Overview

This repository contains code written in modern C++ (C++17 and C++20), developed as part of an engineering thesis focused on parallel and concurrent programming.

The project demonstrates practical usage of multiple concurrency models and synchronization mechanisms available in modern C++, along with selected external libraries.

The submitted state of the code is the tag [`v0.9.0`](https://github.com/PawelS12/cpp-parallel-computing/tree/v0.9.0); later versions change only the build, CI and documentation around it.

## Programs

Five independent programs, one source file each. Their parameters are fixed in `main()`.

| Program | Problem | Mechanisms | What it shows |
|---|---|---|---|
| [`pub`](pub/pub.cpp) | producer–consumer: 12 customers share 4 mugs and 2 taps | `std::counting_semaphore`, `std::binary_semaphore`, `std::jthread`, `std::atomic` | every mug and tap is returned at the end |
| [`readers_writers`](readers_writers/readers_writers.cpp) | readers–writers: 3 readers and 9 writers for 15 s; waiting writers have priority and write in arrival order | `std::mutex`, `std::condition_variable`, `std::jthread`, `std::stop_token` | who reads and writes at any time |
| [`integral`](integral/integral.cpp) | ∫₀^π sin x dx with the trapezoidal rule, split into 30 tasks | `std::async` / `std::future`, `std::jthread` with an atomic task counter, Boost.Asio `thread_pool` | result and time of each approach against the sequential one |
| [`matrix_vector_execution`](matrix_vector/matrix_vector_execution.cpp) | matrix–vector multiplication, N = 15000, row-major and column-major storage | `std::jthread`, `std::execution::par` / `par_unseq`, `std::transform_reduce` | average time of 10 runs, GFLOP/s and GB/s of each loop decomposition, checked against the sequential result |
| [`matrix_vector_openmp`](matrix_vector/matrix_vector_openmp.cpp) | the same with OpenMP, N = 10000 | `#pragma omp parallel for`, `omp critical` | as above |

The matrix programs compare four loop decompositions: row–row, row–column, column–row (in the `std::jthread` version in blocks of 64 columns) and column–column, where the first word is the storage order of the matrix and the second the loop that is split between threads.

## Technologies and Mechanisms Used

- **Thread management**
  - std::jthread
  - std::async
  - std::future

- **Synchronization**
  - std::mutex
  - std::atomic
  - std::unique_lock
  - std::scoped_lock
  - std::condition_variable
  - std::binary_semaphore
  - std::counting_semaphore

- **Parallel execution models**
  - std::execution::par
  - std::execution::par_unseq
  - OpenMP

- **External libraries**
  - Boost.Asio (thread_pool)

## Sample output

`pub`, shortened (the order of the lines differs between runs):

```
Customers: 12, Mugs: 4, Taps: 2

Customer 0 takes a mug.
Customer 0 pours a beer from tap 0
Customer 1 takes a mug.
Customer 1 pours a beer from tap 1
...
Customer 11 leaves the pub.

All mugs returned properly! Start: 4, End: 4.
Tap 0 was used correctly.
Tap 1 was used correctly.
```

`integral` and the matrix programs print one line per approach, e.g. `Parallel integral jthread: <result> (Time: <seconds> s)` and `Row-row decomposition | avg time: <seconds> s | <x> GFLOP/s | <y> GB/s   benchmark - correct result`.

## Building

Requirements:

- a C++20 compiler with `<format>`: GCC 13+, Clang 17+ or Visual Studio 2022,
- CMake 3.20+,
- OpenMP (part of GCC; on Clang `libomp`),
- Boost headers (Boost.Asio),
- TBB, optional: with GCC, `std::execution::par` and `par_unseq` use TBB, and without it they run sequentially (CMake warns).

Ubuntu 24.04:

```bash
sudo apt-get install g++ cmake libboost-dev libtbb-dev
cmake -S . -B build
cmake --build build --parallel
```

Windows with MinGW-w64 GCC, used from any terminal (PowerShell, Git Bash, Windows Terminal):

1. Install [MSYS2](https://www.msys2.org/); it provides GCC, Boost and TBB as MinGW packages. In its *UCRT64* shell, once:

   ```bash
   pacman -S mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-cmake mingw-w64-ucrt-x86_64-ninja \
             mingw-w64-ucrt-x86_64-boost mingw-w64-ucrt-x86_64-tbb
   ```

2. Add `C:\msys64\ucrt64\bin` to `PATH` (*Settings → System → About → Advanced system settings → Environment Variables*), then open a new terminal and check it with `g++ --version`.

3. Build from the repository:

   ```bash
   cmake -S . -B build -G Ninja
   cmake --build build
   ```

The build type defaults to `Release`, so the timings are measured with optimizations.

## Running

```bash
./build/pub
./build/readers_writers
./build/integral
./build/matrix_vector_execution
./build/matrix_vector_openmp
```

On Windows the programs are `build\pub.exe` and so on; with `C:\msys64\ucrt64\bin` on `PATH` they find the MinGW runtime and TBB DLLs.

| Program | Runs for | Memory |
|---|---|---|
| `pub` | about 40 s (each pour and each drink takes 2 s) | small |
| `readers_writers` | 15 s | small |
| `integral` | under a second | small |
| `matrix_vector_execution` | depends on the machine | about 1.8 GB (a 15000 × 15000 matrix of `double`) |
| `matrix_vector_openmp` | depends on the machine | about 0.8 GB (10000 × 10000) |

The number of threads is `std::thread::hardware_concurrency()`; for the OpenMP program it can be changed with `OMP_NUM_THREADS`.

## Tests

```bash
ctest --test-dir build --output-on-failure
```

`ctest` runs `integral` as a smoke test. The other programs are only built: their fixed parameters make them too long or too large for CI. CI builds and tests every Pull Request on Ubuntu with the shared workflow of [dev-workflow](https://github.com/PawelS12/dev-workflow).

## Project Goals

- Compare different approaches to parallel and concurrent programming in modern C++
- Analyze performance and scalability of selected solutions
- Demonstrate practical usage of synchronization mechanisms and execution policies

## License

[MIT](LICENSE)
