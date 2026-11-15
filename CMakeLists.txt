cmake_minimum_required(VERSION 3.20)

project(JPEGFixer LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED YES)
set(CMAKE_CXX_EXTENSIONS NO)

add_executable(jpeg-fixer main.cpp)

# OpenMP
find_package(OpenMP REQUIRED COMPONENTS CXX)

include(FetchContent)

FetchContent_Declare(argparse
GIT_REPOSITORY https://github.com/p-ranav/argparse.git
GIT_TAG v3.2
)
FetchContent_MakeAvailable(argparse)

target_link_libraries(jpeg-fixer PRIVATE OpenMP::OpenMP_CXX argparse)

# Compiler-specific optimizations
if(MSVC)
    # MSVC (Visual Studio)
    target_compile_options(jpeg-fixer PRIVATE
        $<$<CONFIG:Release>:/O2>
        /arch:AVX2
    )
elseif(CMAKE_CXX_COMPILER_ID STREQUAL "GNU")
    # GCC
    target_compile_options(jpeg-fixer PRIVATE
        -O3
        -march=native
        -mtune=native
    )
elseif(CMAKE_CXX_COMPILER_ID MATCHES "Clang")
    # Clang
    target_compile_options(jpeg-fixer PRIVATE
        -O3
        -march=native
        -mtune=native
    )
endif()
