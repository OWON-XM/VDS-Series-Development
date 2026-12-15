# OWON VDS Series Development Kit

**English** · [简体中文](README.zh-CN.md)　|　[Download projects · v1.0.0](https://github.com/OWON-XM/VDS-Series-Development/releases/tag/v1.0.0) · [All tags](https://github.com/OWON-XM/VDS-Series-Development/tags) · [SCPI manual](docs/en/scpi-programming-v1.0.6.pdf) · [Example index](examples/README.md)

Control an OWON VDS oscilloscope from your own application. The SCPI manuals cover the **VDS2000 and VDS6000** series. The reference projects show how to connect, configure channels, read waveform packets and convert samples to voltages. The desktop SDK examples use the VDS6000 series.

## Download a project

**[Download from v1.0.0 → Assets](https://github.com/OWON-XM/VDS-Series-Development/releases/tag/v1.0.0)** or use the links below. On the [Tags](https://github.com/OWON-XM/VDS-Series-Development/tags) page, choose **Downloads** next to `v1.0.0`. The SDK ZIPs are separate release assets. **Code → Download ZIP** and **Source code** only download repository snapshots.

| Platform | What to open after extraction | English ZIP | 中文 ZIP |
| --- | --- | --- | --- |
| Python | `run_gui.py` for the PyQt5 workbench, `quickstart/01_connect.py` for the API | [Python][python-en] | [Python][python-zh] |
| C# | `VDS6000.sln` for the .NET SDK and Windows Forms application | [C#][csharp-en] | [C#][csharp-zh] |
| C / C++ | `include/vds.h` for the C API, `CMakeLists.txt` to build | [C][c-en] | [C][c-zh] |
| MATLAB | `VDS6000.prj`, then `setup_vds` and `run_gui` | [MATLAB][matlab-en] | [MATLAB][matlab-zh] |
| Linux | `socket/` for TCP or `usbtmc/` for USB and packet parsing | [Linux][linux-en] | [Linux][linux-zh] |
| LabVIEW | Extract the 2- or 4-channel example and open `VDSPLUS Example.lvproj` | [LabVIEW][labview-en] | [LabVIEW][labview-zh] |

See the [project layout and example files](examples/README.md) for the first connection, waveform decoding, measurements and deep memory.

## Try it without an oscilloscope

On Windows x64, extract the [Python project][python-en] and run `vds-python-demo/VDS6000_v1.0.2_EN.exe`. Select **Simulator** and click **Connect** to see four simulated traces. To work from source, follow the [Python walkthrough](examples/README.md#python).

![VDS6000 Python workbench displaying four simulated channels and voltage measurements](assets/python-workbench-en.png)

## Connect to an instrument

Open a TCP client using the instrument’s IP address and configured port (default **8866**). Send `*IDN?` followed by a newline (`\n`). The reply identifies the manufacturer, model, serial number and firmware version.

| Document | English | 简体中文 |
| --- | --- | --- |
| SCPI programming manual · v1.0.6 | [Commands and packet formats](docs/en/scpi-programming-v1.0.6.pdf) | [SCPI 编程手册](docs/zh-CN/scpi-programming-v1.0.6.pdf) |
| Network setup | [TCP connection guide](docs/en/scpi-network-guide.pdf) | [网络调试小工具使用说明](docs/zh-CN/scpi-network-guide.pdf) |

## Repository layout

```text
main/
├── README.md             English overview and downloads
├── README.zh-CN.md       Chinese overview and downloads
├── docs/
│   ├── en/               English SCPI and network manuals
│   └── zh-CN/            Chinese SCPI and network manuals
├── examples/             Project layouts, entry points and sample code
└── assets/               Workbench screenshots
```

[Browse releases](https://github.com/OWON-XM/VDS-Series-Development/releases) · [Report an issue](https://github.com/OWON-XM/VDS-Series-Development/issues)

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
