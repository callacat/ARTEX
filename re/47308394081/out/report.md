# reverse-box run 47308394081

- 样本: https://github.com/git/git/archive/refs/heads/master.zip
- sha256: b9b9016c8d1ada635ab19b0a0899fc0e718da01938bb4e40f9d3c73f389bb96a
- size: 14972008
- ops: file,7z
- note: keep_ext 真实验证：解包后挑 md/txt

## 文件类型
```
sample.bin: Zip archive data, at least v1.0\012-  to extract, compression method=store\012- data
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
1 file, 14972008 bytes (15 MiB)

Listing archive: sample.bin

--
Path = sample.bin
Type = zip
Physical Size = 14972008
Comment = 566b6997dd4710b625c0882cf10a7443bf52d183

----------
Path = git-master
Folder = +
Size = 0
Packed Size = 0
Modified = 2026-11-30 16:25:13
Created = 
Accessed = 
Attributes = D
Encrypted = -
Comment = 
CRC = 
Method = Store
Characteristics = UT:M:1
Host OS = FAT
Version = 10
Volume Index = 0
Offset = 0

Path = git-master/.b4-config
Folder = -
Size = 285
Packed Size = 205
Modified = 2026-11-30 16:25:13
Created = 
Accessed = 
Attributes = 
Encrypted = -
Comment = 
CRC = 3B5177EE
Method = Deflate
Characteristics = UT:M:1
Host OS = FAT
Version = 10
Volume Index = 0
Offset = 50

Path = git-master/.b4-cover-template
Folder = -
Size = 127
Packed Size = 97
Modified = 2026-11-30 16:25:13
Created = 
Accessed = 
Attributes = 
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
