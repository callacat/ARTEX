# reverse-box run 47370428216

- 样本: http://119.3.40.126/router_plugin/acc-gw.linux.amd64
- sha256: c26e2cde79ef21991834a94232520d1e5ac2df88a6382cb436a61865a8d9c15e
- size: 5037080
- ops: file,upx,binwalk
- note: ARTEX 请求（网关代投）

## 文件类型
```
sample.bin: ELF 64-bit LSB executable, x86-64, version 1\012-  (SYSV), statically linked, no section header\012- data
```

## binwalk 扫描（前 60 行）
```

DECIMAL       HEXADECIMAL     DESCRIPTION
--------------------------------------------------------------------------------
0             0x0             ELF, 64-bit LSB executable, AMD x86-64, version 1 (SYSV)
881105        0xD71D1         gzip compressed data, last modified: 2045-01-13 20:26:14 (bogus date)
1995658       0x1E738A        MySQL MISAM compressed data file Version 7
4632233       0x46AEA9        gzip compressed data, maximum compression, last modified: 1970-07-14 08:03:24 (bogus date)
4632301       0x46AEED        EBML file
5034060       0x4CD04C        Copyright string: "Copyright (C) 1996-2024 the UPX Team. All Rights Reserved. $"


Extractor Exception: In order to execute third party applications as root, binwalk must be run with root privileges.
----------------------------------------------------------------------------------------------------
Traceback (most recent call last):
  File "/usr/lib/python3/dist-packages/binwalk/core/module.py", line 258, in __init__
    self.load()
    ~~~~~~~~~^^
  File "/usr/lib/python3/dist-packages/binwalk/modules/extractor.py", line 166, in load
    raise ModuleException("In order to execute third party applications as %s, binwalk must be run with root privileges." % self.runas_user)
binwalk.core.exceptions.ModuleException: In order to execute third party applications as root, binwalk must be run with root privileges.
----------------------------------------------------------------------------------------------------

```

## 7z 列表（前 60 行）
```
(未跑 7z)
```

## upx
```
                       Ultimate Packer for eXecutables
                          Copyright (C) 1996 - 2024
UPX 4.2.4       Markus Oberhumer, Laszlo Molnar & John Reiser    May 9th 2024

        File size         Ratio      Format      Name
   --------------------   ------   -----------   -----------
  13155496 ->   5037080   38.29%   linux/amd64   sample.bin
```

## 字符串命中（URL / 路径 / 版本 / 关键词）
```
(无命中)
```

## 原始字符串（前 40 行，完整见 out/strings.txt）
```
(未跑 strings)
```
