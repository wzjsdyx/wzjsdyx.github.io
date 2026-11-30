---
title: 培训笔记-10-Features-External slave specific parameters
date: 2026-11-09 10:28:51
categories:
- ARM
- CoreLink-NIC
tags:
- TBD
---

# External Slave specific parameters - NIC AMIB配置参数

- Protocol – AXI4, AXI3,  AHB-Lite Master, AHB-Lite Mirrored Slave, APB4, APB3
- Data Width – 32, 64, 128 or 256 bits
- Clock domain
- Address Width – 32 to 64 bits
- External slave Read acceptance capability / AMIB Read issuing  capability – 1 to 127 transactions, or 0 (no AMIB-imposed limit).
- External slave Write acceptance capability / AMIB Write issuing  capability– 1 to 32 transactions
- TrustZone (security) – Secure/Non-secure/Boot-secure
- Multi-region Support – Enables 4-bit AWREGION and ARREGION output signals to identify up to 16 logical regions within a single physical AXI Slave interface.
- Output Transaction QoS Value
- USER Signals – 0 to 256 bits



# Note说明

## 1、AMIB Read issuing  capability的unlimited说明？

### 1.TRM说明

即将 Read Issuing Capability 配置为 `0`，取消 AMIB 自身对读事务发出数量的限制。

| 配置值         | 含义                                       |
| -------------- | ------------------------------------------ |
| 1              | 最多允许 1 笔 Outstanding Read Transaction |
| 127            | 最多允许 127 笔                            |
| 0（Unlimited） | AMIB 不主动限制 Outstanding 数量           |

### 2. 举例理解

假设三个 Master 的 ASIB Read Acceptance Capability 均配置为 64。

![image-20261130201544332](D:\blog\wzjsdyx.github.io\source\_posts\2026-11-09-培训笔记-10-Features-Slave-specific-parameters\image-20261130201544332.png)

{% asset_img image-20261130201544332.png %}

| AMIB 配置                | AMIB 侧理论 Outstanding 上限 |
| ------------------------ | ---------------------------- |
| Issuing = 32             | 32                           |
| Issuing = 127            | 127                          |
| Issuing = 0（Unlimited） | 64 × 3 = 192                 |

因此，Unlimited 模式下，Outstanding 能力主要由上游节点的事务能力及下游 Slave 的接收能力决定。



<font color=blue>AMIB Read Issuing Capability 本质上是一个outstanding transaction的流量限制参数，用于限制 AMIB 向下游 Slave 发出的、尚未完成的 Read Transaction 数量。</font>



### **3. Unlimited 的配置限制**

TRM 明确规定，只有 AMIB 不包含以下功能时，才能将 Read Issuing Capability 配置为 0：

- Data Width Upsizing
- Data Width Downsizing
- AXI3 / AXI4 Protocol Conversion

<font color=red>另外，Write Issuing Capability 不支持 Unlimited，配置范围仍然是 1～32。</font>



### 4.issuing Unlimited vs issuing limit 

#### 主要区别

<font color=blue>针对 NIC-400 AMIB，Issuing Unlimited 和 Issuing Limit 的核心区别，是 AMIB 是否主动限制向下游 Slave 发出的 Outstanding Transaction 数量。</font>

Unlimited 并不意味着 Slave 可以接收无限笔事务，而是 AMIB 不再额外施加 Read Issuing 数量限制



#### 优缺点

| 对比项           | Issuing Unlimited                                          | Issuing Limit                                                |
| ---------------- | ---------------------------------------------------------- | ------------------------------------------------------------ |
| Outstanding 限制 | AMIB 不主动限制                                            | AMIB 主动限制                                                |
| 总线吞吐率       | 更容易充分利用下游能力                                     | Limit 过小可能降低吞吐率                                     |
| 下游请求积压     | 可能较多                                                   | 可以限制                                                     |
| QoS 仲裁效果     | <font color=blue>低优先级事务可能提前大量进入 Slave</font> | <font color=blue>有利于将待处理事务保留在上游参与仲裁</font> |
| 实时性           | 访问延迟可能更难控制                                       | 有利于控制访问延迟                                           |
| 硬件开销         | 可能省去本地 Issuing 限制逻辑                              | 需要数量限制及相关控制逻辑                                   |
| 适用目标         | 高吞吐率                                                   | 流量控制、实时性、QoS                                        |

#### 使用场景-TBD





## 关于acceptance能力，在硬件上是如何实现的？需要花费什么硬件代价-TBD

TBD





## 关于issuing能力，在硬件上是如何实现的？需要花费什么硬件代价

TBD



## 关于Multi-region support-Done

- **Multi-region**：NIC-400 的硬件配置选项，表示下游 Slave 支持多个逻辑地址区域。
- **AWREGION / ARREGION**：用于传递具体 Region 编号的 AXI Sideband 信号。

<font color=blue>Multi-region Support 的作用是：允许一个物理 AXI Slave 接口对应多个逻辑地址区域，通过 AWREGION、ARREGION 告知下游 Slave 当前事务访问的是哪个区域</font>

### 1. 举例说明

假设一个 AMIB 连接到一个 Memory Controller，该 Controller 内部包含 SRAM0、SRAM1 和控制寄存器。

假设地址空间分布比较复杂，而且同一个逻辑区域存在多个不连续的地址窗口

| 地址范围（假设）         | 目标     | REGION |
| ------------------------ | -------- | ------ |
| 0x2000_0000～0x2000_FFFF | SRAM0    | 0      |
| 0x3000_0000～0x3000_FFFF | SRAM0    | 0      |
| 0x4008_0000～0x4008_FFFF | SRAM1    | 1      |
| 0x5002_0000～0x5002_FFFF | Register | 2      |

此时 REGION 的价值就比较明显了：

- NIC-400 可以集中完成复杂的系统地址译码。

- Slave 不需要了解整个 SoC 的全局地址映射，只需要识别 REGION 和区域内的地址偏移。

- 当 SoC 地址映射发生变化时，可能只需要修改 NIC-400 配置，而不需要修改 Slave RTL，有利于 IP 复用。

  

### **2. 为什么需要 REGION？Slave 自己进行地址译码不行吗？**

当然可以。这也是 Multi-region 属于可选功能的原因。

| 对比项            | 不使用 Multi-region    | 使用 Multi-region       |
| ----------------- | ---------------------- | ----------------------- |
| 物理 AXI 接口数量 | 1                      | 1                       |
| 区域识别方式      | Slave 根据 AxADDR 译码 | Slave 可以利用 AxREGION |
| 区域译码位置      | Slave 内部             | 可由 NIC-400 提前完成   |
| AxREGION 信号     | 不使用                 | 4 bit                   |

<font color=blue>其潜在好处是简化下游 Slave 的地址译码逻辑，减少重复译码。</font>

### 3. NIC-400 的 REGION 值从哪里来？

根据 NIC-400 TRM §2.2.2，支持两种来源：

- **Address Decode**：NIC-400 通过更细粒度的地址译码生成 Region 值。
- **From Master**：使用上游 Master 提供的 Region 值。

当 AMIB 配置为 Multi-region Slave 时，输出相应的 Region 信号。



## Output Transaction QoS Value

<font color=blue>内部 QoS 解决本级资源竞争，Output QoS 解决跨模块、跨层级的优先级传递</font>

<font color=blue>Output Transaction QoS Value 的主要作用是将事务的 QoS 优先级信息传递给下游，使下游设备能够继续进行基于 QoS 的调度</font>

### NIC中QoS的处理流程

![image-20261130214209770](D:\blog\wzjsdyx.github.io\source\_posts\2026-11-09-培训笔记-10-Features-Slave-specific-parameters\image-20261130214209770.png)

{% asset_img image-20261130214209770.png %}

根据 NIC-400 TRM §2.3.6 Arbitration：

- 在 ASIB 入口为每笔 Transaction 分配 QoS Value，支持 Static、Programmable、From Master 三种方式。
- Transaction 经过内部各级 Switch 时，使用该 QoS Value 参与仲裁。
- 不同 QoS：数值越大，优先级越高。
- 相同 QoS：采用 LRU 仲裁算法

<font color=blue> NIC-400 支持 Transaction 级别的优先级仲裁，主要体现在 AW、AR 请求的仲裁上.但需要注意，NIC-400 不支持 Write Data Interleaving，高优先级写事务不能随意抢占正在传输的低优先级 Write Burst。</font>

### 为什么 AMIB 还需要输出 QoS

场景一：多级 Interconnect

![image-20261130214705407](D:\blog\wzjsdyx.github.io\source\_posts\2026-11-09-培训笔记-10-Features-Slave-specific-parameters\image-20261130214705407.png)

{% asset_img image-20261130214705407.png %}

CPU 的事务虽然已经在 NIC-400 A 中完成仲裁，但是进入 NIC-400 B 后，还需要和 DMA 的事务竞争。

如果不传递 QoS，第二级 Interconnect 就无法获知原始的事务优先级。



场景二：Slave 内部存在多个 Outstanding Transaction

![image-20261130214748972](D:\blog\wzjsdyx.github.io\source\_posts\2026-11-09-培训笔记-10-Features-Slave-specific-parameters\image-20261130214748972.png)

{% asset_img image-20261130214748972.png %}

虽然 T0、T1 比 T2 更早通过 NIC-400，但 DDR Controller 可以根据 QoS 优先处理 T2，从而降低 CPU 的访问延迟。

总线仲裁完成，不代表 Slave 内部的资源调度已经完成。





## security说明--done



Security?这里表示的是对事务进行安全权限检查，还是修改事务本身的安全属性？

AMIB 的 Security配置是对事务进行**安全权限检查（Security Check）**，而不是修改事务本身的安全属性

### **1. Boot Secure 复位后的行为**

| 输入事务                    | AMIB 处理行为         |
| --------------------------- | --------------------- |
| AxPROT[1] = 0（Secure）     | 允许通过              |
| AxPROT[1] = 1（Non-secure） | 拒绝访问，返回 DECERR |

<font color=blue>软件通过 GPV 将 AMIB 配置为 Non-secure 后，两种事务均允许通过。</font>

### **2. ASIB 和 AMIB 安全配置的本质区别**

![image-20261130212412694](D:\blog\wzjsdyx.github.io\source\_posts\2026-11-09-培训笔记-10-Features-Slave-specific-parameters\image-20261130212412694.png)

| 对比项          | ASIB                    | AMIB                   |
| --------------- | ----------------------- | ---------------------- |
| 安全功能        | Security Assignment     | Security Check         |
| 主要作用        | 确定事务的安全属性      | 判断事务是否允许通过   |
| Secure 配置     | 将事务标记为 Secure     | 仅允许 Secure 事务通过 |
| Non-secure 配置 | 将事务标记为 Non-secure | 允许两种事务通过       |
| 动态配置选项    | Per-access              | Boot Secure            |
