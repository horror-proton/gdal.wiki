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

由于该函数非常常用, 对于 RVV 我们使用了宏和 C++ 模板元编程生成了更多的重载,
使得几乎所有连续的实数类型之间的转换都有了手动 SIMD 优化.

(`类型转换: 标量耗时 -> 优化后耗时 (加速比)`):
```
Byte -> UInt16 (packed) :	0.19 -> 0.13 (1.46)
Byte -> Int16 (packed) :	0.19 -> 0.12 (1.58)
Byte -> UInt32 (packed) :	0.2 -> 0.07 (2.86)
Byte -> Int32 (packed) :	0.2 -> 0.07 (2.86)
Byte -> Float32 (packed) :	0.24 -> 0.23 (1.04)
Byte -> Float64 (packed) :	0.28 -> 0.11 (2.55)
Byte -> UInt64 (packed) :	0.26 -> 0.09 (2.89)
Byte -> Int64 (packed) :	0.23 -> 0.09 (2.56)
Byte -> Int8 (packed) :	0.26 -> 0.04 (6.50)
UInt16 -> Byte (packed) :	0.29 -> 0.08 (3.62)
UInt16 -> Int16 (packed) :	0.31 -> 0.08 (3.88)
UInt16 -> UInt32 (packed) :	0.2 -> 0.27 (0.74)
UInt16 -> Int32 (packed) :	0.19 -> 0.27 (0.70)
UInt16 -> Float32 (packed) :	0.28 -> 0.28 (1.00)
UInt16 -> Float64 (packed) :	0.41 -> 0.51 (0.80)
UInt16 -> UInt64 (packed) :	0.38 -> 0.14 (2.71)
UInt16 -> Int64 (packed) :	0.4 -> 0.14 (2.86)
UInt16 -> Int8 (packed) :	0.26 -> 0.07 (3.71)
Int16 -> Byte (packed) :	0.49 -> 0.08 (6.12)
Int16 -> UInt16 (packed) :	0.42 -> 0.08 (5.25)
Int16 -> UInt32 (packed) :	0.47 -> 0.29 (1.62)
Int16 -> Int32 (packed) :	0.2 -> 0.26 (0.77)
Int16 -> Float32 (packed) :	0.28 -> 0.26 (1.08)
Int16 -> Float64 (packed) :	0.4 -> 0.5 (0.80)
Int16 -> UInt64 (packed) :	0.52 -> 0.48 (1.08)
Int16 -> Int64 (packed) :	0.4 -> 0.14 (2.86)
Int16 -> Int8 (packed) :	0.5 -> 0.08 (6.25)
UInt32 -> Byte (packed) :	0.31 -> 0.14 (2.21)
UInt32 -> UInt16 (packed) :	0.31 -> 0.18 (1.72)
UInt32 -> Int16 (packed) :	0.31 -> 0.19 (1.63)
UInt32 -> Int32 (packed) :	0.38 -> 0.17 (2.24)
UInt32 -> Float32 (packed) :	0.36 -> 0.17 (2.12)
UInt32 -> Float64 (packed) :	0.62 -> 0.56 (1.11)
UInt32 -> UInt64 (packed) :	0.89 -> 0.57 (1.56)
UInt32 -> Int64 (packed) :	0.41 -> 0.57 (0.72)
UInt32 -> Int8 (packed) :	0.31 -> 0.14 (2.21)
Int32 -> Byte (packed) :	0.39 -> 0.14 (2.79)
Int32 -> UInt16 (packed) :	0.43 -> 0.16 (2.69)
Int32 -> Int16 (packed) :	0.39 -> 0.16 (2.44)
Int32 -> UInt32 (packed) :	0.38 -> 0.17 (2.24)
Int32 -> Float32 (packed) :	0.36 -> 0.17 (2.12)
Int32 -> Float64 (packed) :	0.62 -> 0.54 (1.15)
Int32 -> UInt64 (packed) :	0.45 -> 0.59 (0.76)
Int32 -> Int64 (packed) :	0.89 -> 0.53 (1.68)
Int32 -> Int8 (packed) :	0.39 -> 0.14 (2.79)
Float32 -> Byte (packed) :	1.3 -> 0.15 (8.67)
Float32 -> UInt16 (packed) :	1.36 -> 0.18 (7.56)
Float32 -> Int16 (packed) :	1.92 -> 0.18 (10.67)
Float32 -> UInt32 (packed) :	0.64 -> 0.25 (2.56)
Float32 -> Int32 (packed) :	1.91 -> 0.25 (7.64)
Float32 -> Float64 (packed) :	0.56 -> 0.53 (1.06)
Float32 -> UInt64 (packed) :	0.75 -> 0.61 (1.23)
Float32 -> Int64 (packed) :	1.69 -> 0.6 (2.82)
Float32 -> Int8 (packed) :	1.68 -> 0.15 (11.20)
Float64 -> Byte (packed) :	1.52 -> 0.3 (5.07)
Float64 -> UInt16 (packed) :	1.53 -> 0.3 (5.10)
Float64 -> Int16 (packed) :	1.57 -> 0.31 (5.06)
Float64 -> UInt32 (packed) :	1.54 -> 0.36 (4.28)
Float64 -> Int32 (packed) :	1.79 -> 0.36 (4.97)
Float64 -> Float32 (packed) :	0.91 -> 0.5 (1.82)
Float64 -> UInt64 (packed) :	0.86 -> 0.67 (1.28)
Float64 -> Int64 (packed) :	1.77 -> 0.66 (2.68)
Float64 -> Int8 (packed) :	1.54 -> 0.31 (4.97)
UInt64 -> Byte (packed) :	0.36 -> 0.27 (1.33)
UInt64 -> UInt16 (packed) :	0.41 -> 0.27 (1.52)
UInt64 -> Int16 (packed) :	0.36 -> 0.27 (1.33)
UInt64 -> UInt32 (packed) :	0.38 -> 0.35 (1.09)
UInt64 -> Int32 (packed) :	0.41 -> 0.36 (1.14)
UInt64 -> Float32 (packed) :	0.41 -> 0.42 (0.98)
UInt64 -> Float64 (packed) :	0.64 -> 0.35 (1.83)
UInt64 -> Int64 (packed) :	0.62 -> 0.35 (1.77)
UInt64 -> Int8 (packed) :	0.36 -> 0.27 (1.33)
Int64 -> Byte (packed) :	0.53 -> 0.28 (1.89)
Int64 -> UInt16 (packed) :	0.49 -> 0.29 (1.69)
Int64 -> Int16 (packed) :	0.46 -> 0.29 (1.59)
Int64 -> UInt32 (packed) :	0.54 -> 0.34 (1.59)
Int64 -> Int32 (packed) :	0.47 -> 0.33 (1.42)
Int64 -> Float32 (packed) :	0.41 -> 0.42 (0.98)
Int64 -> Float64 (packed) :	0.64 -> 0.35 (1.83)
Int64 -> UInt64 (packed) :	0.71 -> 0.35 (2.03)
Int64 -> Int8 (packed) :	0.49 -> 0.29 (1.69)
Int8 -> Byte (packed) :	0.35 -> 0.04 (8.75)
Int8 -> UInt16 (packed) :	0.39 -> 0.13 (3.00)
Int8 -> Int16 (packed) :	0.2 -> 0.12 (1.67)
Int8 -> UInt32 (packed) :	0.39 -> 0.23 (1.70)
Int8 -> Int32 (packed) :	0.26 -> 0.07 (3.71)
Int8 -> Float32 (packed) :	0.27 -> 0.23 (1.17)
Int8 -> Float64 (packed) :	0.32 -> 0.11 (2.91)
Int8 -> UInt64 (packed) :	0.4 -> 0.1 (4.00)
Int8 -> Int64 (packed) :	0.24 -> 0.09 (2.67)
```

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

### `BuildOverviews`

对水平和垂直方向的卷积步骤 (`GDALResampleChunk_ConvolutionT`, `GDALResampleConvolutionHorizontal_3rows_SSE2`),
进行了简单的手动 SIMD 优化, 结果为:
```diff
- COMPRESS=NONE, NUM_THREADS=0: 52.07
+ COMPRESS=NONE, NUM_THREADS=0: 46.80
```
加速比约为 $1.1$, 优化不明显.
测试后推测是由于 `GDALResampleChunk_ConvolutionT` 函数
的 horizontal filter pass 阶段写入结果时的内存访问开销过大导致的.
可能可以通过修改循环顺序来优化, 但检查后发现较难修改.

### `downsample_integer_factor.py`

对原代码中特化的 6 个函数进行了手动 SIMD 优化, 结果为:
```diff
- testAverageUInt16(2): 17.795
+ testAverageUInt16(2): 14.037
- testRMSUInt16(2): 65.098
+ testRMSUInt16(2): 19.095
- testRMSUInt16_16383(2): 65.716
+ testRMSUInt16_16383(2): 19.760
- testAverageFloat32(2): 30.556
+ testAverageFloat32(2): 23.531
- testRMSFloat32(2): 64.076
+ testRMSFloat32(2): 38.405
- testAverage(2): 17.175
+ testAverage(2): 9.413
- testRMS(2): 66.108
+ testRMS(2): 13.484
```
加速比为 $1.3$ -- $4.9$.

### `gdalwarpkernel.cpp`

`GWKResampleNoMasks_SSE2_T`, `GWKCubic4Values`, `GWKComputeWeights` 等函数的手动 RVV 优化:
```diff
------------------------------------------------------------------------------------------------ benchmark: 4 tests -----------------------------------------------------------------------------------------------
-Name (time in ms)                         Min                    Max                   Mean             StdDev                 Median                IQR            Outliers     OPS            Rounds  Iterations
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
-test_gdalwarp[cubic-ALL_CPUS]      3,336.6864 (3.64)      3,363.2069 (3.61)      3,352.7370 (3.64)     11.0996 (1.57)      3,356.0240 (3.66)     17.8617 (1.84)          1;0  0.2983 (0.27)          5           1
-test_gdalwarp[cubic-1]            21,322.7847 (23.28)    21,475.9140 (23.02)    21,415.9952 (23.24)    59.3351 (8.42)     21,436.8400 (23.35)    76.4098 (7.88)          2;0  0.0467 (0.04)          5           1
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
+----------------------------------------------------------------------------------------------- benchmark: 4 tests -----------------------------------------------------------------------------------------------
+Name (time in ms)                         Min                    Max                   Mean             StdDev                 Median                IQR            Outliers     OPS            Rounds  Iterations
+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
+test_gdalwarp[cubic-ALL_CPUS]      2,751.8693 (3.06)      2,775.8320 (3.03)      2,764.2139 (3.04)     10.0437 (1.25)      2,761.8025 (3.04)     16.8799 (1.12)          2;0  0.3618 (0.33)          5           1
+test_gdalwarp[cubic-1]            16,344.6665 (18.17)    16,393.7318 (17.87)    16,378.9888 (18.04)    19.9449 (2.48)     16,383.3282 (18.04)    20.5413 (1.36)          1;0  0.0611 (0.06)          5           1
+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
```
单线程测试加速比约为 $1.3$, 多线程部分加速不明显.
TODO: 该文件中还存在 `Convolute4x4` 等函数可能可以进行 SIMD 优化.


## 部分 SIMD 优化状态

| 文件/函数 | sse2rvv.h | 手动 RVV 优化 |
| --- | --- | --- |
| `alg/gdal_rpc.cpp` `RPCEvaluate4` | Y | |
| `alg/gdalgridsse.cpp` `GDALGridInverseDistanceToAPower2NoSmoothingNoSearchSSE` | Y | |
| `alg/gdalpansharpen.cpp` `GDALPansharpenOperation::WeightedBroveyPositiveWeightsInternal` | Y | |
| `alg/gdalwarper.cpp` `GDALWarpSrcAlphaMasker` | ? | |
| `alg/gdalwarpkernel.cpp` | Y | Y |
| `alg/gdaldither.cpp` `FindNearestColor` | Y | |
| `apps/gdaldem_lib.cpp` `ApproxADivByInvSqrtB` | Y | |
| `apps/gdaldem_lib.cpp` `GDALHillshadeAlg_same_res_multisample` | Y | |
| `frmts/gti/gdaltileindexdataset.cpp` `CompositeSrcWithMaskIntoDest` | Y | |
| `frmts/png/filter_sse2_intrinsics.c` | ? | |
| `frmts/png/pngdataset.cpp` `PNGDataset::LoadWholeImage` | Y | |
| `gcore/rasterio.cpp` `GDALCopyWords` | | Y |
| `gcore/rasterio.cpp` `GDALUnrolledCopy` | | Y |
| `gcore/overview.cpp` `QuadraticMeanByteSSE2OrAVX2` | | Y |
| `gcore/overview.cpp` `AverageByteSSE2OrAVX2` | | Y |
| `gcore/overview.cpp` `QuadraticMeanUInt16SSE2OrAVX2` | | Y |
| `gcore/overview.cpp` `AverageUInt16SSE2OrAVX2` | | Y |
| `gcore/overview.cpp` `QuadraticMeanFloatSSE2OrAVX2` | | Y |
| `gcore/overview.cpp` `AverageFloatSSE2OrAVX2` | | Y |
| `gcore/overview.cpp` `GDALResampleChunk_ConvolutionT` | | Y |


## TODO

- 使用类似 [tile-benchmark](https://developmentseed.org/tile-benchmarking) 的工具生成数据用于性能测试
- 增加 clang 编译器的测试
- 检查其他地方是否存在 `loadu/storeu` 的内存对齐问题或直接将 `sse2rvv.h` 中的
   `loadu/storeu` 改为对内存对齐无要求的版本.
- 消除上面提到的负优化的情况
- 更好的 sse2rvv.h 以减少在 zvl256b 上的寄存器浪费?
- ...
