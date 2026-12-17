# 安装指南

本文档提供基于鲲鹏优化的Protocol Buffers的详细编译安装步骤。

## 环境要求

| 软件 | 版本要求 | 说明 |
| ------ | ---------- | ------ |
| 硬件配置 | 鲲鹏950处理器 | 支持NEON/SVE/SVE2指令集 |
| 操作系统 | openEuler 22.03 LTS SP3<br>openEuler 24.03 LTS SP3 | Linux发行版 |
| 编译器 | clang 16.0.6 <br>GCC 12.3.1 | 支持C++23标准 |
| CMake | 3.20或更高版本 | 构建工具 |
| Bazel | 7.0+（可选） | 替代构建系统 |

Protobuf和Abseil要求CMake 3.16或更高版本。本指南的测试命令使用了CMake 3.20引入的 `ctest --test-dir`，因此完成本指南的构建、安装和测试流程需要CMake 3.20或更高版本。

## 获取代码

获取上游Protobuf `v33.0`，下载并应用BoostKit `master` 分支的鲲鹏优化补丁。

```bash
git clone --recursive -b v33.0 https://github.com/protocolbuffers/protobuf.git
cd protobuf
curl -fL https://raw.gitcode.com/boostkit/protobuf/raw/master/kunpeng_opti_v33.0.patch -o ../kunpeng_opti_v33.0.patch
git apply --check ../kunpeng_opti_v33.0.patch
git apply ../kunpeng_opti_v33.0.patch
```

## 编译安装

### 基础编译（基线版本）

默认编译会支持通用的ARM架构，适用于各种ARM处理器。

1. 设置安装目录。

   ```bash
   export PROTOBUF_INSTALL_DIR=$HOME/.local/protobuf
   ```

2. 配置构建。

   ```bash
   cmake -B build \
     -Dprotobuf_FORCE_FETCH_DEPENDENCIES=ON \
     -Dprotobuf_BUILD_SHARED_LIBS=ON \
     -DCMAKE_CXX_STANDARD=17 \
     -DCMAKE_BUILD_TYPE=Release \
     -DCMAKE_INSTALL_PREFIX=${PROTOBUF_INSTALL_DIR}
   ```

3. 编译。

   ```bash
   cmake --build build -j
   ```

4. 安装。

   ```bash
   cmake --install build
   ```

### SVE2优化编译（鲲鹏950处理器）

启用SVE2编译选项以充分发挥鲲鹏处理器的优化性能。

不支持SVE2的处理器使用基础编译。

1. 设置安装目录。

   ```bash
   export PROTOBUF_INSTALL_DIR=$HOME/.local/protobuf-opt
   ```

2. 配置构建并启用SVE2支持，开启C++23优化。

   ```bash
   cmake -B build \
     -Dprotobuf_FORCE_FETCH_DEPENDENCIES=ON \
     -Dprotobuf_BUILD_SHARED_LIBS=ON \
     -DCMAKE_CXX_STANDARD=23 \
     -DCMAKE_BUILD_TYPE=Release \
     -DCMAKE_CXX_FLAGS="-O3 -march=armv8.5-a+crc+sve+sve2+sve2-bitperm" \
     -DCMAKE_INSTALL_PREFIX=${PROTOBUF_INSTALL_DIR}
   ```

   **进阶优化选项**（可选，适用于追求极致性能的场景）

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

3. 编译。

   ```bash
   cmake --build build -j
   ```

4. 安装。

   ```bash
   cmake --install build
   ```

### 编译选项说明

| 选项 | 说明 | 默认值 |
| ------ | ------ | -------- |
| `CMAKE_BUILD_TYPE` | 构建类型（Debug/Release/RelWithDebInfo）。 | Release |
| `protobuf_FORCE_FETCH_DEPENDENCIES` | 强制从网络获取依赖项（Abseil等），推荐开启。 | OFF |
| `protobuf_BUILD_SHARED_LIBS` | 构建共享库而非静态库。 | OFF |
| `CMAKE_CXX_STANDARD` | C++标准版本（推荐17或23）。 | 17 |
| `CMAKE_CXX_FLAGS` | 编译器标志（-march启用SVE2优化）。 | - |
| `CMAKE_INSTALL_PREFIX` | 安装路径。 | /usr/local |
| `protobuf_BUILD_TESTS` | 编译测试。 | ON |
| `protobuf_BUILD_CONFORMANCE` | 构建一致性测试。 | OFF |

## 安装验证

安装完成后，通过以下命令查看动态库是否安装成功。

```bash
ls -la ${PROTOBUF_INSTALL_DIR}/lib*/libprotobuf*
```

预期输出如下信息则安装成功。

```output
lrwxrwxrwx. 1 user user      26 Mar 20 12:19 libprotobuf-lite.so -> libprotobuf-lite.so.33.0.0
-rwxr-xr-x. 1 user user 1138776 Mar 20 12:16 libprotobuf-lite.so.33.0.0
lrwxrwxrwx. 1 user user      21 Mar 20 12:19 libprotobuf.so -> libprotobuf.so.33.0.0
-rwxr-xr-x. 1 user user 4996960 Mar 20 12:16 libprotobuf.so.33.0.0
```

编译和链接使用Protobuf的C++程序时，建议使用 `pkg-config --cflags --libs protobuf` 获取所需的编译和链接参数。请将实际安装目录下的 `lib/pkgconfig` 或 `lib64/pkgconfig` 加入 `PKG_CONFIG_PATH`。完整示例请参见《[快速入门](./quick_start.md)》。

## 运行测试

如需使用 `ctest` 运行测试，请在配置时使用 `-Dprotobuf_BUILD_TESTS=ON`，然后编译项目。如需跳过测试的编译，请在配置时使用 `-Dprotobuf_BUILD_TESTS=OFF`。

1. 创建临时目录。

   ```bash
   tmp=$(mktemp -d)
   ```

2. 运行所有测试。

   ```bash
   TEST_TEMPDIR=$tmp ctest --test-dir build --verbose
   ```

3. 运行特定测试。

   ```bash
   TEST_TEMPDIR=$tmp ctest --test-dir build -R message_test
   ```

4. 并行运行测试。

   ```bash
   TEST_TEMPDIR=$tmp ctest --test-dir build --progress --output-on-failure --parallel $(nproc)
   ```

## 修订记录
 
| 文档版本 | 发布日期 | 修改说明 |
| :--- | :--- | :--- |
| 01 | 2026-06-30 | 第一次正式发布。 |
