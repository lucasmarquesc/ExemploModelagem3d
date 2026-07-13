cmake_minimum_required(VERSION 4.1)
project(ExemploModelagem3d)

set(CMAKE_CXX_STANDARD 17)

find_package(OpenGL REQUIRED)
find_package(glfw3 REQUIRED)

add_executable(ExemploModelagem3d
        main.cpp
        /home/unir3/external/glad/src/glad.c

)

target_include_directories(ExemploModelagem3d PRIVATE
        /home/unir3/external/glad/include
)

target_link_libraries(ExemploModelagem3d PRIVATE
        OpenGL::GL
        glfw
)