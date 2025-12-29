# 服装店智能管理系统（Qt 版）

简体中文说明（主） | English summary below

## 项目概述
本项目为一套面向中小型服装店的桌面管理系统，使用 Qt 开发，数据库存储在本地（推荐 SQLite），支持条码扫码入库与销售、库存管理、供应商与成本录入、按时间统计营业额/毛利/净利并导出报表。目标平台优先为 Windows（也可构建 Linux/Mac）。

主要模块
- 前台收银（收银终端）
- 入库管理（入库端）
- 仓库管理（库存、盘点、调拨）
- 后台管理（商品/供应商/用户权限）
- 数据分析与报表（营业额、毛利、导出）

## 技术栈建议
- 框架：Qt 6 或 Qt 5（C++ / Qt Widgets）  
  可选：PyQt6 / PySide6（Python） 若你偏好 Python，请告知我可以生成对应说明。
- 本地数据库：SQLite（单文件，轻量，易备份）  
  可选：若需多终端并发可改用 MySQL/Postgres 并部署服务端。
- 打包与部署：Windows 使用 windeployqt + Inno Setup/NSIS；Linux 使用 linuxdeploy/AppImage 或 CPack（deb/rpm）。

## 快速开始（C++ / CMake 示例）
前提：已安装 Qt（含 qmake 或 cmake 支持）、CMake、编译器（MSVC / MinGW / GCC）

1. 克隆仓库
   - git clone https://github.com/linyumin85/fuzhuandianxiaosouchangguanruanjian.git
2. 创建构建目录并编译（示例：CMake）
   - mkdir build && cd build
   - cmake .. -DCMAKE_BUILD_TYPE=Release -DQt6_DIR="C:/Qt/6.x.x/msvc2019_64/lib/cmake/Qt6"
   - cmake --build . --config Release
3. 运行
   - Windows: build/Release/YourApp.exe
   - Linux: ./yourapp

（若使用 qmake：qmake && make / nmake）

## 快速开始（Python + PyQt 示例）
前提：Python 3.8+、pip、PyInstaller（用于打包）
1. 创建虚拟环境并安装依赖
   - python -m venv venv
   - source venv/bin/activate  # Linux/macOS
   - venv\\Scripts\\activate     # Windows
   - pip install -r requirements.txt  # requirements.txt 包含 PyQt6, sqlalchemy 等
2. 运行
   - python main.py
3. 打包（示例 PyInstaller）
   - pyinstaller --onefile --add-data "resources;resources" main.py

## 数据库（推荐 SQLite）
- 默认建议使用 SQLite 数据库文件（例如 data/app.db），便于本地备份与迁移。
- 初始化：项目应包含一个数据库初始化脚本（SQL 或 migration），示例表：
  - products(id, barcode, name, supplier_id, cost_price, sell_price, stock, size)
  - suppliers(id, name, contact)
  - stock_logs(id, product_id, change, reason, timestamp)
  - sales(id, product_id, qty, total_price, cost, timestamp)
- 备份：建议定期复制 db 文件到备份目录或导出为 SQL/CSV。

## 条码枪与外设
- 常见 USB 条码枪工作在 HID 键盘仿真模式：扫码会向当前输入框发送条码文本并回车。确保焦点在条码输入框即可。
- 若条码枪为串口（COM），在 Qt 中可使用 QSerialPort 读取数据并解析。
- 小票打印机：多数热敏票据打印机支持 ESC/POS，可使用第三方库或直接发送字节流。

## 打包与发布（Windows 推荐流程）
1. 依赖打包：使用 windeployqt 将 Qt 运行时与依赖复制到可执行文件目录
   - windeployqt path\\to\\YourApp.exe
2. 测试本地运行（在非开发机器上测试可执行程序）
3. 生成安装包：使用 Inno Setup / NSIS
   - Inno Setup 脚本包含安装可执行文件、数据库初始文件、快捷方式与卸载项
4. 可选：为安装包签名（代码签名证书）

打包（Linux）
- 使用 linuxdeployqt 生成 AppImage，或使用 CPack 生成 deb/rpm 包。

打包（Python）
- PyInstaller + Inno Setup 或 NSIS 打包 exe，或生成 AppImage。

## 配置与部署建议
- 数据库路径：允许用户在设置中配置数据库文件路径，默认使用程序目录下的 data/app.db
- 自动备份：支持每日/每周数据库备份到指定目录
- 并发访问：若多终端访问同一 DB 文件，务必迁移到服务器数据库（MySQL/Postgres）

## 日志与错误处理
- 记录操作日志（入库、销售、库存调整）以便审计
- 将程序异常写入本地日志文件，便于排查问题

## 测试与部署清单
- 功能测试：入库、销售、盘点、报表导出
- 外设测试：条码枪（HID/串口）、打印机
- 性能测试：大数据量（商品/销售记录）下的响应与查询速度
- 打包测试：在目标系统（Windows 10/11）上完整测试安装与运行

## 开发与贡献
欢迎通过 Issue 与 PR 提交功能建议与 Bug 报告。若需要，我可以为你生成：
- Windows 打包脚本（Inno Setup / NSIS）
- windeployqt / linuxdeployqt 自动化脚本
- SQLite 初始化 SQL / migration 脚本
- CI（GitHub Actions）示例：自动化构建与测试

## 许可证
请在此处添加许可证（例如 MIT）。如需我可以为仓库添加 LICENSE 文件（MIT）。

---

English summary
A desktop retail management system for clothing stores built with Qt, using a local SQLite database. Supports barcode scanner (USB HID/serial), inventory and sales management, and packaging for Windows (windeployqt + Inno Setup) and Linux (AppImage/CPack).