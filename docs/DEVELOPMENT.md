# 开发者文档

本页提供 Vitro 桌面的本地构建与参与贡献入口。

## 环境要求

- Windows 10 19041 及以上（推荐 Windows 11）
- Python 3.10+
- 带 C++ 工作负载和 Windows SDK 的 Visual Studio 或 Build Tools（CMake 3.25+）
- [Inno Setup 6](https://jrsoftware.org/isinfo.php)（仅构建安装包时需要）

## 本地构建

```powershell
./tools/build.ps1 -Fast -Development  # 日常开发构建
./tools/build.ps1 -Fast               # 本地测试版打包
./tools/build.ps1 -Ninja              # 完整发布安装包（需要 Inno Setup 6）
```

## 扩展与贡献

- **小组件开发**：详见 [小组件开发指南](WIDGETS.md)。
- **参与贡献**：请将 Pull Request 提交至 `main` 分支，详见 [贡献指南](../CONTRIBUTING.md)。
