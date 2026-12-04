# reverse-box run 47240610617

- 样本: https://update.leigod.com/soft/channel/LeiGodSetup_guanwang_hd2.exe
- sha256: 8416a56e19c9b06d0160b1a299924b1d2f805e89d499413a05319d1a7f89bbce
- size: 148182840
- ops: file,7z,strings
- note: CMP-590 回归 4：SIGPIPE 修复 + 自清理验证

## 文件类型
```
sample.bin: PE32 executable for MS Windows 6.00 (GUI), Intel i386\012- , 8 sections\012- data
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
Checksum = 148216822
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
    "Uninstall.exe": "bdceb1cfe490e749a52d778b1f8932f8",
    "d3dcompiler_47.dll": "ab3be0c427c6e405fad496db1545bd61",
    "ffmpeg.dll": "f3d5a730b70fe30982eb3c36fc2fd4fb",
    "leigod.exe": "491f2ecd2177424eecfa523ceb42dfc2",
    "leigod_launcher.exe": "a99cf8ee01b489e101567377e3b6bdc3",
    "libEGL.dll": "6c4fa3566acb745510fc6f5b7560f051",
    "libGLESv2.dll": "e9ef28073b9de2a8ce67c44aae3e0ff3",
    "resources\\app.asar.unpacked\\node_modules\\@leigod-rs\\win32-node-addon-win32-ia32-msvc\\package.json": "33bc91f4fd2fdc6d150aaab04c47178c",
    "resources\\app.asar.unpacked\\node_modules\\@leigod-rs\\win32-node-addon-win32-ia32-msvc\\vcruntime140.dll": "0ec15c7bbd2c61032cbb76ac7367e7fe",
    "resources\\app.asar.unpacked\\node_modules\\@leigod-rs\\win32-node-addon-win32-ia32-msvc\\win32-node-addon.win32-ia32-msvc.node": "102607d3e2cf59dceecefcf0d301c736",
    "resources\\leishenSdk\\BsPatch.dll": "4ca9e5e2011a82f2cd576659bd150f3f",
    "resources\\leishenSdk\\Driver\\tapinstall.exe": "0037ab45734270c66188431de49f4704",
    "resources\\leishenSdk\\GateProxyEx.dll": "9fbbe18657eda46854ecc9184b519ee3",
    "resources\\leishenSdk\\HookProxy.dll": "842da887cd2b78ac70f657c479fa1a06",
    "resources\\leishenSdk\\LIBCURL.DLL": "804974de273a11338fa52022a764aedd",
    "resources\\leishenSdk\\NNDivert.dll": "da11494712a5a06063d7c4d0ae24c93b",
    "resources\\leishenSdk\\NNDivert1.dll": "c813f7a4d35393ce20c54e1ec5a24a95",
    "resources\\leishenSdk\\VpnProxy.dll": "7609b0d54e0e4516d0af97a143b39363",
    "resources\\leishenSdk\\api-ms-win-core-libraryloader-l1-2-0.dll": "fa45a49637643cf3651aac71f034c65c",
    "resources\\leishenSdk\\api-ms-win-power-base-l1-1-0.dll": "af1437ffe9923202225850473f09f777",
    "resources\\leishenSdk\\crashpad_handler.exe": "2d7a1e0b794f90d2e353cb7d4f1fc8c4",
    "resources\\leishenSdk\\inst64.exe": "5b2f8faa3d445a09e0697a0753e1b191",
    "resources\\leishenSdk\\leishenSdk.exe": "82413918189ef7fb594e00f8fbbfa02c",
    "resources\\leishenSdk\\msquic.dll": "a8d19bb620229a52fa3d7adf11366ef9",
    "resources\\leishenSdk\\net_test.exe": "4af42ddc8de2ea8e3982f215fed5516b",
    "resources\\leishenSdk\\nnlsp.dll": "40893f441078ea90758fe5e8c5539f46",
    "resources\\leishenSdk\\nnlsp.ini": "430bec947193938b94e614d1fd0e4efb",
    "resources\\leishenSdk\\nnlsp64.dll": "a8fd9cbed0ae7c9909f4a5782c6f065d",
    "resources\\leishenSdk\\patch_tls.dll": "43fd792d6f725609cb591a03da193dcd",
    "resources\\leishenSdk\\patch_tls.exe": "8b60af25b51181291fb4a473e6f9b86e",
    "resources\\leishenSdk\\pc_yyb\\AndrowsInstaller.exe": "f3a968ce6bb04814992c46f0d3ebfd76",
    "resources\\leishenSdk\\pc_yyb\\libamssdk.dll": "a8d432d6eb042555cd9b7bda23721b65",
    "resources\\leishenSdk\\pc_yyb\\pcyyb_sdk_dll.dll": "231932bea213afdd6a7e86736c2b6cf4",
    "resources\\leishenSdk\\pc_yyb\\qone.dll": "f14f10c317430a50b7a7273d554de51c",
    "resources\\leishenSdk\\proto.ini": "32bba668980204875b267ce0dfcecfc3",
    "resources\\leishenSdk\\searchgamepath.exe": "65d17d10ae7ae0982a5a5742491d1907",
    "resources\\leishenSdk\\sentry.dll": "f4360510057b132da5a50941da3ca513",
    "resources\\leishenSdk\\tap64\\devcon.exe": "1a26e3dbbe2317d719914154a2787b83",
    "resources\\leishenSdk\\tap64\\tapinstall.exe": "f83ade73058b7e2c0a544d1c5ece05f6",
    "resources\\leishenSdk\\tap64\\win10\\devcon.exe": "1a26e3dbbe2317d719914154a2787b83",
    "resources\\leishenSdk\\tap64\\win10\\tapinstall.exe": "3f8914a1a78f98c4a5e72609a3be5091",
    "resources\\leishenSdk\\tap64\\win7\\tapinstall.exe": "1e3cf83b17891aee98c3e30012f0b034",
    "resources\\leishenSdk\\tap\\tapinstall.exe": "8e30a1d0d2a9844b9df15100450d41e4",
    "resources\\leishenSdk\\tap\\win10\\devcon.exe": "ee38d32480bc5bf59d553922f873afb4",
    "resources\\leishenSdk\\tap\\win10\\tapinstall.exe": "1ef89bc917fa0d2b0c3b940af3223706",
    "resources\\leishenSdk\\tap\\win7\\tapinstall.exe": "8e30a1d0d2a9844b9df15100450d41e4",
    "resources\\leishenSdk\\tun2socks.dll": "5e4d90e74dbdbd0ce192d53309ebc37d",
    "resources\\leishenSdk\\updater.exe": "691d1f75d09eee248955c642b5e0f273",
    "resources\\leishenSdk\\winpacp\\32\\NPFInstall.exe": "3404b0cc27f27f3c2269ec59e737c8be",
    "resources\\leishenSdk\\winpacp\\32\\Packet.dll": "11ff6fe0ce86dcf88097613e88147d34",
    "resources\\leishenSdk\\winpacp\\32\\win10\\NPFInstall.exe": "3404b0cc27f27f3c2269ec59e737c8be",
    "resources\\leishenSdk\\winpacp\\32\\win7\\NPFInstall.exe": "3404b0cc27f27f3c2269ec59e737c8be",
    "resources\\leishenSdk\\winpacp\\32\\wpcap.dll": "0ec812f5d8a1b680caa272d798f4788d",
    "resources\\leishenSdk\\winpacp\\64\\NPFInstall.exe": "00e02670e72c918dcd5656ecb083049c",
    "resources\\leishenSdk\\winpacp\\64\\Packet.dll": "5fc00659d63dc1f6d3ea47ad282ff3d2",
    "resources\\leishenSdk\\winpacp\\64\\win10\\NPFInstall.exe": "00e02670e72c918dcd5656ecb083049c",
    "resources\\leishenSdk\\winpacp\\64\\win7\\NPFInstall.exe": "00e02670e72c918dcd5656ecb083049c",
    "resources\\leishenSdk\\winpacp\\64\\wpcap.dll": "39473870c6054c3618a703123692aa39",
    "resources\\leishenSdk\\winpacp\\npcaptool.exe": "0588db462db115873c175bf0b18570b7",
    "resources\\leishenSdk\\winpcap.exe": "3967942ad3b885e4ee9e671bc1d6feba",
```

## 原始字符串（前 40 行，完整见 out/strings.txt）
```
!This program cannot be run in DOS mode.
.qtmetadr
P.qtmimed
P.fptable
D$X;D$,s=
uQ9D$<uF
#L$4+L$,
l$ ;l$,f
#L$4+L$,
\$(#l$4+l$,)\$
;l$Ts-;|$xs'
T$<+T$4B
D$T+D$L@
D$X+D$P@
L$<+L$4A
L$@WUSj,
L$HVSj.Q
Lt$L;D$P
T$(;T$(|+
D$D_^][3
L$D_^][3
+T$\+t$X
D$HB+D$@WVQR@P
L$4SUVWP
D$,SUVWP
D$8;D$0t
D$d+E`+D$\
L$4@+L$l
L$t+L$lAj
D$\+D$T@
L$|+L$tA
D$ +X0+X(
\$LUVWQj
L$0@+T$ 
T$l+D$`+T$d;
D$4j"hh;
T$l9D$Pu
+T$L+|$Hf
L$\_^][3
t^9t$ptX
```
