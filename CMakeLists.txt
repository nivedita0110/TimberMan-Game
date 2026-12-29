cmake_minimum_required(VERSION 3.16)
project(TimberManGame LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# This codebase uses the SFML 2.x API (2.5 or 2.6).
find_package(SFML 2.5 REQUIRED COMPONENTS graphics window audio system)

add_executable(TimberMan src/TimberMan.cpp)

target_link_libraries(TimberMan
    PRIVATE
        sfml-graphics
        sfml-window
        sfml-audio
        sfml-system
)

# Copy assets next to the executable when running from the build directory.
if(EXISTS "${CMAKE_SOURCE_DIR}/assets")
    add_custom_command(TARGET TimberMan POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E copy_directory
            "${CMAKE_SOURCE_DIR}/assets"
            "$<TARGET_FILE_DIR:TimberMan>/assets"
        COMMENT "Copying game assets to build directory..."
    )
endif()
