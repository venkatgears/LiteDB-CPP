add_library(litedb_core STATIC)
target_sources(litedb_core PRIVATE placeholder.cpp)
target_include_directories(litedb_core PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/../include)
