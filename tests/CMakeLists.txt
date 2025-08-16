enable_testing()

add_executable(UnitTests test_main.cpp)
target_link_libraries(UnitTests core)

add_test(NAME RunUnitTests COMMAND UnitTests)
