cmake_minimum_required(VERSION 3.13.5)

project(llvm-obfuscator)

find_package(LLVM PATHS "${LLVM_DIR}" REQUIRED CONFIG NO_DEFAULT_PATH)

message(STATUS "Found LLVM ${LLVM_PACKAGE_VERSION}")
message(STATUS "Using LLVMConfig.cmake in: ${LLVM_DIR}")

include_directories(${LLVM_INCLUDE_DIRS})
separate_arguments(LLVM_DEFINITIONS_LIST NATIVE_COMMAND ${LLVM_DEFINITIONS})
add_definitions(${LLVM_DEFINITIONS_LIST})
link_directories(${LLVM_LIBRARY_DIRS})

message(STATUS "LLVM includes: ${LLVM_INCLUDE_DIRS}")
message(STATUS "LLVM definitions: ${LLVM_DEFINITIONS_LIST}")
message(STATUS "LLVM libraries: ${LLVM_LIBRARY_DIRS}")

message(STATUS "LLVM Config: ASSERTIONS:${LLVM_ENABLE_ASSERTIONS}, "
               "EH:${LLVM_ENABLE_EH}, RTTI:${LLVM_ENABLE_RTTI}")

# Depends on how clang was compiled, by default it's set to C++14
# https://llvm.org/docs/CMake.html#rarely-used-cmake-variables
if (LLVM_PACKAGE_VERSION VERSION_LESS "16.0.0")
  set(CMAKE_CXX_STANDARD 14)
else()
  set(CMAKE_CXX_STANDARD 17)
endif()

if (LLVM_ENABLE_LIBCXX)
  set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -stdlib=libc++")
endif()

if(NOT LLVM_ENABLE_RTTI)
  set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -fno-rtti")
endif()

set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall -Wextra -Wno-unused-parameter")

add_library(LLVMObfuscator SHARED Plugin.cpp)

target_include_directories(LLVMObfuscator PRIVATE ${CMAKE_SOURCE_DIR})
target_include_directories(LLVMObfuscator PRIVATE ${CMAKE_CURRENT_BINARY_DIR})

#Add if needed
#target_link_libraries(LLVMObfuscator LLVMCore LLVMSupport)

# PATH
# Link against LLVM libraries
# Platform-specific linking:
# - macOS: Requires explicit linking to resolve symbols at link time
# - Linux: Avoid explicit linking to prevent duplicate CommandLine option registration
#   (LLVM symbols are resolved at runtime from the host LLVM installation)
llvm_map_components_to_libnames(LLVM_LIBS
  Core
  Support
  TransformUtils
  Analysis
  Passes
)

if(APPLE)
  # macOS: Explicit linking required for symbol resolution
  target_link_libraries(LLVMObfuscator PRIVATE ${LLVM_LIBS})
elseif(UNIX AND NOT APPLE)
  # Linux: Don't link explicitly to avoid duplicate CommandLine registration
  # Symbols will be resolved at runtime from the host LLVM installation
  # This prevents: "CommandLine Error: Option 'non-global-value-max-name-size' registered more than once!"
  message(STATUS "Linux detected: Skipping explicit LLVM library linking to avoid duplicate symbol registration")
else()
  # Other platforms: Use explicit linking
  target_link_libraries(LLVMObfuscator PRIVATE ${LLVM_LIBS})
endif()
# PATCH END

# PATCH
# Install target
install(TARGETS LLVMObfuscator
  LIBRARY DESTINATION lib
  RUNTIME DESTINATION bin
)
# PATCH END

option(BUILD_DUMMY "Build dummy plugin" OFF)
if(BUILD_DUMMY)
  add_library(LLVMDummy SHARED Dummy.cpp)
endif(BUILD_DUMMY)

add_subdirectory(utils)

add_subdirectory(bogus)
add_subdirectory(flattening)
add_subdirectory(split)
add_subdirectory(substitution)
