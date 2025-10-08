cmake_minimum_required(VERSION 3.26)
project(AP_1)

set(CMAKE_CXX_STANDARD 17)

#add_executable(AP_1 main.cpp
#        hello.cpp
#        hello.h)


SET(CMAKE_CXX_FLAGS "-Wall") #toont alle waarschuwingen
ADD_SUBDIRECTORY(src)
INSTALL(TARGETS hw DESTINATION bin)
IF (CMAKE_INSTALL_PREFIX_INITIALIZED_TO_DEFAULT)
    SET (CMAKE_INSTALL_PREFIX "${CMAKE_BINARY_DIR}/installed" CACHE PATH "default install path" FORCE)
ENDIF()