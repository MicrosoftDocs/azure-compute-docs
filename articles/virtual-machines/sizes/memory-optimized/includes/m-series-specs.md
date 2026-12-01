---
title: M series specs include
description: Include file containing specifications of M-series VM sizes.
author: mattmcinnes
ms.topic: include
ms.service: azure-virtual-machines
ms.subservice: sizes
ms.date: 04/08/2025
ms.author: mattmcinnes
ms.reviewer: mattmcinnes
ms.custom: include file
# Customer intent: "As a cloud architect, I want to access detailed specifications for M-series virtual machines, so that I can select the appropriate resource sizes for high-performance workloads."
---
| Part | Quantity <br><sup>Count Units | Specs <br><sup>SKU ID, Performance Units, etc.  |
|---|---|---|
| Processor      | 8 - 128 vCPUs       | Intel Xeon E7-8890 v3 (Haswell) [x86-64] <br>Intel Xeon Platinum 8280M (Cascade Lake) [x86-64] and Intel Xeon 4th Gen Scalable (Sapphire Rapids) [x86-64]                  |
| Memory         | 218.75 - 3892 GiB          |                      |
| Local Storage  | 1 Disk           | 256 - 14336 GiB <br>10000 - 250000 IOPS (RR) <br>100 - 1600 MBps (RR)                   |
| Remote Storage | 8 - 64 Disks    | 5000/125 - 80000/2000 IOPS <br>5000/125 - 80000/2000 MBps |
| Network        | 4 - 8 NICs          | 2000 - 32000 Mbps              |
| Accelerators   | None              |                       |
