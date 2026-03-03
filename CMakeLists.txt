cmake_minimum_required(VERSION 3.16)
project(Test VERSION 0.1 LANGUAGES C CXX)

#在这里配置QT路径 例如 C:/Qt/5.15.2/msvc2019_64  /home/liniyous/Qt/5.15.2/gcc_64
SET(QT_SDK_DIR C:/Qt/5.15.2/msvc2019_64 CACHE PATH "QT SDK DIR" FORCE)
SET(CMAKE_INSTALL_PREFIX ${CMAKE_SOURCE_DIR}/Install CACHE PATH "Installation path" FORCE)

set(CMAKE_AUTOUIC ON)
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
add_compile_options("$<$<CXX_COMPILER_ID:MSVC>:/utf-8>")


set(PROJECT_SOURCES
        main.cpp

)

add_executable(${PROJECT_NAME} ${PROJECT_SOURCES})



list(APPEND CMAKE_PREFIX_PATH ${QT_SDK_DIR})

find_package(Qt5 REQUIRED COMPONENTS
        Widgets
        Core
        Gui
)

# Link Qt libraries so include directories and definitions are applied during compile
target_link_libraries(${PROJECT_NAME} PRIVATE
        Qt5::Widgets
        Qt5::Core
        Qt5::Gui
)


if (NOT Qt5Widgets_FOUND)
    message(FATAL_ERROR "未找到 Qt5 Widgets 组件！请检查 QT_SDK_DIR 路径和 Qt 安装。")
endif ()

if (NOT ${QT_VERSION_MAJOR} EQUAL 5)
    message(FATAL_ERROR "当前仅支持 Qt5 版本！请安装并配置 Qt5。")
endif ()