cmake_minimum_required(VERSION 3.16)
project(HelloWorld LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(HelloWorld
    main.cpp
)

# Hue++
#target_include_directories(hue_alarmclock PRIVATE ../include)
#target_link_libraries(hue_alarmclock PRIVATE hueplusplus)

# JSON
#find_package(nlohmann_json REQUIRED)
#target_link_libraries(hue_alarmclock PRIVATE nlohmann_json::nlohmann_json)
