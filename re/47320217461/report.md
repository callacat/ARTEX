# reverse-box run 47320217461

- 样本: https://web.archive.org/web/2021/https://update.leigod.com/soft/netbar/LeiGod_netbar_qr.4.1.5.0.exe
- sha256: 7b1af54e1f5f294706b7a97401660ee0b721b1bf826bfcbe32489ed73e290644
- size: 53908040
- ops: file,7z,strings
- note: ARTEX 请求（网关代投）

## 文件类型
```
sample.bin: PE32 executable for MS Windows 4.00 (GUI), Intel i386\012- , Nullsoft Installer self-extracting archive, 5 sections\012- data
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
1 file, 53908040 bytes (52 MiB)

Listing archive: sample.bin

--
Path = sample.bin
Type = PE
Physical Size = 53908040
CPU = x86
Characteristics = Executable 32-bit NoRelocs
Created = 2018-02-22 03:33:58
Headers Size = 1024
Checksum = 53923901
Image Size = 1294336
Section Alignment = 4096
File Alignment = 512
Code Size = 28160
Initialized Data Size = 439808
Uninitialized Data Size = 16896
Linker Version = 8.0
OS Version = 4.0
Image Version = 6.0
Subsystem Version = 4.0
Subsystem = Windows GUI
DLL Characteristics = Relocated NX-Compatible NoSEH TerminalServerAware
Stack Reserve = 1048576
Stack Commit = 4096
Heap Reserve = 1048576
Heap Commit = 4096
Virtual Address = 0x400000
Comment = 
{
FileVersion: 4.0.1.0
ProductVersion: 4.0.1.0
ProductVersion: 4.1.5.0
Comments: 上海雷神网络科技有限公司
CompanyName: 上海雷神网络科技有限公司
FileDescription: 雷神加速器（扫码版）安装程序
LegalCopyright: (C) 2017 aceui.cn. All Rights Reserved.
LegalTrademarks: LeiGod_netbar_qr
ProductName: 雷神加速器（扫码版）
Data Directories: 16
{
index=1 name=IMPORT VA=0x9B80 Size=160
index=2 name=RESOURCE VA=0x130000 Size=46432
index=4 name=SECURITY VA=0x33656B0 Size=15256
index=12 name=IAT VA=0x8000 Size=708
}
}

----------
Path = .text
Size = 27765
Packed Size = 28160
Virtual Size = 27765
```

## upx
```
(未跑 upx)
```

## 字符串命中（URL / 路径 / 版本 / 关键词）
```
GetFileVersionInfoW
GetFileVersionInfoSizeW
GetVersion
KERNEL32.dll
USER32.dll
GDI32.dll
SHELL32.dll
ADVAPI32.dll
COMCTL32.dll
ole32.dll
<?xml version="1.0" encoding="UTF-8" standalone="yes"?><assembly xmlns="urn:schemas-microsoft-com:asm.v1" manifestVersion="1.0"><assemblyIdentity version="1.0.0.0" processorArchitecture="*" name="Nullsoft.NSIS.exehead" type="win32"/><description>Nullsoft Install System v22-Feb-2018.cvs</description><dependency><dependentAssembly><assemblyIdentity type="win32" name="Microsoft.Windows.Common-Controls" version="6.0.0.0" processorArchitecture="*" publicKeyToken="6595b64144ccf1df" language="*" /></dependentAssembly></dependency><trustInfo xmlns="urn:schemas-microsoft-com:asm.v3"><security><requestedPrivileges><requestedExecutionLevel level="requireAdministrator" uiAccess="false"/></requestedPrivileges></security></trustInfo><compatibility xmlns="urn:schemas-microsoft-com:compatibility.v1"><application><supportedOS Id="{8e0f7a12-bfb3-4fe8-b9a5-48fd50a15a9a}"/><supportedOS Id="{1f676c76-80e1-4239-95bb-83d0f6d0da78}"/><supportedOS Id="{4a2f28e3-53b9-4441-ba9c-d69d4a4a6e38}"/><supportedOS Id="{35138b9a-5d96-4fbd-8e2d-a2440225f93a}"/></application></compatibility></assembly>
svrip=https://update.leigod.com/netbar_qr/newlist.txt
```

## 原始字符串（前 40 行，完整见 out/strings.txt）
```
!This program cannot be run in DOS mode.
D$,+D$$P
+)Uh)Ul3
SETUPAPI
CRYPTBASE
RichEd32
RichEd20
VerQueryValueW
GetFileVersionInfoW
GetFileVersionInfoSizeW
SHGetFolderPathW
SHFOLDER
SHAutoComplete
InitiateShutdownW
RegDeleteKeyExW
ADVAPI32
GetUserDefaultUILanguage
GetDiskFreeSpaceExW
SetDefaultDllDirectories
KERNEL32
[Rename]
DeleteFileW
FindFirstFileW
FindNextFileW
FindClose
SetFilePointer
ReadFile
MultiByteToWideChar
lstrlenA
WideCharToMultiByte
GetPrivateProfileStringW
WritePrivateProfileStringW
FreeLibrary
LoadLibraryExW
GetModuleHandleW
GlobalFree
GlobalAlloc
ExpandEnvironmentStringsW
lstrcmpW
lstrcmpiW
```
