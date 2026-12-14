# Installation Guide

This document describes how to compile and install Kunpeng-optimized Protocol Buffers (Protobuf).

## Environment Requirements

| Item| Version Requirement| Description|
| ------ | ---------- | ------ |
| Hardware | Kunpeng 950 processor | Supports the NEON/SVE/SVE2 instruction set. |
| OS| openEuler 22.03 LTS SP3<br>openEuler 24.03 LTS SP3 | Linux Distribution|
| Compiler| Clang 16.0.6 <br>GCC 12.3.1 | Supports the C++23 standard.|
| CMake | 3.20 or later| Build tool|
| Bazel | 7.0+ (optional)| Alternative build system|

Protobuf and Abseil require CMake 3.16 or later. The test commands in this guide use `ctest --test-dir`, introduced in CMake 3.20, so CMake 3.20 or later is required to complete the build, installation, and test steps in this guide.

## Obtaining Code

Obtain upstream Protobuf `v33.0`, then download and apply the Kunpeng optimization patch from the BoostKit `master` branch.

```bash
git clone --recursive -b v33.0 https://github.com/protocolbuffers/protobuf.git
cd protobuf
curl -fL https://raw.gitcode.com/boostkit/protobuf/raw/master/kunpeng_opti_v33.0.patch -o ../kunpeng_opti_v33.0.patch
git apply --check ../kunpeng_opti_v33.0.patch
git apply ../kunpeng_opti_v33.0.patch
```

## Compilation and Installation

### Baseline Compilation

The default compilation supports the generic Arm architecture and is applicable to various Arm processors.

1. Set the installation directory.

   ```bash
   export PROTOBUF_INSTALL_DIR=$HOME/.local/protobuf
   ```

2. Configure the build.

   ```bash 
   cmake -B build \
     -Dprotobuf_FORCE_FETCH_DEPENDENCIES=ON \
     -Dprotobuf_BUILD_SHARED_LIBS=ON \
     -DCMAKE_CXX_STANDARD=17 \
     -DCMAKE_BUILD_TYPE=Release \
     -DCMAKE_INSTALL_PREFIX=${PROTOBUF_INSTALL_DIR}
   ```

3. Compile.

   ```bash
   cmake --build build -j
   ```

4. Install.

   ```bash
   cmake --install build
   ```

### SVE2 Optimized Compilation (Kunpeng 950 Processor)

Enable SVE2 compilation options to fully leverage the optimized performance of Kunpeng processors.

Use baseline compilation for processors that do not support SVE2.

1. Set the installation directory.

   ```bash
   export PROTOBUF_INSTALL_DIR=$HOME/.local/protobuf-opt
   ```

2. Configure the build and enable the SVE2 support for C++23 optimization.

   ```bash 
   cmake -B build \
     -Dprotobuf_FORCE_FETCH_DEPENDENCIES=ON \
     -Dprotobuf_BUILD_SHARED_LIBS=ON \
     -DCMAKE_CXX_STANDARD=23 \
     -DCMAKE_BUILD_TYPE=Release \
     -DCMAKE_CXX_FLAGS="-O3 -march=armv8.5-a+crc+sve+sve2+sve2-bitperm -mtune=native" \
     -DCMAKE_INSTALL_PREFIX=${PROTOBUF_INSTALL_DIR}
   ```

   **Advanced optimization options** (Optional, applicable to scenarios pursuing ultimate performance)

   ```bash
   cmake -B build \
     -Dprotobuf_FORCE_FETCH_DEPENDENCIES=ON \
     -Dprotobuf_BUILD_SHARED_LIBS=ON \
     -DCMAKE_CXX_STANDARD=23 \
     -DCMAKE_BUILD_TYPE=Release \
     -DCMAKE_CXX_FLAGS="-O3 -march=armv8.5-a+crc+sve+sve2+sve2-bitperm -flto=thin -fno-plt -fstrict-vtable-pointers" \
     -DCMAKE_EXE_LINKER_FLAGS="-fuse-ld=lld -Wl,-mllvm,-inline-threshold=1350" \
     -DCMAKE_SHARED_LINKER_FLAGS="-fuse-ld=lld -Wl,-mllvm,-inline-threshold=1350" \
     -DCMAKE_INSTALL_PREFIX=${PROTOBUF_INSTALL_DIR}
   ```

3. Compile.

   ```bash
   cmake --build build -j
   ```

4. Install.

   ```bash
   cmake --install build
   ```

### Compilation Option Description

| Option | Description | Default Value |
| ------ | ------ | -------- |
| `CMAKE_BUILD_TYPE` | Build type (Debug/Release/RelWithDebInfo). | Release |
| `protobuf_FORCE_FETCH_DEPENDENCIES` | Forces dependencies (such as Abseil) to be fetched from the network. Enabling this is recommended. | OFF |
| `protobuf_BUILD_SHARED_LIBS` | Builds shared libraries instead of static libraries. | OFF |
| `CMAKE_CXX_STANDARD` | C++ standard version (17 or 23 is recommended). | 17 |
| `CMAKE_CXX_FLAGS` | Compiler flags (e.g., `-march` to enable SVE2 optimization). | - |
| `CMAKE_INSTALL_PREFIX` | Installation path. | /usr/local |
| `protobuf_BUILD_TESTS` | Builds tests. | ON |
| `protobuf_BUILD_CONFORMANCE` | Builds conformance tests. | OFF |

## Installation Verification

After the installation is complete, run the following command to verify whether the dynamic libraries are successfully installed:

```bash
ls -la ${PROTOBUF_INSTALL_DIR}/lib*/libprotobuf*
```

The installation is successful if the expected output resembles the following:

```text
lrwxrwxrwx. 1 user user      26 Mar 20 12:19 libprotobuf-lite.so -> libprotobuf-lite.so.33.0.0
-rwxr-xr-x. 1 user user 1138776 Mar 20 12:16 libprotobuf-lite.so.33.0.0
lrwxrwxrwx. 1 user user      21 Mar 20 12:19 libprotobuf.so -> libprotobuf.so.33.0.0
-rwxr-xr-x. 1 user user 4996960 Mar 20 12:16 libprotobuf.so.33.0.0
```

When compiling and linking C++ programs that use Protobuf, use `pkg-config --cflags --libs protobuf` to obtain the required compiler and linker flags. Add `lib/pkgconfig` or `lib64/pkgconfig` under the actual installation directory to `PKG_CONFIG_PATH`. For a complete example, see [Quick Start](./quick_start.md).

## Running Tests

To run the tests with `ctest`, configure with `-Dprotobuf_BUILD_TESTS=ON` and build the project. To skip building tests, configure with `-Dprotobuf_BUILD_TESTS=OFF`.

1. Create a temporary directory.

   ```bash
   tmp=$(mktemp -d)
   ```

2. Run all tests.

   ```bash
   TEST_TEMPDIR=$tmp ctest --test-dir build --verbose
   ```

3. Run a specific test.

   ```bash
   TEST_TEMPDIR=$tmp ctest --test-dir build -R message_test
   ```

4. Run tests in parallel.

   ```bash
   TEST_TEMPDIR=$tmp ctest --test-dir build --progress --output-on-failure --parallel $(nproc)
   ```
