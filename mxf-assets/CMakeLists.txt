add_library(mxf-assets SHARED
    mxf/AssetLoader.cpp
    mxf/AssetPacker.cpp
    mxf/Crc32.cpp
    mxf/MultiAssetLoader.cpp
)

target_include_directories(mxf-assets PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
    $<INSTALL_INTERFACE:include>
)

if(WIN32)
    target_compile_definitions(mxf-assets PRIVATE MXF_ASSETS_EXPORTS)
endif()

# Install headers
install(DIRECTORY mxf/
    DESTINATION include/mxf
    FILES_MATCHING PATTERN "*.h"
)

install(TARGETS mxf-assets
    EXPORT mxf-assets-targets
    LIBRARY DESTINATION lib
    ARCHIVE DESTINATION lib
    RUNTIME DESTINATION bin
    INCLUDES DESTINATION include
)