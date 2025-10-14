cmake_minimum_required(VERSION 3.16)
project(test)



# set the output directory for built objects.
# This makes sure that the dynamic library goes into the build directory autmatically.
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/$<CONFIGURATION>")
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/$<CONFIGURATION>")


# This assumes the SDL source is available in vendored/SDL
add_subdirectory(vendored/SDL EXCLUDE_FROM_ALL)

# Create your game executable target as usual
if (WIN32)
	add_executable(test WIN32 test.c)
else()
	add_executable(test test.c)
endif()

# Link to the actual SDL3 library.
target_link_libraries(test PRIVATE SDL3::SDL3)
