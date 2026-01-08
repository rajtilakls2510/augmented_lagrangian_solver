cmake_minimum_required(VERSION 3.18)

project(al_gn_solver LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(Eigen3 REQUIRED)

add_executable(al_gn_solver
    src/al_gn_solver.cpp
)
target_link_libraries(al_gn_solver
    Eigen3::Eigen
)