# Architecture

Five independent programs, each in one source file with its classes and a `main()` that holds the parameters. They share no code; each one shows one problem solved with a set of C++ mechanisms.

## Programs and their classes

```mermaid
flowchart TB
    subgraph pub["pub/pub.cpp: producer–consumer"]
        customer["Customer<br/>(one std::jthread each)"] -->|drink| pubc["Pub<br/>counting_semaphore: mugs<br/>binary_semaphore per tap"]
    end
    subgraph rw["readers_writers/readers_writers.cpp"]
        reader["Reader<br/>(std::jthread, stop_token)"] -->|start_read / end_read| library["Library<br/>mutex, two condition_variables,<br/>queue of waiting writers"]
        writer["Writer<br/>(std::jthread, stop_token)"] -->|start_write / end_write| library
    end
    subgraph integral["integral/integral.cpp: trapezoidal rule"]
        bench["Benchmark::measure"] --> base["BaseIntegrator"]
        base --> async["AsyncIntegrator<br/>std::async / future"]
        base --> thread["ThreadIntegrator<br/>std::jthread + atomic task index"]
        base --> pool["BoostThreadPoolIntegrator<br/>boost::asio::thread_pool"]
        async & thread & pool --> task["IntegralTask<br/>one subinterval"]
    end
    subgraph mv["matrix_vector/*.cpp: y = A·x"]
        mvc["MatrixVector<br/>sequential reference,<br/>row-row, row-col, col-row, col-col"] --> mbench["benchmark: 10 runs,<br/>time, GFLOP/s, GB/s, result check"]
    end
```

- **pub**: a customer takes a mug (counting semaphore), looks for a free tap with `try_acquire` on the tap semaphores, pours, releases the tap, drinks and returns the mug. At the end the program checks that all mugs and taps are free.
- **readers_writers**: readers wait while a writer writes or waits; writers wait for the end of reading and write one at a time, in the order of the queue. The simulation stops the threads through their `std::stop_token` after 15 s.
- **integral**: the interval is split into 30 subintervals (`IntegralTask`). The three integrators run the same tasks with different tools and are timed against the sequential computation by `Benchmark::measure`.
- **matrix_vector**: the matrix is a flat `std::vector<double>`, stored row by row or column by column. Each decomposition splits rows or columns between threads; splitting columns gives each thread a local result vector that is summed at the end. `matrix_vector_execution` does this with `std::jthread` and execution policies, `matrix_vector_openmp` with OpenMP.

## Build and CI

`CMakeLists.txt` builds one executable per program (C++20, `Release` by default) and links what each one needs:

| Executable | Links |
|---|---|
| `pub`, `readers_writers` | Threads |
| `integral` | Threads, Boost headers; on Windows `ws2_32` and `mswsock` for Boost.Asio |
| `matrix_vector_execution` | Threads, TBB when found (the libstdc++ backend of the parallel algorithms) |
| `matrix_vector_openmp` | Threads, OpenMP |

CI (`.github/workflows/ci.yml`) calls `cmake-ci` from [dev-workflow](https://github.com/PawelS12/dev-workflow) on Ubuntu: it installs Boost and TBB, configures, builds and runs `ctest` (the `integral` smoke test). Formatting is not checked, because the code is kept as submitted.

## Repository layout

```
cpp-parallel-computing/
├── pub/pub.cpp
├── readers_writers/readers_writers.cpp
├── integral/integral.cpp
├── matrix_vector/
│   ├── matrix_vector_execution.cpp
│   └── matrix_vector_openmp.cpp
├── CMakeLists.txt
├── docs/                 # this file, ADRs
├── .github/workflows/    # ci, pr-lint, release (dev-workflow)
└── .dev-workflow/        # release configuration and the workflow rules
```
