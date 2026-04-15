# MXF Assets

A C++ library and command-line tool for packing and unpacking MXF (MaxiFun Format) asset bundles.

## Overview

MXF Assets provides functionality to bundle multiple files into compressed asset packages (.mxa files) and extract them efficiently. The library includes both a shared library for programmatic use and a command-line tool for direct manipulation of asset bundles.

## Features

- **Asset Packing**: Combine multiple files into a single compressed .mxa bundle
- **Asset Loading**: Efficiently load and extract individual assets from bundles
- **CRC32 Checksums**: Built-in integrity verification for packed assets
- **Command-line Tool**: Easy-to-use CLI for packing, unpacking, and inspecting bundles
- **Cross-platform**: Works on Windows, Linux, and macOS

## Components

### Library (`mxf-assets`)

The core library provides the following classes:

- `AssetPacker`: Packs files into .mxa bundles
- `AssetLoader`: Loads and extracts assets from .mxa bundles
- `MultiAssetLoader`: Manages multiple asset bundles
- `Crc32`: CRC32 checksum calculation utilities

### Command-line Tool (`mxf-assetbundler`)

A command-line utility for asset bundle operations:

```bash
# Pack a directory into a bundle
mxf-assetbundler /path/to/assets /path/to/output.mxa

# Unpack a bundle into a directory
mxf-assetbundler --unpack /path/to/bundle.mxa /path/to/output/directory

# List files in a bundle
mxf-assetbundler --list-files /path/to/bundle.mxa
```

## Building

### Prerequisites

- CMake 3.16 or later
- C++17 compatible compiler
- Git (for fetching dependencies)

### Build Steps

```bash
# Clone the repository
git clone <repository-url>
cd mxf-assets

# Create build directory
mkdir build
cd build

# Configure with CMake
cmake ..

# Build
make

# Install (optional)
make install
```

## Usage

### Library Usage

```cpp
#include <mxf/AssetPacker.h>
#include <mxf/AssetLoader.h>

// Packing assets
mxf::AssetPacker packer;
packer.addFile("texture.png", "assets/texture.png");
packer.addFile("model.obj", "assets/model.obj");
packer.compile("assets.mxa");

// Loading assets
mxf::AssetLoader loader;
loader.load("assets.mxa");
auto textureData = loader.loadAsset("assets/texture.png");
```

### Command-line Usage

```bash
# Pack assets
./mxf-assetbundler assets/ bundle.mxa

# Unpack assets
./mxf-assetbundler --unpack bundle.mxa extracted/

# List bundle contents
./mxf-assetbundler --list-files bundle.mxa
```

## Dependencies

- [argparse](https://github.com/p-ranav/argparse) - Command-line argument parsing (automatically fetched via CMake)

## API Reference

### AssetPacker

- `void addFile(const std::string& path, std::string alias = "")` - Add a file to the bundle
- `void compile(const std::string& outputPath)` - Create the .mxa bundle

### AssetLoader

- `void load(const std::string& filePath)` - Load a .mxa bundle
- `std::vector<char> loadAsset(const std::string& name)` - Load a specific asset
- `void extract(const std::string& outputPath)` - Extract all assets to a directory
- `const std::vector<FileMetadata>& getFiles() const` - Get metadata for all files in the bundle

## File Format

.mxa files contain:
- File metadata (name, size, CRC32 checksum, data offset)
- Compressed file data
- Index for fast asset lookup
