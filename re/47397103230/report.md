# reverse-box run 47397103230

- 样本: http://119.3.40.126/router_plugin_new_test/acc-gw.router.arm64
- sha256: c06b133dc4c1e49a5d2888fba99cbf204840e5ee5ac9851da3c9f9ac2033afdc
- size: 7569448
- ops: file,7z,strings
- note: ARTEX 请求（网关代投）

## 文件类型
```
sample.bin: ELF 64-bit LSB executable, ARM aarch64, version 1\012-  (SYSV), statically linked, stripped\012- data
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
1 file, 7569448 bytes (7393 KiB)

Listing archive: sample.bin

--
Path = sample.bin
Type = ELF
Physical Size = 7569448
CPU = ARM64
64-bit = +
Host OS = None
Characteristics = Executable file
Comment = 
{
STACK: Write Read
Segments: 5
Sections: 17
}
Headers Size = 1432

----------
Path = NULL
Size = 0
Virtual Size = 0
Offset = 0
Virtual Address = 0x0
Type = NULL
Characteristics = 
Entry Size = 0
Link Section = 
Info Section = 

Path = .init
Size = 16
Virtual Size = 16
Offset = 344
Virtual Address = 0x400158
Type = PROGBITS
Characteristics = ALLOC EXECINSTR
Entry Size = 0
Link Section = 
Info Section = 

Path = .text
Size = 5482152
Virtual Size = 5482152
Offset = 368
Virtual Address = 0x400170
Type = PROGBITS
Characteristics = ALLOC EXECINSTR
Entry Size = 0
Link Section = 
Info Section = 

Path = .fini
```

## upx
```
(未跑 upx)
```

## 字符串命中（URL / 路径 / 版本 / 关键词）
```
/workspace/code/leigod_acc_2.0/code/accengine/utils/DnsMgr.cpp
/workspace/code/leigod_acc_2.0/code/accengine/utils/IpRegionManager/IpRegionSearcher.cpp
LeigodMobileHostEngine
/workspace/code/leigod_acc_2.0/code/accengine/utils/S5Mgr.cpp
/workspace/code/leigod_acc_2.0/code/accengine/utils/UtilSocket.cpp
/workspace/code/leigod_acc_2.0/code/accengine/utils/icmp_ping.cpp
/workspace/code/leigod_acc_2.0/code/accengine/third_party/lwip/sock/TunTcp.cpp
/workspace/code/leigod_acc_2.0/code/accengine/third_party/lwip/sock/TunUdp.cpp
/workspace/code/leigod_acc_2.0/code/accengine/third_party/lwip/sock/lwip_api.cpp
/workspace/code/leigod_acc_2.0/code/accengine/engine/core/CallbackEngine.cpp
/workspace/code/leigod_acc_2.0/code/accengine/engine/core/Dispatcher.cpp
/workspace/code/leigod_acc_2.0/code/accengine/engine/router_box/../../utils/Matcher.h
/workspace/code/leigod_acc_2.0/code/accengine/engine/core/GameAccMgr.cpp
/workspace/code/leigod_acc_2.0/code/accengine/engine/core/HeartbeatMgr.cpp
appEngineVersion
/workspace/code/leigod_acc_2.0/code/accengine/engine/core/IfIoUnit.cpp
/workspace/code/leigod_acc_2.0/code/accengine/engine/core/NetManager.cpp
/workspace/code/leigod_acc_2.0/code/accengine/engine/core/ReporterMgr.cpp
HTTP Version Not Supported
/workspace/code/leigod_acc_2.0/code/accengine/engine/core/TcpIoUnit.cpp
/workspace/code/leigod_acc_2.0/code/accengine/engine/router_box/../../utils/RateLimiter.h
/workspace/code/leigod_acc_2.0/code/accengine/engine/core/TunSslTcpIoUnit.cpp
Supported TLS versions: %s
/workspace/code/leigod_acc_2.0/code/accengine/engine/core/TunTcpIoUnit.cpp
/workspace/code/leigod_acc_2.0/code/accengine/engine/core/TunnelHeartBeatIo.cpp
/workspace/code/leigod_acc_2.0/code/accengine/engine/core/UdpIoUnit.cpp
/workspace/code/leigod_acc_2.0/code/accengine/engine/core/UtilIoUnit.cpp
bool Router::AccNodeInfo::parse_acc_node(const string&)
void Router::AccConf::print_parse_result()
void Router::AccConf::print_base_config(tBaseConfig&)
void Router::from_json(const SafeJson&, Router::AuthConf&)
void Router::from_json(const SafeJson&, Router::GameConf&)
void Router::from_json(const SafeJson&, Router::IPDataConf&)
void Router::from_json(const SafeJson&, Router::UserConf&)
static bool Router::AccConf::delete_acc_conf(Router::DEVICE_TYPE)
bool Router::AccConf::save_acc_conf()
std::string Router::AccConf::load_acc_conf()
void Router::from_json(const SafeJson&, Router::AccOneNodeInAll&)
void Router::from_json(const SafeJson&, Router::LimitConf&)
void Router::from_json(const SafeJson&, Router::ReportNode&)
void Router::from_json(const SafeJson&, Router::ServerConf&)
void Router::from_json(const SafeJson&, Router::RulesConf&)
void Router::from_json(const SafeJson&, Router::AccConf&)
bool Router::AccConf::parse_acc_conf()
bool Router::AccConf::save(Router::DEVICE_TYPE, const string&)
bool Router::AccConf::load(Router::DEVICE_TYPE, std::string&)
bool Router::AccConf::load(const string&)
/workspace/code/leigod_acc_2.0/code/accengine/engine/router_box/common/AccConf.cpp
acc-gw.router
_acc_conf.json
https://opapi.xxghh.biz/speed/router/heartbeat
acc_core_conf.json
/workspace/code/leigod_acc_2.0/code/accengine/engine/router_box/common/AccCoreBase.cpp
new router acc conf failed
load router acc conf failed
13RouterAccConf
bool AccCoreConf::get_box_acc_conf(Router::DEVICE_TYPE, const string&, BoxAccConf&)
void from_json(const SafeJson&, RouterAccConf&)
bool AccCoreConf::load_router_acc_conf(RouterAccConf&)
/workspace/code/leigod_acc_2.0/code/accengine/engine/router_box/common/AccCoreConf.cpp
(无命中)
```

## 原始字符串（前 40 行，完整见 out/strings.txt）
```
 @@ybB@y_
 @@ybB@y_
T @@ybB@y_
 @@ybB@y_
hb8%hb8B
B@9`BB9?
T$@@9C@@9
T$ B9C@@9
TF@@9dB@9
TF@@9dBC9
TF@@9dBF9
A$@y@ @y?
A$@y@ @y?
 @y% @yd
" @y` @ya
 @yd"@yC
a"@y@ @yS
D @ye @y
TbB@9!3A9_
P@9bR@9_
@@9aB@9_
a(@yb\@9   
A @y@$@ya
a(@ydX@9b\@9   
" @y $@y
ZAy   KA @y
hb8jig8_
hb8jig8_
kz8!kz8B
kz8!kz8B
T!hOQ!l7q!
ja8bh!8!
 @@ybB@y_
 @@yb@@y_
TajA9`nA9A
 @@ybB@y_
V(O1V0OsV(O
V(O!T0O&
N0V8ORV8O
Rcj@9a2@y
```
