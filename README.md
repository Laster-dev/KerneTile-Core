# KerneTile-Core (Archived)

> **本仓库已合并至主仓库 [Laster-dev/KerneTile](https://github.com/Laster-dev/KerneTile) 的 `core/` 目录并停止单独维护。**
> 后续所有内核开发、Issue 与发版均在主仓库统一进行。

KerneTile 2D 瓦片光栅化与 GPU Compute 绘制内核。

## 导出 CMake 目标
- `KerneTile::engine`（`kernetile_engine`）
- `KerneTile::core`（`kernetile_core`）

## 独立编译与测试
```powershell
cmake -S . -B build -DBUILD_TESTING=ON
cmake --build build --config Release -j 8
ctest --test-dir build -C Release --output-on-failure
```
