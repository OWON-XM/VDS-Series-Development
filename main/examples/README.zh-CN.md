# SDK 工程目录与示例索引

[返回下载页](../README.zh-CN.md) · [English](README.md) · [v1.0.0 发布附件](https://github.com/OWON-XM/VDS-Series-Development/releases/tag/v1.0.0)

按开发环境下载并解压一个工程。Python、C#、C 和 MATLAB 工程的英文版根目录有 `README.txt`，中文版有 `说明书.txt`。工程内的 `docs/` 收录环境搭建指南、上位机工程指南和 API 参考手册。

## 按任务找源码

下表中的文件位于各工程的 `quickstart/` 目录。C# 控制台示例放在下一级的 `quickstart/Owon.Vds.Quickstart/`。

| 工程 | 连接设备 | 解析一帧波形 | 读取测量值 | 深存储 |
| --- | --- | --- | --- | --- |
| Python | `01_connect.py` | `04_parse_waveform.py` | `05_measurements.py` | `06_memory.py` |
| C# | `01_Connect.cs` | `04_ParsePacket.cs` | `05_Measurements.cs` | `06_Memory.cs` |
| C | `ex01_connect.c` | `ex04_parse_packet.c` | `ex05_measurements.c` | `ex06_memory.c` |
| MATLAB | `ex01_connect.m` | `ex04_parse_waveform.m` | `ex05_measurements.m` | `ex06_memory.m` |

## Python

下载 [Python 中文工程](https://github.com/OWON-XM/VDS-Series-Development/releases/download/v1.0.0/VDS_Python_Chinese.zip)，解压后进入 `VDS_Python_中文/vds-python-demo/`。使用 Python 3.10 或更高版本，在该目录运行以下命令，安装 API 并读取模拟设备的标识。

```sh
python -m pip install -e .
python quickstart/01_connect.py
```

在同一 Python 环境中运行下面的代码，读取并解析一帧波形。模拟器会返回四个通道，每通道 4,000 个采样点。连接实机时，将 `None` 换成带引号的仪器 IP 地址。保留 `fallback=False`，连接失败时程序会明确报错。

```python
from vds_demo import connect, parse_waveform

with connect(None, fallback=False) as scope:
    print(scope.identity)
    payload = scope.query_block(":WAV:DATA?")

frame = parse_waveform(payload)
for channel in frame.channels:
    print(f"CH{channel.number}: {len(channel.samples)} samples")
```

要运行 PyQt5 工作台，先执行 `python -m pip install -e ".[gui]"` 安装界面依赖，再执行 `python run_gui.py`。

## C# 与 C / C++

- **C#** — 安装 .NET 10 SDK 后，打开 `vds-csharp-demo/VDS6000.sln`。在 `vds-csharp-demo/` 下运行 `dotnet run --project quickstart/Owon.Vds.Quickstart -- 01`。连接参数在示例同目录的 `ExampleSettings.cs` 中。
- **C / C++** — 进入 `vds-c-demo/`，运行 `bin/ex01_connect.exe` 查询设备标识，或打开 `vds_gui.exe` 并选择模拟设备。请将配套的 `vds.dll` 保留在界面程序旁。C++ 项目可通过 `include/vds.h` 调用 C 接口。

## MATLAB

解压 [MATLAB 中文工程](https://github.com/OWON-XM/VDS-Series-Development/releases/download/v1.0.0/VDS_Matlab_Chinese.zip)，打开 `vds-matlab-demo/VDS6000.prj`，在工程根目录执行 `setup_vds`，然后运行 `ex01_connect` 测试 API，或运行 `run_gui` 启动工作台。运行打包好的 Windows 程序需要 MATLAB Runtime R2019a (9.6) x64。

## LabVIEW 与 Linux

| 工程 | 包内文件 | 使用方式 |
| --- | --- | --- |
| LabVIEW 双通道 | `Example_2ch_folderv3.0.zip` | 再解压一层，打开 `VDSPLUS Example.lvproj`。 |
| LabVIEW 四通道 | `Example_4ch_folderv2.0.zip` | 再解压一层，打开 `VDSPLUS Example.lvproj`。 |
| Linux TCP | `socket/tcpTest.rar` | 解压后查看 Socket 通信示例。 |
| Linux USBTMC | `usbtmc/Linux-usbtmc-host.zip` | 查看 USB 主机端和测试程序。 |
| Linux 数据解析 | `usbtmc/vds-dataparse-app.tar.gz` | 解压后查看数据包解析示例。 |

## 完整 SDK 目录

GitHub [v1.0.0 发布页](https://github.com/OWON-XM/VDS-Series-Development/releases/tag/v1.0.0) 按工程提供独立附件，可在 **Assets** 中按 `_Chinese.zip` 或 `_English.zip` 查找。若使用完整合集 `V3.0.0_20261201.zip`，请按下面的中英文目录定位对应工程。

```text
V3.0.0_20261201.zip
├── English/
│   ├── *.pdf
│   └── Software Development Kit/
│       ├── C#_Demo/       VDS_Csharp_English.zip
│       ├── C_Demo/        VDS_C_English.zip
│       ├── Python_Demo/   VDS_Python_English.zip
│       ├── Matlab_Demo/   VDS_Matlab_English.zip
│       ├── LabVIEW_Demo/  Example_2ch_folderv3.0.zip, Example_4ch_folderv2.0.zip
│       └── Linux_Demo/    socket/, usbtmc/
└── 中文/
    ├── *.pdf
    └── 二次开发参考代码/
        ├── C#参考代码/       VDS_Csharp_中文.zip
        ├── C语言参考代码/    VDS_C_中文.zip
        ├── Python参考代码/   VDS_Python_中文.zip
        ├── Matlab参考代码/   VDS_Matlab_中文.zip
        ├── LabVIEW参考代码/  Example_2ch_folderv3.0.zip, Example_4ch_folderv2.0.zip
        └── Linux参考代码/    socket/, usbtmc/
```

[返回工程下载与手册](../README.zh-CN.md)
