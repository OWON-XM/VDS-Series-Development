# SDK projects and examples

[Downloads](../README.md) · [简体中文](README.zh-CN.md) · [v1.0.0 assets](https://github.com/OWON-XM/VDS-Series-Development/releases/tag/v1.0.0)

Extract the ZIP for your development environment. For Python, C#, C and MATLAB, start with `README.txt` in the English project root or `说明书.txt` in the Chinese edition. The `docs/` directory inside each project contains a setup guide, a developer guide and an API reference.

## Find an example

The filenames below are relative to `quickstart/` in each project. C# keeps its console examples one level deeper, in `quickstart/Owon.Vds.Quickstart/`.

| Project | Connect | Parse a frame | Measurements | Deep memory |
| --- | --- | --- | --- | --- |
| Python | `01_connect.py` | `04_parse_waveform.py` | `05_measurements.py` | `06_memory.py` |
| C# | `01_Connect.cs` | `04_ParsePacket.cs` | `05_Measurements.cs` | `06_Memory.cs` |
| C | `ex01_connect.c` | `ex04_parse_packet.c` | `ex05_measurements.c` | `ex06_memory.c` |
| MATLAB | `ex01_connect.m` | `ex04_parse_waveform.m` | `ex05_measurements.m` | `ex06_memory.m` |

## Python

Open `vds-python-demo/` from the [Python ZIP](https://github.com/OWON-XM/VDS-Series-Development/releases/download/v1.0.0/VDS_Python_English.zip). With Python 3.10 or later, run these commands in that directory to install the API and identify the simulated device.

```sh
python -m pip install -e .
python quickstart/01_connect.py
```

To read one frame, run the following code in the same Python environment. The simulator returns four channels with 4,000 samples each. To use TCP, replace `None` with your instrument’s IP address in quotes. With `fallback=False`, a failed connection raises an error.

```python
from vds_demo import connect, parse_waveform

with connect(None, fallback=False) as scope:
    print(scope.identity)
    payload = scope.query_block(":WAV:DATA?")

frame = parse_waveform(payload)
for channel in frame.channels:
    print(f"CH{channel.number}: {len(channel.samples)} samples")
```

For the PyQt5 workbench, install the GUI dependencies with `python -m pip install -e ".[gui]"`, then run `python run_gui.py`.

## C# and C / C++

- **C#** — Open `vds-csharp-demo/VDS6000.sln` with the .NET 10 SDK installed. From `vds-csharp-demo/`, run `dotnet run --project quickstart/Owon.Vds.Quickstart -- 01`. Connection settings are in `ExampleSettings.cs` beside the example.
- **C / C++** — Open `vds-c-demo/`. Run `bin/ex01_connect.exe` to identify the device or open `vds_gui.exe` and choose **Simulator**. Keep the matching `vds.dll` beside the GUI. The public C header `include/vds.h` also supports C++ callers.

## MATLAB

Extract the [MATLAB ZIP](https://github.com/OWON-XM/VDS-Series-Development/releases/download/v1.0.0/VDS_Matlab_English.zip) and open `vds-matlab-demo/VDS6000.prj`. From the project directory, run `setup_vds`, then `ex01_connect` for the API or `run_gui` for the workbench. The packaged Windows application requires MATLAB Runtime R2019a (9.6) x64.

## LabVIEW and Linux

| Project | Inside the ZIP | First step |
| --- | --- | --- |
| LabVIEW · 2 channels | `Example_2ch_folderv3.0.zip` | Extract it and open `VDSPLUS Example.lvproj`. |
| LabVIEW · 4 channels | `Example_4ch_folderv2.0.zip` | Extract it and open `VDSPLUS Example.lvproj`. |
| Linux · TCP | `socket/tcpTest.rar` | Extract the socket example. |
| Linux · USBTMC | `usbtmc/Linux-usbtmc-host.zip` | Start with the USB host and test code. |
| Linux · packet parsing | `usbtmc/vds-dataparse-app.tar.gz` | Open the data parsing example. |

## Full SDK directory map

The [v1.0.0 release](https://github.com/OWON-XM/VDS-Series-Development/releases/tag/v1.0.0) distributes each project separately. Look for `_English.zip` or `_Chinese.zip` in **Assets**. If you have the combined archive `V3.0.0_20261201.zip`, use the directory map below to find the equivalent project.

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

[Back to downloads and manuals](../README.md)
