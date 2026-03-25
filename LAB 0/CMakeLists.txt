cmake_minimum_required(VERSION 3.10)
project(OpenGL-Test-CMake VERSION 0.1.0)
 
include(CTest)
enable_testing()
 
find_package(OpenGL REQUIRED)
find_package(GLUT REQUIRED)
find_package(GLEW REQUIRED)
 
add_executable(OpenGL-Test-CMake Triangle-Colored.cpp)
target_link_libraries(${PROJECT_NAME} OpenGL::GL GLUT::GLUT GLEW::GLEW)
 
set(CPACK_PROJECT_NAME ${PROJECT_NAME})
set(CPACK_PROJECT_VERSION ${PROJECT_VERSION})
include(CPack)