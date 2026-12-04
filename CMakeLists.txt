set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

cmake_minimum_required(VERSION 3.20)

project(VulkanProject LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(Vulkan REQUIRED)
find_package(glfw3 CONFIG REQUIRED)

add_executable(VulkanProject
    src/main.cpp
)

target_include_directories(VulkanProject PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/include
    C:/msy64/ucrt64/include
)

target_link_libraries(VulkanProject PRIVATE
    Vulkan::Vulkan
    glfw
)

target_compile_definitions(VulkanProject PRIVATE VULKAN_HPP_NO_CONSTRUCTORS)