file(GLOB_RECURSE SRC_FILES *.cpp)

add_library(core STATIC ${SRC_FILES})

add_executable(MyCppApp main.cpp)
target_link_libraries(MyCppApp core)
