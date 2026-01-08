cmake_minimum_required(VERSION 3.10)

# Set the project name
project(MyProject)

set(CMAKE_CXX_STANDARD 20)

# Generate compile_commands.json for clangd
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# Add an executable
add_executable(
  demo
  main.cpp
)