cmake_minimum_required(VERSION 3.20)

project(cpp-parallel-computing VERSION 1.0.0 LANGUAGES CXX)

# The programs use C++20 (std::jthread, std::format, semaphores, execution policies).
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
    set(CMAKE_BUILD_TYPE Release CACHE STRING "Build type" FORCE)
endif()

find_package(Threads REQUIRED)
find_package(OpenMP REQUIRED)
find_package(Boost REQUIRED CONFIG)  # header-only: Boost.Asio
find_package(TBB QUIET CONFIG)       # backend of std::execution::par in libstdc++

# Producer-consumer: the pub
add_executable(pub pub/pub.cpp)

# Readers-writers: the library
add_executable(readers_writers readers_writers/readers_writers.cpp)

# Numerical integration: std::async, std::jthread, Boost.Asio thread_pool
add_executable(integral integral/integral.cpp)
target_link_libraries(integral PRIVATE Boost::headers)
if(WIN32)
    target_compile_definitions(integral PRIVATE _WIN32_WINNT=0x0A00)
    target_link_libraries(integral PRIVATE ws2_32 mswsock)
endif()

# Matrix-vector multiplication: std::jthread and execution policies
add_executable(matrix_vector_execution matrix_vector/matrix_vector_execution.cpp)
if(TBB_FOUND)
    target_link_libraries(matrix_vector_execution PRIVATE TBB::tbb)
elseif(CMAKE_CXX_COMPILER_ID STREQUAL "GNU")
    message(WARNING "TBB not found: with GCC, std::execution::par and par_unseq run sequentially")
endif()

# Matrix-vector multiplication: OpenMP
add_executable(matrix_vector_openmp matrix_vector/matrix_vector_openmp.cpp)
target_link_libraries(matrix_vector_openmp PRIVATE OpenMP::OpenMP_CXX)

foreach(program pub readers_writers integral matrix_vector_execution matrix_vector_openmp)
    target_link_libraries(${program} PRIVATE Threads::Threads)
endforeach()

# Smoke test: the programs run with fixed parameters, and only the integral finishes quickly
# with little memory (the matrix programs allocate about 1-2 GB, the simulations run 15-40 s).
enable_testing()
add_test(NAME integral COMMAND integral)
set_tests_properties(integral PROPERTIES TIMEOUT 120)
