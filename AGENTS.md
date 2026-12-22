# AGENTS.md

Instructions for AI agents working on cpp-parallel-computing.

## Workflow

Follow @.dev-workflow/workflow.md (branches, commits, changelog fragments, releases, rules for agents). That file is managed by [dev-workflow](https://github.com/PawelS12/dev-workflow): do not edit it, `dev.py sync` refreshes it.

- dev-workflow tools: `python ../dev-workflow/tools/dev.py <command>`, e.g. `check`, `release --dry-run`.
- Before committing, run `python ../dev-workflow/tools/dev.py check` and the tests.

## Build and test

Needs a C++20 compiler (GCC 13+, Clang 17+ or Visual Studio 2022), CMake 3.20+, OpenMP and Boost (headers only); TBB is optional (with GCC, `std::execution::par` runs sequentially without it). On Ubuntu: `sudo apt-get install libboost-dev libtbb-dev`.

```bash
cmake -S . -B build && cmake --build build
ctest --test-dir build --output-on-failure
```

`ctest` only runs `integral`. Do not run the other programs to check a change: the matrix programs allocate 1-2 GB, the simulations run for 15-40 s.

## This project

The code of an engineering thesis on parallel and concurrent programming in modern C++. Five independent programs, one `.cpp` file each, with fixed parameters in `main()`:

| Program | Problem | Mechanisms |
|---|---|---|
| `pub/pub.cpp` | producer-consumer (customers share mugs and taps) | `std::counting_semaphore`, `std::binary_semaphore`, `std::jthread`, `std::atomic` |
| `readers_writers/readers_writers.cpp` | readers-writers (writers have priority) | `std::mutex`, `std::condition_variable`, `std::stop_token` |
| `integral/integral.cpp` | numerical integration (trapezoidal rule) | `std::async`/`std::future`, `std::jthread`, Boost.Asio `thread_pool` |
| `matrix_vector/matrix_vector_execution.cpp` | matrix-vector multiplication, loop decompositions | `std::jthread`, `std::execution::par`/`par_unseq` |
| `matrix_vector/matrix_vector_openmp.cpp` | matrix-vector multiplication, loop decompositions | OpenMP |

Rules:

- **The thesis code is final.** Do not change the `.cpp` files (no refactoring, reformatting, renaming or translating), unless the owner asks. Build files, CI and documentation may change.
- If a compiler or a CI runner stops building the code, make the smallest fix that restores the build, in its own `fix` branch, and say in the README what changed compared with the submitted version.
- CI builds on Linux only and does not check formatting (`clang-format: false`).
