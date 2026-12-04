# reverse-box run 47403195416

- 样本: https://update.leigod.com/soft/leigod/channel/LeiGodSetup_36015.exe
- sha256: 7f54ec60bcda83b98957fb789492c4cab90da35a8496e096f7315bcd147ac5cf
- size: 148182840
- ops: binwalk
- note: ARTEX 请求（网关代投）

## 文件类型
```
(未跑 file)
```

## binwalk 扫描（前 60 行）
```

DECIMAL       HEXADECIMAL     DESCRIPTION
--------------------------------------------------------------------------------
0             0x0             Microsoft executable, portable (PE)
752161        0xB7A21         ESP Image (ESP32): segment count: 2, flash mode: QUOUT, flash speed: 40MHz, flash size: 1MB, entry address: 0xff046a00, hash: none
1657119       0x19491F        Intel x86 or x64 microcode, sig 0x1dd4053b, pf_mask 0x74c08509, 1DB4-09-04, rev 0x-5f000000, size 79987664
2011566       0x1EB1AE        ESP Image segment count: 3, flash mode: QUIO, flash speed: 40MHz, flash size: 1MB, entry address: 0x242484f7, hash: none
2619228       0x27F75C        ESP Image segment count: 3, flash mode: QUIO, flash speed: 40MHz, flash size: 1MB, entry address: 0x9424bc83, hash: none
5344048       0x518B30        bix header, header size: 64 bytes, header CRC: 0x660F6E, created: 2072-05-14 20:31:32, image size: 619909094 bytes, Data Address: 0xC050F20F, Entry Point: 0x59C3F20F, data CRC: 0x58C4F20F, OS: Firmware, compression type: none, image name: ""
5680473       0x56AD59        ESP Image (ESP32): segment count: 13, flash mode: QUOUT, flash speed: 40MHz, flash size: 1MB, entry address: 0xfff8500, hash: none
5810284       0x58A86C        bix header, header size: 64 bytes, header CRC: 0x50E899, created: 2015-03-11 08:46:42, image size: 252724260 bytes, Data Address: 0x208BC883, Entry Point: 0xC4088B04, data CRC: 0xCE8B4CCE, OS: 4.4BSD, image name: ""
6160537       0x5E0099        bix header, header size: 64 bytes, header CRC: 0xF20F10, created: 2040-12-28 04:43:44, image size: 15863569 bytes, Data Address: 0x83880000, Entry Point: 0xF1085, data CRC: 0x90000000, OS: pSOS, CPU: AVR, image name: ""
6173141       0x5E31D5        ESP Image (ESP32): segment count: 4, flash mode: QUIO, flash speed: 40MHz, flash size: 1MB, entry address: 0xe487c7, hash: none
7653923       0x74CA23        ESP Image (ESP32): segment count: 4, flash mode: QUOUT, flash speed: 40MHz, flash size: 1MB, entry address: 0x246c0100, hash: none
7654308       0x74CBA4        ESP Image (ESP32): segment count: 1, flash mode: QUOUT, flash speed: 40MHz, flash size: 1MB, entry address: 0xfff8500, hash: none
7911448       0x78B818        bix header, header size: 64 bytes, header CRC: 0x8B4C24, created: 1978-12-02 06:44:04, image size: 805324603 bytes, Data Address: 0xFD7CB5B8, Entry Point: 0x21010000, data CRC: 0x2BC683F8, OS: OpenBSD, image name: "D40"
7976360       0x79B5A8        Uncompressed Adobe Flash SWF file, Version 85, File size (header included) 34467816
8916096       0x880C80        ESP Image (ESP32): segment count: 15, flash mode: DIO, flash speed: 40MHz, flash size: 1MB, entry address: 0x13b70f00, hash: none
9267040       0x8D6760        bix header, header size: 64 bytes, header CRC: 0x8B088B, created: 2007-03-08 21:45:29, image size: 24380549 bytes, Data Address: 0xC9750683, Entry Point: 0x780C1074, data CRC: 0x128B4004, image name: ""
10607587      0xA1DBE3        ESP Image (ESP32): segment count: 13, flash mode: QUOUT, flash speed: 40MHz, flash size: 1MB, entry address: 0xfc98500, hash: none
10610147      0xA1E5E3        ESP Image (ESP32): segment count: 13, flash mode: QUOUT, flash speed: 40MHz, flash size: 1MB, entry address: 0xfc98500, hash: none
10835350      0xA55596        PNG image, 620 x 8, 8-bit/color RGBA, non-interlaced
10835590      0xA55686        PNG image, 116 x 68, 8-bit/color RGBA, non-interlaced
10837339      0xA55D5B        PNG image, 620 x 8, 8-bit/color RGBA, non-interlaced
10837569      0xA55E41        PNG image, 64 x 32, 8-bit/color RGBA, non-interlaced
10838157      0xA5608D        PNG image, 300 x 300, 8-bit/color RGBA, non-interlaced
10858933      0xA5B1B5        PNG image, 184 x 184, 8-bit/color RGBA, non-interlaced
10876117      0xA5F4D5        PNG image, 56 x 56, 8-bit/color RGBA, non-interlaced
10876332      0xA5F5AC        PNG image, 360 x 100, 8-bit/color RGBA, non-interlaced
10877080      0xA5F898        PNG image, 212 x 212, 8-bit/color RGBA, non-interlaced
10915293      0xA68DDD        PNG image, 346 x 80, 8-bit/color RGBA, non-interlaced
10915947      0xA6906B        PNG image, 21 x 21, 8-bit/color RGBA, non-interlaced
10916207      0xA6916F        PNG image, 630 x 46, 8-bit/color RGBA, non-interlaced
10916751      0xA6938F        PNG image, 28 x 56, 8-bit/color RGBA, non-interlaced
10917457      0xA69651        PNG image, 360 x 100, 8-bit/color RGBA, non-interlaced
10918190      0xA6992E        PNG image, 56 x 56, 8-bit/color RGBA, non-interlaced
10918529      0xA69A81        PNG image, 116 x 72, 8-bit/color RGBA, non-interlaced
10920096      0xA6A0A0        PNG image, 1403 x 903, 8-bit/color RGBA, non-interlaced
11238218      0xAB7B4A        PNG image, 1403 x 903, 8-bit/color RGBA, non-interlaced
11556340      0xB055F4        PNG image, 80 x 80, 8-bit/color RGBA, non-interlaced
11558031      0xB05C8F        PNG image, 1403 x 903, 8-bit/color RGBA, non-interlaced
11876153      0xB53739        PNG image, 346 x 80, 8-bit/color RGBA, non-interlaced
11876821      0xB539D5        PNG image, 56 x 56, 8-bit/color RGBA, non-interlaced
11877344      0xB53BE0        PNG image, 56 x 56, 8-bit/color RGBA, non-interlaced
11877747      0xB53D73        PNG image, 630 x 46, 8-bit/color RGBA, non-interlaced
11878293      0xB53F95        Zlib compressed data, default compression
11879135      0xB542DF        PNG image, 116 x 68, 8-bit/color RGBA, non-interlaced
11880805      0xB54965        PNG image, 116 x 72, 8-bit/color RGBA, non-interlaced
11882451      0xB54FD3        Zlib compressed data, default compression
11882714      0xB550DA        PNG image, 21 x 21, 8-bit/color RGBA, non-interlaced
11901267      0xB59953        7-zip archive data, version 0.4
12391940      0xBD1604        JBOOT STAG header, image id: 9, timestamp 0x9EE32EC0, image size: 3223321362 bytes, image JBOOT checksum: 0x99DB, header JBOOT checksum: 0xDDD9
23879313      0x16C5E91       JBOOT STAG header, image id: 12, timestamp 0x398431F0, image size: 32953861 bytes, image JBOOT checksum: 0x68C3, header JBOOT checksum: 0xB469
27097823      0x19D7ADF       JBOOT STAG header, image id: 11, timestamp 0x54ADC399, image size: 3033842013 bytes, image JBOOT checksum: 0x75F7, header JBOOT checksum: 0xCB3
29313434      0x1BF499A       MySQL ISAM index file Version 11
34598584      0x20FEEB8       JBOOT STAG header, image id: 6, timestamp 0x984E9BB2, image size: 1376043829 bytes, image JBOOT checksum: 0x6C1D, header JBOOT checksum: 0xE1B0
42439619      0x28793C3       JBOOT STAG header, image id: 6, timestamp 0x78676792, image size: 231028462 bytes, image JBOOT checksum: 0x4471, header JBOOT checksum: 0xD7CF
43959915      0x29EC66B       Zip archive data, at least v2.0 to extract, name: cert/nss/
43959954      0x29EC692       Zip archive data, at least v2.0 to extract, compressed size: 99969, uncompressed size: 211768, name: cert/nss/certutil.exe
44059980      0x2A04D4C       Zip archive data, at least v2.0 to extract, compressed size: 208127, uncompressed size: 460088, name: cert/nss/freebl3.dll
```

## 7z 列表（前 60 行）
```
(未跑 7z)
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
