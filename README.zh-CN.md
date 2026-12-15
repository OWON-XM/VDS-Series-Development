# OWON VDS 系列示波器二次开发套件

[English](README.md) · **简体中文**　|　[下载参考工程 · v1.0.0](https://github.com/OWON-XM/VDS-Series-Development/releases/tag/v1.0.0) · [全部标签](https://github.com/OWON-XM/VDS-Series-Development/tags) · [SCPI 手册](docs/zh-CN/scpi-programming-v1.0.6.pdf) · [示例索引](examples/README.zh-CN.md)

本仓库提供 **VDS2000 和 VDS6000 系列**示波器的 SCPI 编程手册、网络调试说明和二次开发参考工程。你可以从连接设备开始，逐步实现通道控制、波形采集、数据包解析和电压换算。桌面端 SDK 工程以 VDS6000 系列为例。

## 下载参考工程

**[打开 v1.0.0 发布页](https://github.com/OWON-XM/VDS-Series-Development/releases/tag/v1.0.0)，在 Assets 中选择工程，或使用下表的下载链接。** 从 [Tags](https://github.com/OWON-XM/VDS-Series-Development/tags) 进入时，点击 `v1.0.0` 旁的 **Downloads**。

**Code → Download ZIP** 和 **Source code** 下载的是仓库快照。完整 SDK 工程按开发环境单独打包，保存在发布附件里。

| 开发环境 | 解压后从这里开始 | 中文 ZIP | 英文 ZIP |
| --- | --- | --- | --- |
| Python | 打开 `run_gui.py` 运行 PyQt5 工作台，或从 `quickstart/01_connect.py` 学习 API | [Python][python-zh] | [Python][python-en] |
| C# | 打开 `VDS6000.sln`，查看 .NET SDK 和 Windows Forms 上位机 | [C#][csharp-zh] | [C#][csharp-en] |
| C / C++ | 在 `include/vds.h` 查看 C 接口，用 `CMakeLists.txt` 构建工程 | [C][c-zh] | [C][c-en] |
| MATLAB | 打开 `VDS6000.prj`，依次运行 `setup_vds` 和 `run_gui` | [MATLAB][matlab-zh] | [MATLAB][matlab-en] |
| Linux | TCP 示例在 `socket/`，USB 通信和数据解析示例在 `usbtmc/` | [Linux][linux-zh] | [Linux][linux-en] |
| LabVIEW | 解压双通道或四通道示例，打开 `VDSPLUS Example.lvproj` | [LabVIEW][labview-zh] | [LabVIEW][labview-en] |

查看[工程目录与示例索引](examples/README.zh-CN.md)，可以按任务找到连接、读帧、测量和深存储对应的源码。

## 先用模拟器查看波形

在 Windows x64 上解压 Python 工程（[中文版][python-zh] · [英文版][python-en]），进入 `vds-python-demo/`。中文版运行 `VDS6000_v1.0.2.exe`，英文版运行 `VDS6000_v1.0.2_EN.exe`。选择 **模拟设备（Simulator）**，点击 **连接（Connect）**，即可查看四通道波形。使用源码时，按 [Python 示例](examples/README.zh-CN.md#python) 运行。

![VDS6000 Python 工作台中文界面，显示四个模拟通道的波形和电压测量结果](assets/python-workbench-zh-CN.png)

## 连接实机

将网络调试工具设为 **TCP Client**，填入示波器的实际 IP 地址和端口（默认 **8866**）。发送 `*IDN?`，末尾加换行符 `\n`。连接成功后，设备会返回厂商、型号、序列号和固件版本。

| 资料 | 简体中文 | English |
| --- | --- | --- |
| SCPI 编程手册 · v1.0.6 | [指令与数据包格式](docs/zh-CN/scpi-programming-v1.0.6.pdf) | [Programming manual](docs/en/scpi-programming-v1.0.6.pdf) |
| 网络调试说明 | [TCP 连接与命令发送](docs/zh-CN/scpi-network-guide.pdf) | [Network guide](docs/en/scpi-network-guide.pdf) |

## 仓库结构

```text
main/
├── README.md             英文主页与下载入口
├── README.zh-CN.md       中文主页与下载入口
├── docs/
│   ├── en/               英文编程手册和网络调试说明
│   └── zh-CN/            中文编程手册和网络调试说明
├── examples/             各工程目录、入口文件和代码示例
└── assets/               工作台界面截图
```

[查看所有发布版本](https://github.com/OWON-XM/VDS-Series-Development/releases) · [反馈问题](https://github.com/OWON-XM/VDS-Series-Development/issues)

[csharp-en]: https://github.com/OWON-XM/VDS-Series-Development/releases/download/v1.0.0/VDS_Csharp_English.zip
[csharp-zh]: https://github.com/OWON-XM/VDS-Series-Development/releases/download/v1.0.0/VDS_Csharp_Chinese.zip
[c-en]: https://github.com/OWON-XM/VDS-Series-Development/releases/download/v1.0.0/VDS_C_English.zip
[c-zh]: https://github.com/OWON-XM/VDS-Series-Development/releases/download/v1.0.0/VDS_C_Chinese.zip
[python-en]: https://github.com/OWON-XM/VDS-Series-Development/releases/download/v1.0.0/VDS_Python_English.zip
[python-zh]: https://github.com/OWON-XM/VDS-Series-Development/releases/download/v1.0.0/VDS_Python_Chinese.zip
[matlab-en]: https://github.com/OWON-XM/VDS-Series-Development/releases/download/v1.0.0/VDS_Matlab_English.zip
[matlab-zh]: https://github.com/OWON-XM/VDS-Series-Development/releases/download/v1.0.0/VDS_Matlab_Chinese.zip
[linux-en]: https://github.com/OWON-XM/VDS-Series-Development/releases/download/v1.0.0/Linux_English.zip
[linux-zh]: https://github.com/OWON-XM/VDS-Series-Development/releases/download/v1.0.0/Linux_Chinese.zip
[labview-en]: https://github.com/OWON-XM/VDS-Series-Development/releases/download/v1.0.0/LabVIEW_English.zip
[labview-zh]: https://github.com/OWON-XM/VDS-Series-Development/releases/download/v1.0.0/LabVIEW_Chinese.zip
