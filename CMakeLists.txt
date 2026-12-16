cmake_minimum_required(VERSION 3.20)

project(RelationalDBEngine
    VERSION 0.1.0
    LANGUAGES CXX
)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Main executable
add_executable(db_engine
    src/main.cpp
)

# Include directories
target_include_directories(db_engine
    PRIVATE
        ${PROJECT_SOURCE_DIR}/include
)

# Compiler warnings
if(MSVC)
    target_compile_options(db_engine PRIVATE /W4)
else()
    target_compile_options(db_engine PRIVATE
        -Wall -Wextra -Wpedantic
    )
endif()

# Testing
enable_testing()
add_subdirectory(tests)