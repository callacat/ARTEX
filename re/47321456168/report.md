# reverse-box run 47321456168

- 样本: https://web.archive.org/web/2023/https://update.leigod.com/soft/channel/LeiGodSetup_cn.8.1.5.0.exe
- sha256: d7c31d77560d1ba81485dbdfbfaefc6335e7237dea128936b29a5d6837694a9e
- size: 96096248
- ops: file,7z,strings
- note: ARTEX 请求（网关代投）

## 文件类型
```
sample.bin: PE32 executable for MS Windows 5.00 (GUI), Intel i386\012- , 8 sections\012- data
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
1 file, 96096248 bytes (92 MiB)

Listing archive: sample.bin

--
Path = sample.bin
Type = PE
Physical Size = 96096248
CPU = x86
Characteristics = Executable 32-bit NoRelocs NoLineNums NoLocalSyms Little-Endian Big-Endian
Created = 2016-04-06 14:39:04
Headers Size = 1024
Checksum = 96114972
Image Size = 176128
Section Alignment = 4096
File Alignment = 512
Code Size = 66560
Initialized Data Size = 67072
Uninitialized Data Size = 0
Linker Version = 2.25
OS Version = 5.0
Image Version = 6.0
Subsystem Version = 5.0
Subsystem = Windows GUI
DLL Characteristics = Relocated NX-Compatible TerminalServerAware
Stack Reserve = 1048576
Stack Commit = 16384
Heap Reserve = 1048576
Heap Commit = 4096
Virtual Address = 0x400000
Comment = 
{
FileVersion: 8.1.5.0
FileVersion: 8.1.5.0             
ProductVersion: 8.1.5.0
ProductVersion: 8.1.5.0                                           
Comments: This installation was built with Inno Setup.
CompanyName: LeiGod                                                      
FileDescription: 雷神加速器 Setup                                                 
LegalCopyright: Copyright ©2015 - 2022 雷神加速器.                                                                       
ProductName: 雷神加速器                                                       
Data Directories: 16
{
index=1 name=IMPORT VA=0x19000 Size=3588
index=2 name=RESOURCE VA=0x1C000 Size=58516
index=4 name=SECURITY VA=0x5B9FC90 Size=21352
index=9 name=TLS VA=0x1B000 Size=24
index=12 name=IAT VA=0x19304 Size=532
}
}
----
Path = [0]
Size = 95940240
Packed Size = 95940240
Virtual Size = 95940240
```

## upx
```
(未跑 upx)
```

## 字符串命中（URL / 路径 / 版本 / 关键词）
```
oleaut32.dll
advapi32.dll
user32.dll
kernel32.dll
GetVersion
kernel32.dll
user32.dll
kernel32.dll
GetVersionExW
GetVersion
advapi32.dll
comctl32.dll
kernel32.dll
advapi32.dll
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<assembly xmlns="urn:schemas-microsoft-com:asm.v1" manifestVersion="1.0">
    version="1.0.0.0"
            version="6.0.0.0"
        <dpiAware xmlns="http://schemas.microsoft.com/SMI/2005/WindowsSettings">true</dpiAware>
```

## 原始字符串（前 40 行，完整见 out/strings.txt）
```
This program must be run under Win32
AnsiChar
AnsiString
FastMM Borland Edition (c) 2004 - 2008 Pierre le Riche / Professional Software Development
An unexpected memory leak has occurred. 
The unexpected small block leaks are:
The sizes of unexpected leaked medium and large blocks are: 
 bytes: 
AnsiString
UnicodeString
Unexpected Memory Leak
VWUUh(?@
ZTUWVSPR
0123456789ABCDEF
XZ_^[X]X
GetLongPathNameW
EHeapException
EOutOfMemory
EInOutError
EExternalException
EDivByZero
ERangeError
EIntOverflow
EMathError
EInvalidOp
EZeroDivide
EUnderflow
EInvalidPointer
EInvalidCast
EConvertError
EAccessViolation
EPrivilege
EStackOverflow
EVariantError
EAssertionFailed
EAbstractError
EIntfCastError
ESafecallException
EMonitor
EMonitorLockException
```
