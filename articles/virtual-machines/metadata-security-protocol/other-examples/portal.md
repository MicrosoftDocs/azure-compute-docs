---
title: Configure MSP via the portal
description: View examples of configuring Metadata Security Protocol (MSP) for a new or existing virtual machine via the Azure portal.
author: kaisulkin
ms.service: azure-virtual-machines
ms.topic: how-to
ms.date: 08/10/2026
ms.author: kaisulkin
ms.reviewer: azmetadatadev
ai-usage: ai-assisted
# Customer intent: As an IT administrator, I want to configure Metadata Security Protocol for virtual machines via the portal, so that I can enhance the security and compliance of my deployments.
---

# Configure MSP via the portal

Azure portal has preview support for configuring some aspects of Metadata Security Protocol (MSP).

> [!NOTE]
> Currently, the portal is available only for subscriptions registered with the `Microsoft.Compute/ProxyAgentPreview` Azure Feature Exposure Control (AFEC) flag.

> [!IMPORTANT]
> Before you enable MSP, confirm that the Azure VM Guest Agent is healthy and that WireServer traffic bypasses all proxies. The VM requires direct access to `168.63.129.16` over TCP ports 80 and 32526. For more information, see [Network and proxy requirements](../overview.md#network-and-proxy-requirements).

## Deploy a VM with MSP

On the **Create a virtual machine** pane, make selections in the **Metadata Security Protocol** area.

![Screenshot that shows selections for deploying a new virtual machine with Metadata Security Protocol.](../images/portal-greenfield.png)

> [!NOTE]
> The portal currently supports only [inline/basic](../configuration.md#inline-configuration) configuration.

## Enable MSP on an existing VM

Go to your virtual machine, and then go to **Settings** > **Configuration**. Make your selections in the **Metadata Security Protocol** area.

![Screenshot that shows selections for enabling Metadata Security Protocol on an existing virtual machine.](../images/portal-brownfield.png)

## Validate the configuration

Start with both endpoints in `Audit` mode. After you save the configuration:

1. Follow [Validate MSP health and rules](../brownfield.md#validate-msp-health-and-rules) to verify GPA component health and the applied endpoint modes.
1. Review GPA audit logs for unexpected requests.
1. Run a benign VM extension operation. If the workload uses Azure Backup or restore points, validate those operations before you move to `Enforce` mode.

For scale sets or large VM fleets, update a small batch first. Expand the rollout only after Guest Agent and GPA health and representative workload operations succeed.
