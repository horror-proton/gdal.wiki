# RVV 优化性能测试报告 (WIP)

1. 使用 [sse2rvv](https://github.com/pattonkan/sse2rvv) 使 GDAL 中的手动
SIMD 优化能在 RVV 上运行.
2. 向 `gcore/rasterio.cpp` 手动增加部分 RVV 优化.
3. ... (WIP)

## 构建环境

- 编译器: GCC 14.2.0
- 优化选项: `-O2` 和 `-O2 -march=rv64gcv_zvl256b -mrvv-vector-bits=zvl`
- 使用的依赖:
  - [PROJ](https://github.com/OSGeo/PROJ): 源代码编译, 默认编译选项
  - libstdc++, GoogleTest, SQLite: 系统库, 来自 archriscv 镜像
  - Python 3.12.2: 运行测试脚本, 来自目标系统

- 部分功能相关的选项 (部分与 RVV 优化关联不大的功能被关闭)
  - GPROJ:
    ```
    -DENABLE_TIFF=OFF
    -DENABLE_CURL=OFF
    -DBUILD_PROJSYNC=OFF
    -DTESTING_USE_NETWORK=OFF
    ```
  - GDAL:
    ```
    -DBUILD_TESTING=ON
    -DGDAL_USE_HDF5=OFF
    -DGDAL_USE_TIFF=OFF
    -DBUILD_CSHARP_BINDINGS=OFF
    -DBUILD_JAVA_BINDINGS=OFF
    -DBUILD_PYTHON_BINDINGS=ON
    ```

## 测试设备

- CPU: Spacemit X60

## 测试脚本

- `autotest/cpp` 中的单元测试
- `perftests` 中 SIMD 相关的性能测试

## 测试结果 (WIP)

### 数据类型转换

该部分测试了不同类型 (共 16 种) 数组之间的转换函数 (`GDALCopyWords`) 的性能.
由于组合较多, `GDALCopyWords` 有一个默认的标量实现, 对于常用的转换增加了手动优
化后的重载 (见 `gcore/rasterio.cpp`).

由于大部分组合都回落到标量实现, 很多组合的性能与优化前相近,
下面只列出有明显优化和负优化的组合.

以下是一些有明显性能提升的组合 (`类型转换: 标量耗时 -> 优化后耗时 (加速比)`):
```
Byte -> Byte (packed) :	0.09 -> 0.07 (1.29)
Byte -> UInt16 (packed) :	0.2 -> 0.15 (1.33)
Byte -> Int16 (packed) :	0.2 -> 0.15 (1.33)
Byte -> Float64 (packed) :	0.33 -> 0.11 (3.00)
UInt16 -> Byte (packed) :	0.26 -> 0.07 (3.71)
UInt16 -> UInt16 (packed) :	0.2 -> 0.14 (1.43)
UInt16 -> Int16 (packed) :	0.32 -> 0.08 (4.00)
UInt16 -> Float32 (packed) :	0.4 -> 0.32 (1.25)
UInt16 -> CInt16 (packed) :	0.5 -> 0.39 (1.28)
Int16 -> Byte :	1.12 -> 0.83 (1.35)
Int16 -> Byte (packed) :	0.48 -> 0.35 (1.37)
Int16 -> Int16 (packed) :	0.29 -> 0.14 (2.07)
Int16 -> UInt32 :	1.09 -> 0.78 (1.40)
Int16 -> UInt32 (packed) :	0.61 -> 0.39 (1.56)
Int16 -> UInt64 :	1.08 -> 0.77 (1.40)
Int16 -> Int8 :	1.07 -> 0.82 (1.30)
Int16 -> Int8 (packed) :	0.45 -> 0.35 (1.29)
UInt32 -> UInt32 (packed) :	0.47 -> 0.3 (1.57)
UInt32 -> CFloat32 (packed) :	0.94 -> 0.52 (1.81)
UInt32 -> Int64 (packed) :	1.07 -> 0.85 (1.26)
Int32 -> UInt16 :	1.04 -> 0.83 (1.25)
Int32 -> Int32 (packed) :	0.54 -> 0.31 (1.74)
Int32 -> CFloat32 (packed) :	0.84 -> 0.52 (1.62)
Int32 -> Int64 (packed) :	1.11 -> 0.88 (1.26)
Float32 -> Byte (packed) :	1.28 -> 0.47 (2.72)
Float32 -> UInt16 (packed) :	1.34 -> 0.38 (3.53)
Float32 -> Int16 (packed) :	1.9 -> 0.66 (2.88)
Float32 -> Int32 :	2.38 -> 1.1 (2.16)
Float32 -> Int32 (packed) :	1.87 -> 0.67 (2.79)
Float32 -> Float32 (packed) :	0.45 -> 0.31 (1.45)
Float32 -> Int64 :	2.1 -> 1.11 (1.89)
Float32 -> Int64 (packed) :	1.64 -> 0.77 (2.13)
Float64 -> Float64 (packed) :	1.12 -> 0.62 (1.81)
Float64 -> Int64 :	2.11 -> 1.16 (1.82)
Float64 -> Int64 (packed) :	1.76 -> 0.93 (1.89)
CInt16 -> Byte :	1.14 -> 0.82 (1.39)
CInt16 -> UInt16 :	1.05 -> 0.83 (1.27)
CInt16 -> UInt32 :	1.06 -> 0.77 (1.38)
CInt16 -> UInt32 (packed) :	0.61 -> 0.4 (1.52)
CInt16 -> CInt16 (packed) :	0.49 -> 0.3 (1.63)
CInt16 -> CInt32 (packed) :	1.01 -> 0.76 (1.33)
CInt16 -> CFloat32 :	1.13 -> 0.71 (1.59)
CInt16 -> CFloat32 (packed) :	1.03 -> 0.75 (1.37)
CInt16 -> UInt64 :	1.07 -> 0.78 (1.37)
CInt16 -> Int8 :	1.08 -> 0.82 (1.32)
CInt32 -> CInt32 (packed) :	1.19 -> 0.63 (1.89)
CInt32 -> CFloat32 :	1.07 -> 0.75 (1.43)
CFloat32 -> Int32 :	2.38 -> 1.11 (2.14)
CFloat32 -> Int32 (packed) :	1.97 -> 0.78 (2.53)
CFloat32 -> CInt32 :	4.01 -> 2.15 (1.87)
CFloat32 -> CInt32 (packed) :	3.71 -> 2.0 (1.85)
CFloat32 -> CFloat32 (packed) :	1.08 -> 0.63 (1.71)
CFloat32 -> Int64 :	2.11 -> 1.13 (1.87)
CFloat32 -> Int64 (packed) :	1.76 -> 0.9 (1.96)
CFloat64 -> CFloat64 :	2.48 -> 1.26 (1.97)
CFloat64 -> CFloat64 (packed) :	2.52 -> 1.28 (1.97)
CFloat64 -> Int64 :	2.1 -> 1.15 (1.83)
CFloat64 -> Int64 (packed) :	1.93 -> 1.09 (1.77)
UInt64 -> Float64 (packed) :	0.63 -> 0.48 (1.31)
UInt64 -> UInt64 (packed) :	1.15 -> 0.63 (1.83)
Int64 -> UInt32 :	1.04 -> 0.82 (1.27)
Int64 -> Float64 (packed) :	0.64 -> 0.48 (1.33)
Int64 -> UInt64 (packed) :	0.72 -> 0.48 (1.50)
Int64 -> Int64 (packed) :	1.17 -> 0.63 (1.86)
Int8 -> UInt16 :	1.07 -> 0.77 (1.39)
Int8 -> UInt16 (packed) :	0.39 -> 0.29 (1.34)
Int8 -> UInt32 :	1.07 -> 0.78 (1.37)
Int8 -> UInt32 (packed) :	0.4 -> 0.29 (1.38)
Int8 -> UInt64 :	1.05 -> 0.77 (1.36)
Int8 -> Int8 (packed) :	0.09 -> 0.07 (1.29)
Float16 -> Float16 (packed) :	0.27 -> 0.15 (1.80)
CFloat16 -> CFloat16 (packed) :	0.54 -> 0.31 (1.74)
```
上面也出现了很多没有手动 SIMD 优化的组合, 优化前后调用的代码是相同的,
推测性提升能来自自动向量化.

出现明显负优化的组合为:
```
Byte -> UInt64 (packed) :	0.25 -> 0.35 (0.71)
Byte -> Int64 (packed) :	0.24 -> 0.35 (0.69)
Int16 -> Int32 (packed) :	0.26 -> 0.43 (0.60)
UInt32 -> Byte (packed) :	0.3 -> 0.41 (0.73)
UInt32 -> Int8 (packed) :	0.3 -> 0.41 (0.73)
Int32 -> CInt32 (packed) :	0.46 -> 0.69 (0.67)
Int32 -> UInt64 (packed) :	0.45 -> 0.89 (0.51)
Float32 -> CFloat32 (packed) :	0.52 -> 0.72 (0.72)
CInt16 -> Int32 (packed) :	0.33 -> 0.45 (0.73)
UInt64 -> Byte (packed) :	0.4 -> 0.55 (0.73)
UInt64 -> UInt16 (packed) :	0.37 -> 0.51 (0.73)
UInt64 -> Int16 (packed) :	0.36 -> 0.51 (0.71)
UInt64 -> Int8 (packed) :	0.36 -> 0.55 (0.65)
Int64 -> Int8 (packed) :	0.44 -> 0.59 (0.75)
Int8 -> Int16 (packed) :	0.2 -> 0.33 (0.61)
Int8 -> Int32 (packed) :	0.23 -> 0.33 (0.70)
Int8 -> Int64 (packed) :	0.24 -> 0.35 (0.69)
```
这些组合都没有手动 SIMD 优化, 推测性能降低是自动向量化导致的.

---

该测试中还包括 stride Byte -> packed Byte 的性能测试, 结果为:
```diff
- 2-byte stride Byte ->packed Byte : 11.83
+ 2-byte stride Byte ->packed Byte : 10.52

- 3-byte stride Byte ->packed Byte : 15.03
+ 3-byte stride Byte ->packed Byte : 13.16

- 4-byte stride Byte ->packed Byte : 17.63
+ 4-byte stride Byte ->packed Byte : 15.81
```
加速比约为 $1.1$.

---

```diff
-GDALDeinterleave Byte 3 : 37.16
+GDALDeinterleave Byte 3 : 6.75

-GDALDeinterleave Byte 4 : 51.29
+GDALDeinterleave Byte 4 : 8.76

-GDALDeinterleave UInt16 3 : 16.10
+GDALDeinterleave UInt16 3 : 6.73

-GDALDeinterleave UInt16 4 : 21.66
+GDALDeinterleave UInt16 4 : 8.78
```
加速比约为 $2.4$ -- $6.3$.

---

```diff
-W=1048577, H=2, reducFactor=1: 6.32 sec
+W=1048577, H=2, reducFactor=1: 1.52 sec

-W=1048577, H=3, reducFactor=1: 6.80 sec
+W=1048577, H=3, reducFactor=1: 1.69 sec

-W=1048577, H=4, reducFactor=1: 6.14 sec
+W=1048577, H=4, reducFactor=1: 1.89 sec

-W=1048577, H=5, reducFactor=1: 9.35 sec
+W=1048577, H=5, reducFactor=1: 18.56 sec

-W=1048577, H=17, reducFactor=10: 35.07 sec
+W=1048577, H=17, reducFactor=10: 43.06 sec

-W=1048577, H=100, reducFactor=10: 50.56 sec
+W=1048577, H=100, reducFactor=10: 56.92 sec

-W=71681, H=1025, reducFactor=10: 47.11 sec
+W=71681, H=1025, reducFactor=10: 50.84 sec

-W=7169, H=10241, reducFactor=10: 81.24 sec
+W=7169, H=10241, reducFactor=10: 66.18 sec
```
加速比约为 $0.9$ -- $4.1$.
$H \leq 4$ 时优化明显, 而 $H \geq 5$ 后出有一定负优化, 待进一步研究.

---

`BuildOverviews`
```diff
- COMPRESS=NONE, NUM_THREADS=0: 217.27
+ COMPRESS=NONE, NUM_THREADS=0: 241.21
```
加速比约为 $0.9$, 存在一定的负优化, 可能需要手动优化
`GDALResampleConvolutionHorizontal_3rows` 函数?

## TODO

- 增加 clang 编译器的测试
- 检查其他地方是否存在 `loadu/storeu` 的内存对齐问题或直接将 `sse2rvv.h` 中的
   `loadu/storeu` 改为对内存对齐无要求的版本.
- 使用模板元编程生成更多的 `GDALCopyWordsT` 和 `GDALUnrolledCopy` (见 `rasterio_rvv.hpp`)
- 消除上面提到的负优化的情况
- 检查是否还有性能测试未覆盖到的手动 SIMD 优化
- 更好的 sse2rvv.h 以减少在 zvl256b 上的寄存器浪费?
- ...
