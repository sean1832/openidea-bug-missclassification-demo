# OpenIDEA: 原生 C++ 项目被识别为 .NET 项目

最小复现仓库。根目录包含一个 .NET 解决方案, `Native/` 包含一个 CMake C++ 项目。

## 环境要求

- Windows 11
- .NET SDK 10
- CMake (使用 Visual Studio 2026 时需 4.2 或更高版本)
- Visual Studio 2022 或 2026, 已安装 "使用 C++ 的桌面开发" 工作负载

## 复现步骤

1. 在仓库根目录生成原生解决方案, 按已安装的 Visual Studio 版本选择一条命令:

   ```powershell
   # Visual Studio 2022, 生成 Native.sln
   cmake -S Native -B Native/build -G "Visual Studio 17 2022"

   # Visual Studio 2026, 生成 Native.slnx
   cmake -S Native -B Native/build -G "Visual Studio 18 2026"
   ```

   切换生成器前请先删除 `Native/build`。

2. 在 OpenIDEA 中打开仓库根目录。
3. 切换至 Solution 视图。
4. 展开 `Native` 解决方案及其项目节点。
5. 在 `files.exclude` 中排除 `Native/build`, 再次观察 Solution 视图:

   ```json
   {
     "files.exclude": {
       "**/Native/build": true
     }
   }
   ```

## 实际行为

- `Managed` 与 `Native` 解决方案同时显示。
- `Native`, `ALL_BUILD`, `ZERO_CHECK` 被标记为 .NET 项目。
- 无法通过 `Native` 项目节点浏览 `main.cpp`。
- `files.exclude` 不影响 Solution 视图。

## 预期行为

- 区分 .NET 项目与原生 C++ 项目。
- 支持浏览原生项目的源代码。若暂不支持, 则不标记为 .NET 项目。
- 允许用户从 Solution 视图中排除指定的解决方案, 且不影响解决方案文件, 构建配置和 Project 视图。

## 目录结构

`Native/build/` 由 CMake 生成, 包含本机绝对路径, 因此不提交到仓库。

```
.
├── Managed.sln
├── Managed.Core/
│   ├── Managed.Core.csproj
│   └── Class1.cs
└── Native/
    ├── CMakeLists.txt
    ├── main.cpp
    └── build/                  (步骤 1 生成)
        ├── Native.sln          (VS 2026 为 Native.slnx)
        ├── Native.vcxproj
        ├── ALL_BUILD.vcxproj
        └── ZERO_CHECK.vcxproj
```
