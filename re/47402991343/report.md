# reverse-box run 47402991343

- 样本: https://update.leigod.com/soft/leigod/channel/LeiGodSetup_36015.exe
- sha256: 7f54ec60bcda83b98957fb789492c4cab90da35a8496e096f7315bcd147ac5cf
- size: 148182840
- ops: 7z
- note: ARTEX 请求（网关代投）

## 文件类型
```
(未跑 file)
```

## binwalk 扫描（前 60 行）
```
(未跑 binwalk)
```

## 7z 列表（前 60 行）
```

7-Zip 26.00 (x64) : Copyright (c) 1999-2026 Igor Pavlov : 2026-02-12
 64-bit locale=C.UTF-8 Threads:4 OPEN_MAX:65536, ASM

Scanning the drive for archives:
1 file, 148182840 bytes (142 MiB)

Listing archive: sample.bin

--
Path = sample.bin
Type = PE
Physical Size = 148182840
CPU = x86
Characteristics = Executable 32-bit
Created = 2026-10-29 07:34:42
Headers Size = 1024
Checksum = 148207099
Image Size = 148254720
Section Alignment = 4096
File Alignment = 512
Code Size = 10813440
Initialized Data Size = 137426432
Uninitialized Data Size = 0
Linker Version = 14.44
OS Version = 6.0
Image Version = 0.0
Subsystem Version = 6.0
Subsystem = Windows GUI
DLL Characteristics = Relocated NX-Compatible TerminalServerAware
Stack Reserve = 1048576
Stack Commit = 4096
Heap Reserve = 1048576
Heap Commit = 4096
Virtual Address = 0x400000
Comment = 
{
FileVersion: 11.3.3.2
ProductVersion: 11.3.3.2
CompanyName: 雷神（武汉）技术有限公司
FileDescription: 雷神加速器安装程序
LegalCopyright: Copyright ©2015 - 2024 雷神加速器
ProductName: 雷神加速器
Data Directories: 16
{
index=0 name=EXPORT VA=0x8C3B5B0 Size=84
index=1 name=IMPORT VA=0x8C3B604 Size=400
index=2 name=RESOURCE VA=0x8CF9000 Size=19768
index=4 name=SECURITY VA=0x8D4C400 Size=21304
index=5 name=BASERELOC VA=0x8CFE000 Size=413136
index=6 name=DEBUG VA=0x8C06378 Size=84
index=9 name=TLS VA=0x8C06400 Size=24
index=10 name=LOAD_CONFIG VA=0x8C062B8 Size=64
index=12 name=IAT VA=0xA51000 Size=2420
}
}

----------
Path = .text
Size = 10813137
```

## upx
```
(未跑 upx)
```

## 字符串命中（URL / 路径 / 版本 / 关键词）
```
(无命中)
```

## 原始字符串（前 40 行，完整见 out/strings.txt）
```
(未跑 strings)
```
