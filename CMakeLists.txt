cmake_minimum_required(VERSION 3.15)
project(ExperiementProj VERSION 1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include_directories(${PROJECT_SOURCE_DIR}/include)

# CHANGE MyCppApp TO WHATEVER NAME YOU WANT AND CLEAN BUILD
add_library(core src/core/App.cpp)
add_executable(FlexiServe src/main.cpp)
target_link_libraries(FlexiServe core)
