---
title: Deploy a VM or virtual machine scale set with MSP
description: Learn about deploying a virtual machine or a virtual machine scale set with Metadata Security Protocol (MSP).
author: kaisulkin
ms.service: azure-virtual-machines
ms.topic: how-to
ms.date: 08/10/2026
ms.author: kaisulkin
ms.reviewer: azmetadatadev
ai-usage: ai-assisted
# Customer intent: "As a cloud administrator, I want to deploy Virtual Machines with the Metadata Security Protocol enabled, so that I can enhance security during the provisioning process."
---

# Deploy a VM or virtual machine scale set with MSP

This article explains how to enable the Metadata Security Protocol (MSP) feature while provisioning a new virtual machine (VM) or virtual machine scale set.

## Prerequisites

- Confirm that MSP is available for your subscription and region. For more information, see [Availability and registration](./overview.md#availability-and-registration).
- Ensure that your image of choice is [compatible](./overview.md#compatibility).
- Confirm that the VM network permits direct, no-proxy access to WireServer at `168.63.129.16` over TCP ports 80 and 32526. For more information, see [Network and proxy requirements](./overview.md#network-and-proxy-requirements).
- Configure custom images to bypass HTTP, HTTPS, system, service, and transparent proxies for `168.63.129.16` and `169.254.169.254` before first boot.
- Familiarize yourself with the [basic configuration](./configuration.md#msp-feature-configuration) options.

## Choose a Linux deployment flow

For Windows VMs, enabling MSP during provisioning automatically installs the `Microsoft.CPlat.ProxyAgent.ProxyAgentWindows` extension.

For Linux VMs, use an image with cloud-init version 24.3 or later, and then use the flow that matches the image:

- If the image contains GPA, enable MSP during initial provisioning.
- If the image doesn't contain GPA, use API version `2025-04-01` or later and set `proxyAgentSettings.addProxyAgentExtension` to `true`. The platform installs the `Microsoft.CPlat.ProxyAgent.ProxyAgentLinux` extension during initial provisioning.

If you can't use API version `2025-04-01` or later, provision the VM first, install the GPA extension, and then follow [Enable MSP on an existing VM or virtual machine scale set](./brownfield.md).

## Deploy a VM with MSP

### Use an ARM template

To deploy a VM with MSP via an Azure Resource Manager template (ARM template), update `proxyAgentSettings` and use API version `2024-03-01` or later. To install GPA implicitly during Linux provisioning, use API version `2025-04-01` or later. See the [ARM template examples](./other-examples/arm-templates.md).

### Use the REST API

To use the REST API, deploy a VM as you normally would, but with the MSP configuration also applied. Here's an example that references a linked [advanced configuration](./advanced-configuration.md):

```http
https://management.azure.com/subscriptions/{subscription-id}/resourceGroups/{resource-group-name}/providers/Microsoft.Compute/virtualMachines/{virtualMachine-Name}?api-version=2024-03-01

{
  "name": "GPAWinVM",
  "location": "centraluseuap",
  "properties": {
    ...
    ...
    "securityProfile": {
      "proxyAgentSettings": {
        "enabled": true,
        "keyIncarnationId": 0,
        "wireServer": {
          "inVMAccessControlProfileReferenceId": "/subscriptions/{SubscriptionId}/resourceGroups/{ResourceGroupName}/providers/Microsoft.Compute/galleries/{galleryName}/inVMAccessControlProfiles/{wireServerProfileName}/versions/{version}"
        },
        "imds": {
          "inVMAccessControlProfileReferenceId": "/subscriptions/{SubscriptionId}/resourceGroups/{ResourceGroupName}/providers/Microsoft.Compute/galleries/{galleryName}/inVMAccessControlProfiles/{imdsProfileName}/versions/{version}"
        }
      }
    },
  }
}
```

### Validate MSP health and VM operations

After you deploy the VM, follow [Validate MSP health and rules](./brownfield.md#validate-msp-health-and-rules). Confirm that the Azure VM Guest Agent and GPA are healthy, verify the intended endpoint modes or linked rules, and run a benign VM extension operation. If the workload uses Azure Backup or restore points, validate those operations before you move to `Enforce` mode.

## Deploy a virtual machine scale set with MSP

By using the same steps for a virtual machine scale set, you apply MSP to every VM within that scale set. Start with a small batch of instances. Validate Guest Agent and GPA health, representative extension operations, and workload-specific backup or restore-point operations before you expand the rollout.
