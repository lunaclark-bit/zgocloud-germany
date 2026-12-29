# ZgoCloud 德国三网 9929 新机上架：性能、路由与解锁实测记录

ZgoCloud 近日补货了一款德国机房新机型，上游接入 netlab，回程三网统一汇入 9929（CUII）链路，定位是低价欧洲落地机。下面把套餐、跑分、测速、去回程路由以及流媒体解锁全部实测一遍，方便大家下单前做判断。想直接看套餐和下单入口的，可以走 [ZgoCloud 德国新机购买通道](https://lihi2.me/4oFe4)。

---

## 一、套餐规格与价格

目前在售共两档配置，均为 KVM 虚拟化、200Mbps 带宽：

| 内存 | CPU | NVMe | 流量 | 价格 | 购买 |
| --- | --- | --- | --- | --- | --- |
| 1G | 1核 | 10G | 1T/月@200Mbps带宽 | $45/年 | [购买链接](https://lihi2.me/4oFe4) |
| 2G | 2核 | 20G | 2T/月@200Mbps带宽 | $88/年 | [购买链接](https://lihi2.me/4oFe4) |

年付折算下来每月不到 4 美元，在欧洲 9929 线路里属于定价比较激进的一档。

---

## 二、硬件与跑分（GB5）

处理器为 AMD EPYC 7K62（7002 系列），主频约 2595MHz，系统为 Debian 12，磁盘读写成绩中上：

```
Basic System Information:
---------------------------------
Uptime : 0 days, 0 hours, 28 minutes
Processor : AMD EPYC 7K62 48-Core Processor
CPU cores : 1 @ 2595.124 MHz
AES-NI : ✔ Enabled
VM-x/AMD-V : ❌ Disabled
RAM : 925.3 MiB
Swap : 512.0 MiB
Disk : 9.9 GiB
Distro : Debian GNU/Linux 12 (bookworm)
Kernel : 6.1.0-51-amd64
VM Type : KVM
IPv4/IPv6 : ✔ Online / ❌ Offline
IPv4 Network Information:
---------------------------------
ISP : Dawson Data Limited
ASN : Unknown
Host : Dawson Data Limited
Location : Hong Kong, Kowloon ()
Country : Hong Kong
fio Disk Speed Tests (Mixed R/W 50/50) (Partition /dev/sda3):
---------------------------------
Block Size | 4k (IOPS) | 64k (IOPS)
------ | --- ---- | ---- ----
Read | 257.12 MB/s (62.7k) | 778.28 MB/s (11.8k)
Write | 257.80 MB/s (62.9k) | 782.38 MB/s (11.9k)
Total | 514.92 MB/s (125.7k) | 1.56 GB/s (23.8k)
| |
Block Size | 512k (IOPS) | 1m (IOPS)
------ | --- ---- | ---- ----
Read | 1.04 GB/s (1.9k) | 1.04 GB/s (995)
Write | 1.10 GB/s (2.1k) | 1.11 GB/s (1.0k)
Total | 2.15 GB/s (4.1k) | 2.15 GB/s (2.0k)
Geekbench 5 Benchmark Test:
---------------------------------
Test | Value
Single Core | 1065
Multi Core | 1061
Full Test | https://browser.geekbench.com/v5/cpu/24483210
```

Geekbench 5 单核 1065、多核 1061，完整结果可在 <https://browser.geekbench.com/v5/cpu/24483210> 查看；磁盘 4K 读写各约 257MB/s，1M 大块能跑到 1GB/s 以上，建站或跑轻量服务完全够用。

---

## 三、三网测速

各省市延迟会有浮动，但三网带宽基本能把 200Mbps 吃满，回程也没有出现绕路或丢包异常：

![](./assets/img-a00110376e.png)

---

## 四、路由走向

### 去程

| 运营商 | 路径 |
| --- | --- |
| 电信 | 北京电信 AS4134 → 法兰克福 AS1299 |
| 联通 | 北京联通 AS4837 → 法兰克福 AS10099 |
| 移动 | 北京移动 AS9808 → 法兰克福 AS1299 |

### 回程

三网回程统一走北京陆缆 9929，整体表现不错。以下是各地 NextTrace 实测记录：

```
北京电信 NextTrace v1.7.1 2026-06-16T03:05:06Z c991982 [NextTrace API] preferred API IP - 45.131.71.225 - 87.39ms - Misaka.BER
 1 AS979 中国 香港 as979.net 21.27 ms / 12.89 ms / 15.74 ms
 2 10.80.5.1 * RFC1918 0.86 ms / 11.41 ms / 1.05 ms
 3 *
 4 162.255.48.233 AS10099 [CUG-BACKBONE] 中国 北京 X-I chinaunicomglobal.com 联通 120.96 ms / 120.99 ms / 121.11 ms
 5 210.78.28.169 * [CNC-BACKBONE] 中国 北京 I-C chinaunicom.cn 联通 CUII 132.09 ms / 132.14 ms / 132.22 ms
 6 210.78.30.166 * [CNC-BACKBONE] 中国 北京 CU-CNC-Peer chinaunicom.cn 联通 CUII 133.15 ms / 133.51 ms / 133.25 ms
 7 *
 8 *
 9 *
10 *
11 106.120.254.6 AS4847 [CHINANET-GD] 中国 北京 bj.189.cn 147.03 ms / 146.92 ms / 147.46 ms
12 219.141.147.210 AS4847 [CHINATELECOM-BJ] 中国 北京 bj.189.cn 134.87 ms / 135.00 ms / 134.82 ms
----------------------------------------------------------------------
上海电信 NextTrace v1.7.1 2026-06-16T03:05:06Z c991982 [NextTrace API] preferred API IP - 45.131.71.225 - 54.31ms - Misaka.BER
 1 AS979 中国 香港 as979.net 7.72 ms / 20.11 ms / 16.21 ms
 2 10.80.3.1 * RFC1918 1.07 ms / 0.93 ms / 0.85 ms
 3 *
 4 162.255.48.233 AS10099 [CUG-BACKBONE] 中国 北京 X-I chinaunicomglobal.com 联通 120.92 ms / 121.03 ms / 121.08 ms
 5 210.78.28.165 * [CNC-BACKBONE] 中国 北京 I-C chinaunicom.cn 联通 CUII 121.79 ms / 121.78 ms / 121.75 ms
 6 218.105.131.102 AS9929 [CNC-BACKBONE] 中国 上海 chinaunicom.cn 联通 CUII 150.68 ms / 150.64 ms / 150.71 ms [MPLS: Lbl 6113, TC 0, S 1, TTL 1]
 7 218.105.2.150 AS9929 [CNC-BACKBONE] 中国 上海 chinaunicom.cn 联通 CUII 150.78 ms / 150.78 ms / 150.67 ms
 8 202.97.81.81 AS4134 [CHINANET-BB] 中国 上海 chinatelecom.com.cn 电信 185.75 ms / 179.69 ms / * ms
 9 *
10 61.152.25.177 AS4812 [CHINANET-SH] 中国 上海 chinatelecom.cn 电信 216.04 ms / * ms / * ms
11 61.172.90.38 AS4812 中国 上海市 chinatelecom.cn 电信 224.85 ms / 186.98 ms / 173.87 ms
12 202.96.209.133 AS4812 [CHINANET-SH] 中国 上海 chinatelecom.cn 电信 175.30 ms / 178.26 ms / 180.69 ms
----------------------------------------------------------------------
深圳电信 NextTrace v1.7.1 2026-06-16T03:05:06Z c991982 [NextTrace API] preferred API IP - 45.131.71.225 - 46.80ms - Misaka.BER
 1 AS979 中国 香港 as979.net 19.40 ms / 21.11 ms / 18.98 ms
 2 10.80.1.1 * RFC1918 1.02 ms / 0.99 ms / 0.94 ms
 3 *
 4 162.255.48.233 AS10099 [CUG-BACKBONE] 中国 北京 X-I chinaunicomglobal.com 联通 120.92 ms / 120.92 ms / 120.91 ms
 5 210.78.28.169 * [CNC-BACKBONE] 中国 北京 I-C chinaunicom.cn 联通 CUII 132.26 ms / 132.07 ms / 132.07 ms
 6 218.105.131.146 AS9929 [CNC-BACKBONE] 中国 广东 广州 chinaunicom.cn 联通 CUII 165.90 ms / 165.90 ms / 165.92 ms [MPLS: Lbl 4753, TC 0, S 1, TTL 1]
 7 210.14.161.66 * [CNC-BACKBONE] 中国 广东 广州 164.07 ms / 164.21 ms / 164.12 ms
 8 *
 9 202.97.95.85 AS4134 [CHINANET-BB] 中国 广东 广州 chinatelecom.com.cn 电信 181.60 ms / * ms / * ms
10 14.147.127.74 AS134774 [CHINANET-GD] 中国 广东 深圳 chinatelecom.cn 电信 174.82 ms / 174.81 ms / 174.72 ms
11 *
12 *
13 *
14 *
15 *
----------------------------------------------------------------------
北京联通 NextTrace v1.7.1 2026-06-16T03:05:06Z c991982 [NextTrace API] preferred API IP - 45.131.71.225 - 46.73ms - Misaka.BER
 1 AS979 中国 香港 as979.net 15.75 ms / 15.09 ms / 16.20 ms
 2 10.80.4.1 * RFC1918 1.00 ms / 1.09 ms / 1.12 ms
 3 *
 4 162.255.48.233 AS10099 [CUG-BACKBONE] 中国 北京 X-I chinaunicomglobal.com 联通 120.89 ms / 120.98 ms / 121.03 ms
 5 210.78.28.161 * [CNC-BACKBONE] 中国 北京 I-C chinaunicom.cn 联通 CUII 121.84 ms / * ms / * ms
 6 210.78.30.158 * [CNC-BACKBONE] 中国 北京 chinaunicom.cn 联通 CUII 132.47 ms / 132.34 ms / 132.25 ms
 7 *
 8 219.158.109.189 AS4837 [CU169-BACKBONE] 中国 北京 chinaunicom.cn 联通 138.97 ms / * ms / * ms
 9 125.33.186.90 AS4808 [UNICOM-BJ] 中国 北京 www.bbn.com.cn 联通 123.20 ms / 123.35 ms / 123.03 ms
10 202.106.50.1 AS4808 [UNICOM-BJ] 中国 北京 丰台区 www.bbn.com.cn 联通 122.77 ms / 122.76 ms / 122.81 ms
----------------------------------------------------------------------
上海联通 NextTrace v1.7.1 2026-06-16T03:05:06Z c991982 [NextTrace API] preferred API IP - 45.131.71.225 - 47.84ms - Misaka.BER
 1 AS979 中国 香港 as979.net 76.63 ms / 26.37 ms / 126.87 ms
 2 10.80.5.1 * RFC1918 3.47 ms / 6.73 ms / 0.87 ms
 3 *
 4 162.255.48.233 AS10099 [CUG-BACKBONE] 中国 北京 X-I chinaunicomglobal.com 联通 120.95 ms / 121.64 ms / 120.94 ms
 5 210.78.28.165 * [CNC-BACKBONE] 中国 北京 I-C chinaunicom.cn 联通 CUII 121.52 ms / 121.65 ms / 121.54 ms
 6 218.105.131.102 AS9929 [CNC-BACKBONE] 中国 上海 chinaunicom.cn 联通 CUII 150.55 ms / 150.55 ms / 150.60 ms [MPLS: Lbl 6113, TC 0, S 1, TTL 1]
 7 218.105.2.150 AS9929 [CNC-BACKBONE] 中国 上海 chinaunicom.cn 联通 CUII 150.54 ms / 150.50 ms / 150.56 ms
 8 *
 9 *
10 *
11 112.64.250.202 AS17621 [APNIC-AP] 中国 上海 chinaunicom.cn 联通 142.54 ms / * ms / * ms
12 210.22.97.1 AS17621 [CNCNET-SH] 中国 上海 闵行区 chinaunicom.cn 联通 143.81 ms / 143.84 ms / 143.83 ms
----------------------------------------------------------------------
深圳联通 NextTrace v1.7.1 2026-06-16T03:05:06Z c991982 [NextTrace API] preferred API IP - 45.131.71.225 - 47.60ms - Misaka.BER
 1 AS979 中国 香港 as979.net 23.46 ms / 14.96 ms / 11.70 ms
 2 10.80.1.1 * RFC1918 0.82 ms / 0.78 ms / 1.03 ms
 3 *
 4 162.255.48.205 AS10099 [CUG-BACKBONE] 中国 北京 X-I FRA->PEK chinaunicomglobal.com 联通 120.98 ms / 120.98 ms / 121.00 ms
 5 210.78.28.173 * [CNC-BACKBONE] 中国 北京 I-C chinaunicom.cn 联通 CUII 122.43 ms / 133.90 ms / 122.52 ms
 6 218.105.131.146 AS9929 [CNC-BACKBONE] 中国 广东 广州 chinaunicom.cn 联通 CUII 156.21 ms / 156.21 ms / 156.25 ms [MPLS: Lbl 5567, TC 0, S 1, TTL 1]
 7 210.14.161.66 * [CNC-BACKBONE] 中国 广东 广州 155.16 ms / 154.37 ms / 154.45 ms
 8 *
 9 *
10 *
11 120.80.147.254 AS17623 [APNIC-AP] 中国 广东 深圳 chinaunicom.cn 联通 163.60 ms / 163.58 ms / 179.35 ms
12 210.21.196.6 AS17623 中国 广东 深圳 宝安区 chinaunicom.cn 联通 150.35 ms / 150.38 ms / 150.32 ms
----------------------------------------------------------------------
北京移动 NextTrace v1.7.1 2026-06-16T03:05:06Z c991982 [NextTrace API] preferred API IP - 45.131.71.225 - 48.31ms - Misaka.BER
 1 AS979 中国 香港 as979.net 11.77 ms / 15.41 ms / 11.12 ms
 2 10.80.5.1 * RFC1918 1.00 ms / 0.94 ms / 11.24 ms
 3 *
 4 162.255.48.233 AS10099 [CUG-BACKBONE] 中国 北京 X-I chinaunicomglobal.com 联通 120.89 ms / 120.95 ms / 120.93 ms
 5 210.78.28.165 * [CNC-BACKBONE] 中国 北京 I-C chinaunicom.cn 联通 CUII 121.93 ms / 121.84 ms / 121.83 ms
 6 210.78.30.158 * [CNC-BACKBONE] 中国 北京 chinaunicom.cn 联通 CUII 132.10 ms / 131.94 ms / 132.00 ms
 7 *
 8 *
 9 *
10 221.183.46.178 AS9808 [CMNET] 中国 北京 chinamobileltd.com 移动 124.37 ms / 124.35 ms / 124.38 ms
11 221.183.130.142 AS9808 [CMNET] 中国 北京 chinamobileltd.com 移动 153.94 ms / 153.92 ms / * ms
12 221.179.155.161 AS56048 [CMNET] 中国 北京 bj.10086.cn 移动 126.48 ms / 126.47 ms / 126.45 ms
----------------------------------------------------------------------
上海移动 NextTrace v1.7.1 2026-06-16T03:05:06Z c991982 [NextTrace API] preferred API IP - 45.131.71.225 - 47.10ms - Misaka.BER
 1 AS979 中国 香港 as979.net 21.02 ms / 19.78 ms / 17.72 ms
 2 10.80.2.1 * RFC1918 0.93 ms / 0.89 ms / 0.99 ms
 3 *
 4 162.255.48.205 AS10099 [CUG-BACKBONE] 中国 北京 X-I FRA->PEK chinaunicomglobal.com 联通 120.92 ms / 120.97 ms / 120.93 ms
 5 210.78.28.161 * [CNC-BACKBONE] 中国 北京 I-C chinaunicom.cn 联通 CUII 111.99 ms / 112.11 ms / 112.02 ms
 6 218.105.131.102 AS9929 [CNC-BACKBONE] 中国 上海 chinaunicom.cn 联通 CUII 141.32 ms / 141.05 ms / 141.01 ms [MPLS: Lbl 6113, TC 0, S 1, TTL 1]
 7 218.105.2.150 AS9929 [CNC-BACKBONE] 中国 上海 chinaunicom.cn 联通 CUII 140.99 ms / 140.96 ms / 141.13 ms
 8 219.158.32.1 AS4837 [CU169-BACKBONE] 中国 上海 chinaunicom.cn 联通 132.55 ms / 132.56 ms / 132.71 ms
 9 219.158.35.162 AS4837 [CU169-BACKBONE] 中国 上海 chinaunicom.cn 联通 186.91 ms / * ms / * ms
10 221.183.90.253 AS9808 [CMNET] 中国 上海 chinamobileltd.com 移动 187.60 ms / 187.68 ms / * ms
11 221.183.144.74 AS9808 [CMNET] 中国 上海 chinamobileltd.com 移动 188.53 ms / 188.27 ms / * ms
12 *
13 211.136.112.252 AS24400 [CMNET] 中国 上海 sh.10086.cn 移动 203.07 ms / 203.24 ms / 203.12 ms
14 211.136.112.200 AS24400 [CMNET] 中国 上海 浦东新区 sh.10086.cn 移动 146.23 ms / 143.84 ms / 143.71 ms
----------------------------------------------------------------------
深圳移动 NextTrace v1.7.1 2026-06-16T03:05:06Z c991982 [NextTrace API] preferred API IP - 45.131.71.225 - 46.60ms - Misaka.BER
 1 AS979 中国 香港 as979.net 91.90 ms / 41.58 ms / 17.21 ms
 2 10.80.2.1 * RFC1918 0.92 ms / 0.97 ms / 0.86 ms
 3 *
 4 162.255.48.205 AS10099 [CUG-BACKBONE] 中国 北京 X-I FRA->PEK chinaunicomglobal.com 联通 121.04 ms / 121.02 ms / 121.07 ms
 5 210.78.28.169 * [CNC-BACKBONE] 中国 北京 I-C chinaunicom.cn 联通 CUII 122.40 ms / 122.71 ms / 122.44 ms
 6 218.105.131.146 AS9929 [CNC-BACKBONE] 中国 广东 广州 chinaunicom.cn 联通 CUII 156.49 ms / 156.80 ms / 160.67 ms [MPLS: Lbl 5567, TC 0, S 1, TTL 1]
 7 210.14.161.62 * [CNC-BACKBONE] 中国 广东 广州 154.38 ms / 154.55 ms / 154.16 ms
 8 *
 9 *
10 221.183.94.173 AS9808 [CMNET] 中国 广东 广州 chinamobileltd.com 移动 156.72 ms / * ms / * ms
11 221.183.71.78 AS9808 [CMNET] 中国 广东 广州 chinamobileltd.com 移动 183.93 ms / 183.95 ms / 183.98 ms
12 221.183.110.166 AS9808 [CMNET] 中国 广东 广州 chinamobileltd.com 移动 185.02 ms / 185.09 ms / 184.88 ms
13 120.196.165.24 AS56040 [APNIC-AP] 中国 广东 深圳 gd.10086.cn 移动 158.18 ms / 158.18 ms / 158.17 ms
```

### 路由小结

去程三家各自从北京陆缆骨干出境，回程则统一收敛到 9929。整体路由干净，没有明显的绕路或怪异跳点，但不同省份的实测结果仍会存在差异。由于出口集中在北京，北方用户延迟体感会更占优势。

---

## 五、流媒体与 IP 解锁

这台机器当前使用的 IP 属于香港广播段、落地德国，可能刚完成广播不久，地理位置数据库还没同步过来，估计再过一两周就会正确归到德国。现阶段解锁表现比较一般：

![](./assets/img-57f70c0289.png)

---

## 六、综合点评

- **硬件**：中规中矩，谈不上惊艳，也没有拖后腿。
- **线路**：三网回程 9929、去程各自骨干，路由没有硬伤，北方用户更友好。
- **解锁**：暂时一般，需要等 IP 归属地刷新后再观察。
- **价格**：两档年付都很便宜，这是最大的卖点。
- **售后**：下单 3 天内且流量使用不超过 10G，可提工单申请全额退款，试错成本很低。

综合来看，这款德国新机更适合用来做欧洲落地、备份节点或轻量业务机；对解锁有硬性要求的用户，建议等 IP 归属地更新后再做决定。想入手的可以直接走 [ZgoCloud 官方购买链接](https://lihi2.me/4oFe4) 下单，价格与配置以上方表格为准。

---

