cmake_minimum_required(VERSION 3.10)
project(MyCppApi)

set(CMAKE_CXX_STANDARD 17)

add_library(my_api SHARED my_api.cpp)
