cmake_minimum_required(VERSION 3.20)

project(ImageViewer
    VERSION 1.0.0
    LANGUAGES C
)

set(CMAKE_C_STANDARD 17)
set(CMAKE_C_STANDARD_REQUIRED ON)

# 查找 SDL3 动态库
find_package(SDL3 CONFIG REQUIRED COMPONENTS SDL3-shared)

# 创建可执行程序
add_executable(ImageViewer
    src/main.c
)

# 链接 SDL3
target_link_libraries(ImageViewer PRIVATE
    SDL3::SDL3
)

# 复制 SDL3.dll 到可执行文件目录
if(WIN32)
    add_custom_command(
        TARGET ImageViewer
        POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E copy_if_different
        "$<TARGET_FILE:SDL3::SDL3-shared>"
        "$<TARGET_FILE_DIR:ImageViewer>"
        VERBATIM
    )
endif()
