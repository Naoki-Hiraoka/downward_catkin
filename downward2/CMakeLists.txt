cmake_minimum_required(VERSION 3.0.2)
project(downward2)

find_package(catkin REQUIRED)

if (NOT EXISTS ${PROJECT_SOURCE_DIR}/downward/builds)
  execute_process(COMMAND ${PROJECT_SOURCE_DIR}/downward/build.py
    WORKING_DIRECTORY ${PROJECT_SOURCE_DIR}/downward)
endif()
