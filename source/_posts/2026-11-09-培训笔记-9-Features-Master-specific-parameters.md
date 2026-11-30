---
title: 培训笔记-9-Features-External master specific parameters
date: 2026-11-09 10:27:51
categories:
- ARM
- CoreLink-NIC
tags:
- TBD 
---

# External Master specific parameters - NIC ASIB配置参数

> Master specific parameters 是针对外部 Master 配置的参数，对应 NIC-400 的 ASIB（AMBA Slave Interface Block）接口

- Protocol – AXI4, AXI3, AHB-Lite Mirrored Master or AHB-Lite Slave
- Data Width – 32, 64, 128 or 256 bits
- Clock domain
- Address Width – 32 to 64 bits
- External master Read issuing capability / ASIB Read  acceptance capability  – 1 to 127 transactions
- Externla master Write issuing capability / Write Write acceptance capability  – 1 to 32 transactions
- TrustZone (security) – Secure/Non-secure/Per-access Secure
- ID width – 0 to 16 bits
- QoS Priority Type
  - Fixed – Specify a value (0 – 15)
  - Programmable – Specify a reset default value (0–15), which can be updated through GPV registers at runtime
  - From Master (Master supplies 4-bit priority value on AWQOS and ARQOS)
- USER Signals – 0 to 256 bits





# Note说明

## 关于Security

Security?这里表示的是对事务进行安全权限检查，还是修改事务本身的安全属性？

参考hexo博客：培训笔记-10-Features-External slave specific parameters

## 关于QoS priority

这里应该是定义QoS属性？

参考hexo博客：培训笔记-10-Features-External slave specific parameters
