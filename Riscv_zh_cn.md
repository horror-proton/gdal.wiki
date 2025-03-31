# RISC-V 编译指南

完整的编译指南可参考 [GDAL 官网站](https://gdal.org/en/stable/development/building_from_source.html)

## 1. 交叉编译方案

### 交叉编译工具链

根据 host 系统和目标系统安装合适的交叉编译工具链, 例如:
```bash
apt-get install g++-riscv64-linux-gnu cmake
```
### 准备依赖

准备包含依赖的目标系统 prefix, 可能需要的依赖有:

1. SQLite (PROJ 依赖)
2. GoogleTest (可选, 若不安装 CMake 会自动下载源码编译)


可以使用类似 `debootstrap`, `pacstrap` 等工具自动创建, 或手动下载安装包并解压, 例如:
```bash
mkdir -p prefix
dpkg -x libsqlite3-dev_xxx-xxx_riscv64.deb ./prefix
dpkg -x googletest_xxx-xxx_riscv64.deb ./prefix
```
---
创建 CMake toolchain 文件 `riscv64-linux-gnu.cmake` 例如:
```cmake
set(CMAKE_SYSTEM_NAME Linux)
set(CMAKE_SYSTEM_PROCESSOR riscv)

set(CMAKE_SYSROOT /usr/riscv64-linux-gnu)
set(CMAKE_STAGING_PREFIX /xxx-path-to-prefix)

set(CMAKE_C_COMPILER /usr/bin/riscv64-linux-gnu-gcc)
set(CMAKE_CXX_COMPILER /usr/bin/riscv64-linux-gnu-g++)
set(CMAKE_C_COMPILER_TARGET riscv64-linux-gnu)
set(CMAKE_CXX_COMPILER_TARGET riscv64-linux-gnu)

set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_PACKAGE ONLY)
```
---
编译 PROJ 项目, 如:
```bash
git clone https://github.com/OSGeo/PROJ.git
cd PROJ
cmake -B build --toolchain riscv64-linux-gnu.cmake \
    -DENABLE_CURL=OFF \
    -DENABLE_TIFF=OFF \
    -DTESTING_USE_NETWORK=OFF \
    -DCMAKE_INSTALL_PREFIX=/xxx-path-to-prefix

cmake --build build

cmake --install build --prefix /xxx-path-to-prefix/usr
```
如果 SQLite 动态库未能正确链接, 可能需要增加 `-DCMAKE_EXE_LINKER_FLAGS=/xxx-path-to-prefix/usr/lib/libsqlite3.so`


### 编译 GDAL

```bash
git clone https://github.com/OSGeo/gdal.git
cd gdal
cmake -B build --toolchain riscv64-linux-gnu.cmake \
    -DCMAKE_BUILD_TYPE=RelWithDebInfo \
    -DGTEST_LIBRARY=/xxx-path-to-prefix/usr/lib/libgtest.so \
    -DGTEST_INCLUDE_DIR=/xxx-path-to-prefix/usr/include \
    -DPROJ_DIR=/xxx-path-to-prefix/usr \
    -DGDAL_USE_SQLITE3=OFF \
    -DGDAL_USE_HDF5=OFF \
    -DGDAL_USE_TIFF=OFF \
    -DBUILD_TESTING=ON \
    -DBUILD_PYTHON_BINDINGS=ON \
    -DBUILD_CSHARP_BINDINGS=OFF \
    -DBUILD_JAVA_BINDINGS=OFF \
    ...
```
以上是可以运行测试的最小配置, 请根据需要开启或调整选项.

---

为了使 RVV 优化, `sse2rvv.h` 以及自动向量化能工作, 需要增加 v 扩展和 zvl 扩展,
例如对于 `VLEN=256b` 的设备:
```
-DCMAKE_C_FLAGS='-march=rv64gcv_zvl256b -mrvv-vector-bits=zvl'
-DCMAKE_CXX_FLAGS='-march=rv64gcv_zvl256b -mrvv-vector-bits=zvl'
```
> [!NOTE]
> 只有 `sse2rvv.h` 依赖 zvl 扩展, 不排除 `sse2rvv.h` 在未来被移除的可能.

---

若启用了 `BUILD_PYTHON_BINDINGS`, setuptools 可能无法正确使用交叉编译工具链.
一个不完全科学的解决方案是在编译时设置环境变量供 setuptools 读取, 例如:
```bash
export CC=riscv64-linux-gnu-gcc
export CXX=riscv64-linux-gnu-g++
export CFLAGS='-g --sysroot=...'
export CXXFLAGS=$CFLAGS
export SETUPTOOLS_EXT_SUFFIX=.cpython-312-riscv64-linux-gnu.so # 取决于目标系统的 Python 版本

cmake --build build
```

若后续发现 Python 模块 `osgeo._gdal` 模块无法正确加载, 请检查:
- `$PYTHONPATH` 是否包含 `build/swig/python` 的目录.
- `build/swig/python` 目录下是否存在 `osgeo/_gdal.cpython-XXX-riscv64-linux-gnu.so` 文件, 其中 `XXX` 为 Python 版本.
  并检查后缀是否与 `python -m sysconfig` 输出的 `EXT_SUFFIX` 一致.


# 运行与测试

编译完成后, 可以将生成的二进制文件拷贝到目标系统上运行.

也可使用 QEMU 在容器内运行, 应注意启用 zvl 扩展后目标系统的 VLEN 应该与编译时一致, 例如对于 `zvl256b`,
可以运行
```bash
qemu-riscv64-static -cpu rv64,v=on,vlen=256
```
这与 QEMU 的默认值不同, 为了能在容器中运行测试, 可能需要手动增加 `binfmt.d` 规则.

---

部分测试依赖环境变量来找到编译结果, 进入 `build` 目录后运行
```bash
. ./scripts/setdevenv.sh
```
来设置正确的环境变量.

---

单元测试位于 `build/autotest` 中, 可在该目录下运行 `pytest` 来执行测试.
性能测试程序和脚本位于 `build/perftests` 和, `perftests` 目录下.
详细的测试方法可参考上游文档 [GDAL 官网](https://gdal.org/en/stable/development/index.html).
