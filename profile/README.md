
你有没有遇到过这种情况——

晚上打开某台服务器想跑个任务，结果等了两分钟，页面还没出来。一测延迟，240ms。再一查，走的是普通绕行线路，不知道绕了几个国家。

人不崩，但服务器崩了那种感觉。

当时我就在想：要不要换个有三网 CN2 GIA 的机器？搜了一圈，最便宜的能用 GIA 线路的洛杉矶 VPS，随随便便就是月付十几刀，一年下来快两百美元了。性价比？聊什么性价比，直接付就完了。

后来有人在群里甩了一个链接，说 DMIT 的 LAX.Pro.MALIBU 补货了，年付 49.9 美元，三网 CN2 GIA，我当时没太当回事，觉得可能是老旧信息。

结果真的是补货了。

---

## DMIT 是什么来头，值得信任吗？

DMIT 成立于 2017 年前后，最初由几个留美学生创立，现在是美国注册公司，机房分布在美国洛杉矶、中国香港和日本东京。

为什么这家值得关注？有一个细节很说明问题：**搬瓦工的 CN2 GIA 线路，用的就是 DMIT 的机房。** 所以某种程度上，用 DMIT 是在用搬瓦工的上游，还省了中间商的价差。

硬件方面，DMIT 全系列标配 AMD EPYC 高性能处理器，NVMe SSD，实测读写速度轻松跑到 1GB/s 以上。IP 被墙后每 15 天可以免费更换一次（自助操作，不用发工单）。流量超额之后不停机，只是限速，这个设计还挺人性化的。

支付方式支持支付宝、微信支付和 PayPal，对国内用户友好。退款政策：购买 3 天内、使用流量不超过 30GB 可以申请全额退款，30 天内按剩余价值比例退款。

---

## $49.99 那个套餐，到底是什么

说正事。

这次让人心动的补货套餐叫 **LAX.AN4.Pro.MALIBU**，简称 MALIBU，属于洛杉矶 Premium（Pro）系列，也就是三网 CN2 GIA 线路那一批。配置如下：

| 参数 | 数值 |
|---|---|
| CPU | 1 vCPU |
| 内存 | 1 GB RAM |
| 硬盘 | 20 GB SSD |
| 流量 | 1000 GB/月 |
| 带宽 | 1 Gbps |
| IP | 1 IPv4 + 1 IPv6 /64 |
| 线路 | 三网回程 CN2 GIA（AS4809）|
| 去程 | 电信/联通直连走 CN2，移动走 CMIN2（AS58807）|
| **价格** | **$49.9 / 年** |

这套配置对标搬瓦工 $99.99/年 的 CN2 GIA 限量版，半价拿到相同线路，差距主要在配置规格（内存和流量）。对个人用户来说，1G 内存 + 1TB 流量完全够跑轻量应用，或者作为中转节点使用。

这个套餐是限量的，DMIT 不定期补货，每次都很快卖光（有人统计过，MALIBU 最快一天售罄）。

👉 [立即抢购 LAX.Pro.MALIBU — 年付 $49.9，三网 CN2 GIA](https://www.dmit.io/aff.php?aff=13832&pid=186)

---

## 什么时候该盯着补货？

DMIT 官方的补货节奏没有规律，通常会在以下几个时间点出现：

**节假日 / 大促节点** — 黑五、双十一、圣诞元旦、春节前后，这几个时间点基本每年都有动作。  
**不定期随机补货** — 这种最难预测，DMIT 有个 Telegram 频道（@dmitnews）会第一时间推送，建议直接订阅，比刷论坛快。  
**硬件升级后** — DMIT 做了硬件升级（比如换到 AMD EPYC 9005 系列处理器），有时会配合补货/特价同步推出。

对于 MALIBU 这款，各平台记录在案的补货时间包括：2024 年 5 月、7 月、10 月；2025 年 1 月、11 月；2026 年 3 月。周期大概是 1-3 个月一次，量不大，每次都很快清空。

---

## 为什么 CN2 GIA 在这个价位这么难找？

说个背景，帮大家理解为什么 $49.9 这个价格这么特殊。

CN2 GIA（China Telecom Global 的 IP Transit 中专线路）是中国电信的高端国际带宽产品，特点是去程回程都走 GIA 主干，延迟稳定、丢包率低，是目前民用线路里到大陆体验最好的之一。

问题在于，**这条线路的带宽成本很高**，供应商不可能大量低价出售。市面上能跑真 CN2 GIA 的美国 VPS，稍微体面一点的月付至少 $10 起，年付 $100+ 是常态。

DMIT 的 MALIBU 之所以能做到 $49.9，是因为它：
- 是限量版，不是常规在售套餐
- 配置做了取舍（1G 内存、1T 流量）
- 属于 DMIT 的"放量走量"策略，吸引新用户进来

所以它不是常驻的正常价格，是限时/限量优惠。错过了就只能等下次补货，或者看常规套餐。

---

## DMIT 全系套餐一览

搞清楚 MALIBU 的位置之后，再来看 DMIT 的完整产品线。DMIT 目前运营洛杉矶、香港、东京三个机房，每个机房分 Premium（Pro）、Eyeball（EB）、Tier 1（T1）三种线路档次。

### 洛杉矶 — LAX.AN4.Pro（三网 CN2 GIA）

| 套餐 | CPU | 内存 | 硬盘 | 月流量 | 带宽 | 价格 | 购买 |
|---|---|---|---|---|---|---|---|
| TINY | 1核 | 2GB | 20GB | 1000GB | 1Gbps | $9.99/月 |  [立即订购](https://www.dmit.io/aff.php?aff=13832&pid=237) |
| Pocket | 2核 | 2GB | 40GB | 1500GB | 4Gbps | $14.90/月 |  [立即订购](https://www.dmit.io/aff.php?aff=13832&pid=238) |
| STARTER | 2核 | 2GB | 80GB | 3000GB | 10Gbps | $29.90/月 |  [立即订购](https://www.dmit.io/aff.php?aff=13832&pid=239) |
| MINI | 4核 | 4GB | 80GB | 5000GB | 10Gbps | $58.88/月 |  [立即订购](https://www.dmit.io/aff.php?aff=13832&pid=240) |
| MICRO | 4核 | 4GB | 160GB | 7000GB | 10Gbps | $74.99/月 |  [立即订购](https://www.dmit.io/aff.php?aff=13832&pid=241) |
| MEDIUM | 6核 | 8GB | 160GB | 15000GB | 10Gbps | $168.88/月 |  [立即订购](https://www.dmit.io/aff.php?aff=13832&pid=242) |
| LARGE | 8核 | 16GB | 320GB | 25000GB | 10Gbps | $338.88/月 |  [立即订购](https://www.dmit.io/aff.php?aff=13832&pid=243) |
| GIANT | 12核 | 24GB | 640GB | 50000GB | 10Gbps | $619.99/月 |  [立即订购](https://www.dmit.io/aff.php?aff=13832&pid=244) |

> 限量版 MALIBU（$49.9/年，1核1G/20GB/1TB/1Gbps）：👉 [点此抢购](https://www.dmit.io/aff.php?aff=13832&pid=186)（有货时可购，售完为止）

### 洛杉矶 — LAX.AN4.EB（Eyeball，三网 CMIN2 优化）

| 套餐 | CPU | 内存 | 硬盘 | 月流量 | 带宽 | 价格 | 购买 |
|---|---|---|---|---|---|---|---|
| TINY | 1核 | 2GB | 20GB | 1500GB | 2Gbps | $9.99/月 |  [立即订购](https://www.dmit.io/aff.php?aff=13832&pid=245) |
| Pocket | 2核 | 2GB | 40GB | 3000GB | 4Gbps | $14.90/月 |  [立即订购](https://www.dmit.io/aff.php?aff=13832&pid=246) |
| STARTER | 2核 | 2GB | 80GB | 5000GB | 10Gbps | $29.90/月 |  [立即订购](https://www.dmit.io/aff.php?aff=13832&pid=247) |
| MINI | 4核 | 4GB | 80GB | 10000GB | 10Gbps | $58.88/月 |  [立即订购](https://www.dmit.io/aff.php?aff=13832&pid=248) |
| MICRO | 4核 | 4GB | 160GB | 14000GB | 10Gbps | $74.99/月 |  [立即订购](https://www.dmit.io/aff.php?aff=13832&pid=249) |
| MEDIUM | 6核 | 8GB | 160GB | 30000GB | 10Gbps | $168.88/月 |  [立即订购](https://www.dmit.io/aff.php?aff=13832&pid=250) |
| LARGE | 8核 | 16GB | 320GB | 50000GB | 10Gbps | $338.88/月 |  [立即订购](https://www.dmit.io/aff.php?aff=13832&pid=251) |
| GIANT | 12核 | 24GB | 640GB | 100000GB | 10Gbps | $619.99/月 |  [立即订购](https://www.dmit.io/aff.php?aff=13832&pid=252) |

### 洛杉矶 — LAX.AN5.T1 VOLUME（国际优化，EPYC 9005 大流量）

| 套餐 | CPU | 内存 | 硬盘 | 流量 | 带宽 | 价格 | 购买 |
|---|---|---|---|---|---|---|---|
| V2C2G | 2核 | 2GB | 40GB | 5000GB | 10Gbps | $14.90/月 |  [立即订购](https://www.dmit.io/aff.php?aff=13832&pid=169) |
| V2C4G | 2核 | 4GB | 80GB | 10000GB | 10Gbps | $23.90/月 |  [立即订购](https://www.dmit.io/aff.php?aff=13832&pid=170) |
| V4C4G | 4核 | 4GB | 120GB | 20000GB | 10Gbps | $36.90/月 |  [立即订购](https://www.dmit.io/aff.php?aff=13832&pid=171) |
| V4C8G | 4核 | 8GB | 160GB | 40000GB | 10Gbps | $52.90/月 |  [立即订购](https://www.dmit.io/aff.php?aff=13832&pid=180) |
| V8C16G | 8核 | 16GB | 240GB | 80000GB | 10Gbps | $119.90/月 |  [立即订购](https://www.dmit.io/aff.php?aff=13832&pid=172) |
| V12C24G | 12核 | 24GB | 320GB | 160000GB | 10Gbps | $199.90/月 |  [立即订购](https://www.dmit.io/aff.php?aff=13832&pid=173) |

### 洛杉矶 — LAX.AN4.T1 GENERAL（国际优化，EPYC 9004）

| 套餐 | CPU | 内存 | 硬盘 | 流量 | 带宽 | 价格 | 购买 |
|---|---|---|---|---|---|---|---|
| G2C4G | 2核 | 4GB | 80GB | 4000GB | 10Gbps | $16.90/月 |  [立即订购](https://www.dmit.io/aff.php?aff=13832&pid=234) |
| G4C8G | 4核 | 8GB | 160GB | 8000GB | 10Gbps | $36.90/月 |  [立即订购](https://www.dmit.io/aff.php?aff=13832&pid=235) |
| G8C16G | 8核 | 16GB | 320GB | 12000GB | 10Gbps | $79.90/月 |  [立即订购](https://www.dmit.io/aff.php?aff=13832&pid=236) |
| G12C24G | 12核 | 24GB | 480GB | 240000GB | 10Gbps | $119.90/月 |  [立即订购](https://www.dmit.io/aff.php?aff=13832&pid=174) |
| G16C32G | 16核 | 32GB | 640GB | 320000GB | 10Gbps | $199.90/月 |  [立即订购](https://www.dmit.io/aff.php?aff=13832&pid=175) |

### 洛杉矶 — LAX.AN4.T1（低配年付/月付入门系列）

| 套餐 | CPU | 内存 | 硬盘 | 流量 | 价格 | 购买 |
|---|---|---|---|---|---|---|
| WEE | 1核 | 1GB | 20GB | 1000GB | $36.90/年 |  [立即订购](https://www.dmit.io/aff.php?aff=13832&pid=71) |
| TINY | 1核 | 1GB | 20GB | 2000GB | $6.90/月 |  [立即订购](https://www.dmit.io/aff.php?aff=13832&pid=116) |
| STARTER | 2核 | 2GB | 40GB | 4000GB | $12.90/月 |  [立即订购](https://www.dmit.io/aff.php?aff=13832&pid=117) |
| MINI | 2核 | 4GB | 80GB | 8000GB | $21.90/月 |  [立即订购](https://www.dmit.io/aff.php?aff=13832&pid=118) |
| MICRO | 4核 | 4GB | 120GB | 16000GB | $32.90/月 |  [立即订购](https://www.dmit.io/aff.php?aff=13832&pid=119) |

### 香港 — HKG.AS3.Pro（三网 CN2 GIA，超低延迟）

| 套餐 | CPU | 内存 | 硬盘 | 月流量 | 带宽 | 价格 | 购买 |
|---|---|---|---|---|---|---|---|
| TINY | 1核 | 1GB | 20GB | 500GB | 1Gbps | $39.90/月 |  [立即订购](https://www.dmit.io/aff.php?aff=13832&pid=123) |
| STARTER | 1核 | 2GB | 40GB | 1000GB | 1Gbps | $79.90/月 |  [立即订购](https://www.dmit.io/aff.php?aff=13832&pid=124) |
| MINI | 2核 | 2GB | 60GB | 1500GB | 1Gbps | $119.90/月 |  [立即订购](https://www.dmit.io/aff.php?aff=13832&pid=125) |
| MICRO | 4核 | 4GB | 80GB | 2000GB | 1Gbps | $159.90/月 |  [立即订购](https://www.dmit.io/aff.php?aff=13832&pid=126) |
| MEDIUM | 4核 | 8GB | 160GB | 2500GB | 1Gbps | $179.90/月 |  [立即订购](https://www.dmit.io/aff.php?aff=13832&pid=127) |
| LARGE | 8核 | 16GB | 320GB | 3000GB | 1Gbps | $239.90/月 |  [立即订购](https://www.dmit.io/aff.php?aff=13832&pid=128) |
| GIANT | 8核 | 24GB | 640GB | 6000GB | 1Gbps | $499.90/月 |  [立即订购](https://www.dmit.io/aff.php?aff=13832&pid=129) |

> 香港机房到大陆延迟通常在 50ms 以内，适合对延迟敏感的业务。

香港 EB、T1 系列及东京全系价格可访问 👉 [DMIT 官方定价页](https://www.dmit.io/aff.php?aff=13832) 查看最新信息。

---

## 按场景选套餐：别买多，也别买少

选 VPS 最容易犯的错是"配置没想清楚就下单了"，最后要么资源浪费，要么不够用。几个典型场景：

**个人科学上网 / 搭梯子** — MALIBU 补货时直接入，$49.9 年付，1G 内存够跑，1TB 流量一般人根本用不完。没货的情况下选洛杉矶 LAX.AN4.Pro.TINY（$9.99/月），同样三网 CN2 GIA，按月付灵活一些。电信用户优先选 Pro 系列，移动用户用 EB 系列体验也很好。

**个人博客 / 轻量建站** — 洛杉矶 LAX.T1.TINY（$6.90/月）性价比最突出，走国际 Tier1 线路，建站速度完全够用，成本低。

**对大陆延迟极度敏感** — 香港 HKG.Pro.TINY，延迟 50ms 以内，代价是价格贵（$39.9/月起）。

**大流量中转 / CDN / 对象存储** — 洛杉矶 LAX.T1 VOLUME 系列，EPYC 9005 处理器，10Gbps 带宽，流量给的足，适合重度流量使用场景。

---

## 目前在手的优惠码

圣诞节活动期间发布的几个循环优惠码截至发文时状态如下（均为续费同样生效的循环折扣，用一次之后每次续费自动应用）：

- `2025-XMAS-LAX-PRO-EB-ANNUALLY-STARTER-AND-HIGHER-15OFF-RECURRING` — 适用 LAX Pro & EB 年付 STARTER 及以上，15% 循环折扣 + 10% 账户金返还
- `2025-XMAS-LAX-PRO-EB-10-OFF-RECURRING` — 适用 LAX Pro & EB 任意套餐，10% 循环折扣 + 5% 账户金返还
- `2025-XMAS-LAX-T1-ANNUALLY-EXCL-WEE-TINY-20OFF-RECURRING` — 适用 LAX T1 年付套餐（不含 WEE & TINY），20% 循环折扣 + 10% 账户金返还
- `2025-XMAS-LAX-T1-10-OFF-RECURRING` — 适用 LAX T1 所有套餐（不含 WEE），10% 循环折扣 + 5% 账户金返还

注意：MALIBU 是限量版特价套餐，通常不可叠加优惠码，直接以 $49.9 原价购买即可。优惠码具体是否有效，下单时在购物车 "Apply Promo Code" 输入验证即可确认。

---

## 最后说一句

DMIT 49.99 这个补货，本质上是个时间游戏。

不是"找到了就便宜"，而是"你恰好在的时候它有货"。如果你现在看到这篇文章，不妨先点进去看看库存状态，有货就别犹豫，DMIT 的退款政策宽松，试错成本不高。

没货也不用着急，订阅一下 DMIT 的 Telegram 频道，下次补货第一时间收到通知，是目前最省心的追货方式。

👉 [前往 DMIT 查看当前库存 — LAX.Pro.MALIBU $49.9/年](https://www.dmit.io/aff.php?aff=13832&pid=186)
