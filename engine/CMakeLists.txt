cmake_minimum_required(VERSION 3.20)

project(AdvancedChessEngine
    VERSION 0.1.0
    LANGUAGES CXX
)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_executable(chess_engine
    src/main.cpp
)
