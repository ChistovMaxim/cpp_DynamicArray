cmake_minimum_required(VERSION 3.16)
project(DynamicArray LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_executable(dynamic_array src/main.cpp)
target_include_directories(dynamic_array PRIVATE include)

if(MSVC)
    target_compile_options(dynamic_array PRIVATE /W4 /utf-8)
else()
    target_compile_options(dynamic_array PRIVATE -Wall -Wextra -pedantic)
endif()

option(ENABLE_ASAN "Enable AddressSanitizer" OFF)
if(ENABLE_ASAN AND NOT MSVC)
    target_compile_options(dynamic_array PRIVATE -fsanitize=address -fno-omit-frame-pointer -g)
    target_link_options(dynamic_array PRIVATE -fsanitize=address)
endif()
