cmake_minimum_required(VERSION 3.28)
project(external-project-trampoline NONE)

include(ExternalProject)
ExternalProject_add(
  SOURCE_DIR "${trampoline_source_dir}"
  INSTALL_DIR "${CMAKE_INSTALL_PREFIX}"
  CMAKE_ARGS
    "-DCMake_TEST_MODULE_COMPILATION_RULES=${CMake_TEST_MODULE_COMPILATION_RULES}"
    "-DCMAKE_BUILD_TYPE=$<CONFIG>")
