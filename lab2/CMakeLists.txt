cmake_minimum_required(VERSION 4.0)
project(Lab2Calculator)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED True)
#####


add_library(calculator STATIC calculator.cpp
        main.cpp
        main.h)

target_include_directories(calculator PUBLIC ${PROJECT_DIR}/include)

add_executable(Lab2CalculatorApp main.cpp)

target_link_libraries(Lab2CalculatorApp PRIVATE calculator)