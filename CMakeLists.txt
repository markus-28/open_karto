cmake_minimum_required(VERSION 3.12)
project(open_karto)

# Find ROS 2 build tools
find_package(ament_cmake REQUIRED)

# Find ROS 2 and system dependencies
find_package(sparse_bundle_adjustment REQUIRED)
find_package(Eigen3 REQUIRED)
find_package(Boost REQUIRED COMPONENTS thread)

# Define the shared library
add_library(karto SHARED src/Karto.cpp src/Mapper.cpp)

if(BUILD_SHARED_LIBS)
  target_compile_definitions(karto PRIVATE KARTO_DYNAMIC)
endif()

# Modern target-centric include directories
target_include_directories(karto 
  PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
    $<INSTALL_INTERFACE:include>
)

# Modern target-centric linking
# For ament packages (like sparse_bundle_adjustment), ament_target_dependencies is 
# the ROS 2 standard, as it automatically handles interface includes and linking.
# ament_target_dependencies(karto PUBLIC sparse_bundle_adjustment)

# For pure system dependencies (Eigen, Boost), use imported targets via target_link_libraries
target_link_libraries(karto 
  PUBLIC 
    Eigen3::Eigen 
    Boost::thread
    sparse_bundle_adjustment::sba
)

# Install headers
install(
  DIRECTORY include/ 
  DESTINATION include
)

# Install target and export it for downstream dependencies
install(
  TARGETS karto
  EXPORT export_${PROJECT_NAME}
  ARCHIVE DESTINATION lib
  LIBRARY DESTINATION lib
  RUNTIME DESTINATION bin
)

# Export macros for downstream ROS 2 packages
ament_export_targets(export_${PROJECT_NAME})
ament_export_dependencies(Eigen3 Boost)

# Handle the samples (add_subdirectory is strongly preferred over include() in modern CMake)
if(EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/samples/CMakeLists.txt")
  add_subdirectory(samples)
endif()

# Finalize the ament package
ament_package()