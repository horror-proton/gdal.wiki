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

### deinterleave

| | zvl256b + sse2rvv | scalar | 加速比 |
| --- | --- | --- | --- |
| 8b_3 | 8.93 | 26.71 | 2.99 |
| 8b_4 | 9.19 | 37.46 | 4.08 |
| 16b_3 | 3.72 | 15.68 | 4.22 |
| 16b_4 | 5.53 | 21.55 | 3.90 |


### minmax
| | | | |
| --- | --- | --- | --- |
| uint8 | 6488442.00 | 31715135.00 | 4.89 |
| int8 | 5976686.00 | 29078120.00 | 4.87 |
| uint16 | 12406627.00 | 31808052.00 | 2.56 |
| int16 | 11836038.00 | 26108896.00 | 2.21 |
| uint32 | 23562783.00 | 26108896.00 | 1.11 |
| int32 | 22382229.00 | 27801573.00 | 1.24 |
| float_nan | 25614096.00 | 132979996.00 | 5.19 |
| float | 23168945.00 | 132853789.00 | 5.73 |
| double_nan | 48399745.00 | 132856124.00 | 2.74 |
| double | 47396443.00 | 133072127.00 | 2.81 |


### strided to packed

| |  | |  |
| --- | --- | --- | --- |
| 2 | 10.45 | 11.84 | 1.13 |
| 3 | 13.12 | 15.04 | 1.15 |
| 4 | 15.77 | 17.68 | 1.12 |


### transpose
| |  | |  |
| --- | --- | --- | --- |
| H=2 | 1.33 | 7.56 | 5.68 |
| H=3 | 1.79 | 9.06 | 5.06 |
| H=4 | 1.89 | 6.16 | 3.26 |
| H=5 | 5.36 | 11.30 | 2.11 |
| H=17 | 9.65 | 35.13 | 3.64 |
| H=100 | 28.18 | 31.92 | 1.13 |
| H=1025 | 42.03 | 48.01 | 1.14 |
| H=10241 | 69.71 | 85.76 | 1.23 |


### invdist
| |  | |  |
| --- | --- | --- | --- |
| 50x50 | 0.68 | 6.99 | 10.21 |


### rpc
| |  | |  |
| --- | --- | --- | --- |
| rpc | 0.89 | 1.25 | 1.41 |



### overview
| |  | |  |
| --- | --- | --- | --- |
| NONE_0 | 49.94 | 54.03 | 1.08 |



### downsample integer factor
| |  | |  |
| --- | --- | --- | --- |
| testNearUInt16(2) | 0.57 | 0.57 | 1.01 |
| testAverageUInt16(2) | 1.44 | 1.85 | 1.29 |
| testRMSUInt16(2) | 1.87 | 6.61 | 3.54 |
| testRMSUInt16_16383(2) | 1.91 | 6.68 | 3.50 |
| testNearFloat32(2) | 0.57 | 0.95 | 1.66 |
| testAverageFloat32(2) | 2.23 | 3.30 | 1.48 |
| testRMSFloat32(2) | 2.68 | 6.58 | 2.45 |
| testNear(2) | 0.28 | 0.26 | 0.93 |
| testNear(4) | 0.12 | 0.12 | 1.01 |
| testAverage(2) | 0.87 | 1.81 | 2.09 |
| testAverageNoData(2) | 2.47 | 4.92 | 1.99 |
| testAverage(4) | 5.04 | 4.31 | 0.86 |
| testAverageNoData(4) | 6.64 | 7.56 | 1.14 |
| testRMS(2) | 1.32 | 6.69 | 5.05 |
| testRMS(4) | 7.41 | 6.04 | 0.82 |
| testCubic(2) | 34.27 | 53.60 | 1.56 |
| testCubic(4) | 27.92 | 32.16 | 1.15 |


### others
| |  | |  |
| --- | --- | --- | --- |
| test_composite_src_with_mask_into_dest | 594453.10 | 1656046.24 | 2.79 |
| test_gdaldem_hillshade | 1296238.86 | 10724242.47 | 8.27 |
| test_gdalwarp[cubic-1] | 17020831.50 | 20386448.09 | 1.20 |
| test_gdalwarp[cubic-ALL_CPUS] | 2812822.70 | 3343928.84 | 1.19 |
| test_gdalwarp[near-1] | 3466721.78 | 3495292.39 | 1.01 |
| test_gdalwarp[near-ALL_CPUS] | 984056.13 | 939708.25 | 0.95 |
| test_gtiff_build_overviews[AVERAGE-source_tiled] | 93340.65 | 157132.23 | 1.68 |
| test_gtiff_build_overviews[BILINEAR-source_tiled] | 2171765.34 | 2388555.43 | 1.10 |
| test_gtiff_build_overviews[CUBIC-source_tiled] | 2418534.56 | 2820465.47 | 1.17 |
| test_gtiff_build_overviews[CUBICSPLINE-source_tiled] | 2423677.26 | 2797283.74 | 1.15 |
| test_gtiff_build_overviews[GAUSS-source_tiled] | 853699.80 | 928080.12 | 1.09 |
| test_gtiff_build_overviews[LANCZOS-source_tiled] | 2781946.71 | 3318017.79 | 1.19 |
| test_gtiff_build_overviews[MODE-source_tiled] | 794546.19 | 799507.47 | 1.01 |
| test_gtiff_build_overviews[NEAREST-source_tiled] | 97312.76 | 100573.66 | 1.03 |
| test_gtiff_build_overviews[RMS-source_tiled] | 109302.20 | 348875.45 | 3.19 |
| test_gtiff_byte | 551.02 | 542.68 | 0.98 |
| test_gtiff_byte_get_srs | 8581.51 | 8530.40 | 0.99 |
| test_gtiff_create_copy[dest_default-source_default] | 552902.11 | 684745.43 | 1.24 |
| test_gtiff_create_copy[dest_default-source_tiled] | 551346.68 | 682021.04 | 1.24 |
| test_gtiff_create_copy[dest_tiled_lzw_all_cpus-source_default] | 392358.02 | 498165.47 | 1.27 |
| test_gtiff_create_copy[dest_tiled_lzw_all_cpus-source_tiled] | 393376.80 | 504185.42 | 1.28 |
| test_gtiff_create_copy[dest_tiled_lzw-source_default] | 1123890.52 | 1202641.21 | 1.07 |
| test_gtiff_create_copy[dest_tiled_lzw-source_tiled] | 1106969.02 | 1223939.61 | 1.11 |
| test_gtiff_create_copy[dest_tiled-source_default] | 645151.84 | 690708.66 | 1.07 |
| test_gtiff_create_copy[dest_tiled-source_tiled] | 646122.03 | 691020.91 | 1.07 |
| test_gtiff_multithread_write[False] | 4541404.37 | 4444205.71 | 0.98 |
| test_gtiff_multithread_write[True] | 4602689.71 | 4529744.72 | 0.98 |
| test_ogr2ogr[50000] | 2372317.07 | 2408226.51 | 1.02 |
| test_ogr2ogr_reproject[10000] | 516109.00 | 520293.11 | 1.01 |
| test_ogr_gpkg_create | 6067269.11 | 5846498.26 | 0.96 |
| test_ogr_gpkg_spatial_index | 749023.09 | 742728.76 | 0.99 |
| test_rgb2pct | 1121291.53 | 6911827.44 | 6.16 |
| test_vrtpansharpen[3-1] | 439131.45 | 1248013.41 | 2.84 |
| test_vrtpansharpen[3-2] | 862886.82 | 2045985.24 | 2.37 |
| test_vrtpansharpen[4-1] | 595621.07 | 2462105.82 | 4.13 |
| test_vrtpansharpen[4-2] | 1010289.28 | 2755122.64 | 2.73 |



## 部分 SIMD 优化状态

| 文件/函数 | sse2rvv.h | 手动 RVV 优化 |
| --- | --- | --- |
| `alg/gdal_rpc.cpp` `RPCEvaluate4` | | Y |
| `alg/gdalgridsse.cpp` `GDALGridInverseDistanceToAPower2NoSmoothingNoSearchSSE` | | Y |
| `alg/gdalpansharpen.cpp` `GDALPansharpenOperation::WeightedBroveyPositiveWeightsInternal` | | Y |
| `alg/gdalwarper.cpp` `GDALWarpSrcAlphaMasker` | ? | |
| `alg/gdalwarpkernel.cpp` | Y | Y |
| `alg/gdaldither.cpp` `FindNearestColor` | | Y |
| `apps/gdaldem_lib.cpp` `GDALHillshadeAlg_same_res_multisample` | | Y |
| `frmts/gti/gdaltileindexdataset.cpp` `CompositeSrcWithMaskIntoDest` | | Y |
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
