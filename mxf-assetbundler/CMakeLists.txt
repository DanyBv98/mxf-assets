include(FetchContent)

FetchContent_Declare(
    argparse
    GIT_REPOSITORY https://github.com/p-ranav/argparse.git
    GIT_TAG v2.9
)
FetchContent_MakeAvailable(argparse)

add_executable(mxf-assetbundler main.cpp)

target_link_libraries(mxf-assetbundler PRIVATE mxf-assets argparse)

# Since mxf-assets has PUBLIC include directories, it should inherit
# But to be explicit
target_include_directories(mxf-assetbundler PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/../mxf-assets)