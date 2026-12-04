# reverse-box run 47397957960

- 样本: http://119.3.40.126/router_plugin_new_test/acc-gw.router.arm
- sha256: 5fa638ef15da6d78409443a5134ac6e95915b7d3786fd30f8a40fbadad5d6e13
- size: 7101084
- ops: file,7z,strings
- note: ARTEX 请求（网关代投）

## 文件类型
```
sample.bin: ELF 32-bit LSB executable, ARM, EABI5 version 1\012-  (SYSV), statically linked, stripped\012- data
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
1 file, 7101084 bytes (6935 KiB)

Listing archive: sample.bin

--
Path = sample.bin
Type = ELF
Physical Size = 7101084
CPU = ARM SF ABI:5
Host OS = None
Characteristics = Executable file
Comment = 
{
STACK: Write Read
Segments: 6
Sections: 18
}
Headers Size = 964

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
Size = 12
Virtual Size = 12
Offset = 244
Virtual Address = 0x100F4
Type = PROGBITS
Characteristics = ALLOC EXECINSTR
Entry Size = 0
Link Section = 
Info Section = 

Path = .text
Size = 6006984
Virtual Size = 6006984
Offset = 256
Virtual Address = 0x10100
Type = PROGBITS
Characteristics = ALLOC EXECINSTR
Entry Size = 0
Link Section = 
Info Section = 

Path = .fini
Size = 12
```

## upx
```
(未跑 upx)
```

## 字符串命中（URL / 路径 / 版本 / 关键词）
```
/workspace/code/leigod_acc_2.0/code/accengine/utils/DnsMgr.cpp
/workspace/code/leigod_acc_2.0/code/accengine/utils/IpRegionManager/IpRegionSearcher.cpp
/workspace/code/leigod_acc_2.0/code/accengine/utils/S5Mgr.cpp
LeigodMobileHostEngine
/workspace/code/leigod_acc_2.0/code/accengine/utils/UtilSocket.cpp
/workspace/code/leigod_acc_2.0/code/accengine/third_party/lwip/sock/TunTcp.cpp
/workspace/code/leigod_acc_2.0/code/accengine/third_party/lwip/sock/TunUdp.cpp
/workspace/code/leigod_acc_2.0/code/accengine/third_party/lwip/sock/lwip_api.cpp
/workspace/code/leigod_acc_2.0/code/accengine/engine/core/CallbackEngine.cpp
/workspace/code/leigod_acc_2.0/code/accengine/engine/core/Dispatcher.cpp
/workspace/code/leigod_acc_2.0/code/accengine/engine/core/GameAccMgr.cpp
/workspace/code/leigod_acc_2.0/code/accengine/engine/core/HeartbeatMgr.cpp
appEngineVersion
/workspace/code/leigod_acc_2.0/code/accengine/engine/core/IfIoUnit.cpp
/workspace/code/leigod_acc_2.0/code/accengine/engine/core/NetManager.cpp
/workspace/code/leigod_acc_2.0/code/accengine/engine/core/ReporterMgr.cpp
/workspace/code/leigod_acc_2.0/code/accengine/engine/core/TcpIoUnit.cpp
/workspace/code/leigod_acc_2.0/code/accengine/engine/router_box/../../utils/RateLimiter.h
/workspace/code/leigod_acc_2.0/code/accengine/engine/core/TunSslTcpIoUnit.cpp
Supported TLS versions: %s
/workspace/code/leigod_acc_2.0/code/accengine/engine/core/TunTcpIoUnit.cpp
/workspace/code/leigod_acc_2.0/code/accengine/engine/core/TunnelHeartBeatIo.cpp
/workspace/code/leigod_acc_2.0/code/accengine/engine/core/UdpIoUnit.cpp
/workspace/code/leigod_acc_2.0/code/accengine/engine/core/UtilIoUnit.cpp
bool Router::AccNodeInfo::parse_acc_node(const std::string&)
/workspace/code/leigod_acc_2.0/code/accengine/engine/router_box/common/AccConf.cpp
void Router::AccConf::print_parse_result()
void Router::AccConf::print_base_config(tBaseConfig&)
static bool Router::AccConf::delete_acc_conf(Router::DEVICE_TYPE)
bool Router::AccConf::save_acc_conf()
std::string Router::AccConf::load_acc_conf()
acc-gw.router
_acc_conf.json
https://opapi.xxghh.biz/speed/router/heartbeat
acc_core_conf.json
void Router::from_json(const SafeJson&, LimitConf&)
void Router::from_json(const SafeJson&, AuthConf&)
void Router::from_json(const SafeJson&, GameConf&)
void Router::from_json(const SafeJson&, IPDataConf&)
void Router::from_json(const SafeJson&, AccOneNodeInAll&)
void Router::from_json(const SafeJson&, UserConf&)
void Router::from_json(const SafeJson&, ReportNode&)
void Router::from_json(const SafeJson&, ServerConf&)
void Router::from_json(const SafeJson&, RulesConf&)
void Router::from_json(const SafeJson&, AccConf&)
bool Router::AccConf::parse_acc_conf()
bool Router::AccConf::save(Router::DEVICE_TYPE, const std::string&)
bool Router::AccConf::load(Router::DEVICE_TYPE, std::string&)
bool Router::AccConf::load(const std::string&)
/workspace/code/leigod_acc_2.0/code/accengine/engine/router_box/common/AccCoreBase.cpp
new router acc conf failed
load router acc conf failed
/workspace/code/leigod_acc_2.0/code/accengine/engine/router_box/common/AccCoreConf.cpp
this is a router
bool AccCoreConf::get_box_acc_conf(Router::DEVICE_TYPE, const std::string&, BoxAccConf&)
void from_json(const SafeJson&, RouterAccConf&)
bool AccCoreConf::load_router_acc_conf(RouterAccConf&)
13RouterAccConf
_acc_data.json
void AccCoreDataCache::remove(Router::DEVICE_TYPE)
(无命中)
```

## 原始字符串（前 40 行，完整见 out/strings.txt）
```
UUUU3333
vector::_M_range_insert
basic_string: construction from null is not valid
basic_string::substr
%s: __pos (which is %zu) > this->size() (which is %zu)
basic_string::append
std::string DnsMgr::get_domain(uint32_t)
/workspace/code/leigod_acc_2.0/code/accengine/utils/DnsMgr.cpp
get domain(%s) from cache by ip:%s
static std::string DnsMgr::read_name(const std::vector<char>&, size_t&)
read_name: Offset exceeds buffer size.
read_name: Offset out of bounds for compression pointer.
read_name: Offset and length exceed buffer size.
read_name: Reached maximum iteration count, possible infinite loop.
static bool DnsMgr::is_dns_packet(const char*, int, std::string&)
packet len:%d is less than the dns header length:%d
cannot create std::vector larger than max_size()
the packet is not the dns header
parse dns packet, get domain:%s
static void DnsMgr::parse_dns_response(const std::vector<char>&, std::vector<unsigned int>&, std::vector<std::__cxx11::basic_string<char> >&, std::string*)
parse_dns_response: DNS response size is 0.
parse_dns_response: Response size too small for DNS header.
parse_dns_response: Offset out of bounds in question section.
parse_dns_response: Offset exceeds buffer size after question name.
parse_dns_response begin...
parse_dns_response: Offset out of bounds in answer section.
parse_dns_response search domain:%s
parse_dns_response: Offset exceeds buffer size for answer metadata.
parse_dns_response: Offset exceeds buffer size for answer data.
dns response entry domain:%s, IPv4 Address: %s
dns response entry domain:%s, IPv6 Address: %s
ignoring dns response entry answer type: %hu (CNAME(type is 5) or other)
parse_dns_response end.
static int DnsMgr::detect_fastest_dns(tSrvAddrInfo&, std::vector<tIpPort>&, tAddrInfo*, tAddrInfo*)
------------------detect_fastest_dns start
dns config error, at least there should be one local dns and one remote dns
detect_fastest_dns dns node::%s:%hu is_local_dns:%d
find not find line:%hu server!
www.baidu.com
udp_pkg failed
```
