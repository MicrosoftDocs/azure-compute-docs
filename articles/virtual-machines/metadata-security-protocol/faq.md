---
title: Frequently asked questions about MSP
description: Get answers to frequently asked questions about working with the Metadata Security Protocol (MSP) feature.
author: kaisulkin
ms.service: azure-virtual-machines
ms.topic: faq
ms.date: 08/10/2026
ms.author: kaisulkin
ms.reviewer: azmetadatadev
ai-usage: ai-assisted
# Customer intent: As a cloud administrator, I want to understand how to check and manage the Metadata Security Protocol (MSP) feature on my virtual machines, so that I can ensure the security and health of my VM deployments.
---

# Frequently asked questions about MSP

This article answers common questions from customers who work with the Metadata Security Protocol (MSP) feature. If you don't see a question that can help you, contact the support team.

## Usage

### How do I check if the feature is enabled?

You can check MSP enablement programmatically by using the [GET VM API](/rest/api/compute/virtual-machines/get) to retrieve the virtual machine (VM) model. The `proxyAgentSettings` properties report MSP configuration.

Additionally, the `GuestProxyAgent` instance view in the VM runtime status reports the state of MSP from its perspective in the VM. If MSP is disabled, the value is `"Disabled"`.

### How do I check component health?

The `GuestProxyAgent` instance view reports the status of the Guest Proxy Agent (GPA) and its dependencies. The overall status is `SUCCESS` when GPA is healthy. Each component's `status` value shows `RUNNING` when it's healthy.

| Component | Field | Expected value |
| --- | --- | --- |
| Overall GPA | `status` | `SUCCESS` |
| Key latch | `keyLatchStatus.status` | `RUNNING` |
| eBPF integration | `ebpfProgramStatus.status` | `RUNNING` |
| Proxy listener | `proxyListenerStatus.status` | `RUNNING` |

The VM model shows the control-plane configuration that you requested. The instance view and GPA `status.json` file show whether that configuration is active in the guest. Check both sources before you move from `Audit` to `Enforce` mode.

Here's a full example:

```json
{
  "version": "1.0.20",
  "status": "SUCCESS",
  "monitorStatus": {
    "status": "RUNNING",
    "message": "Monitor thread has not started yet."
  },
  "keyLatchStatus": {
    "status": "RUNNING",
    "message": "Found key details from local and ready to use. 122",
    "states": {
      "imdsRuleId": "/SUBSCRIPTIONS/<guid>/RESOURCEGROUPS/<rg_name>/PROVIDERS/MICROSOFT.COMPUTE/GALLERIES/GALLERYXX/INVMACCESSCONTROLPROFILES/...",
      "secureChannelState": "Wireserver Enforce - IMDS Enforce",
      "keyGuid": "e3882f98-da8d-4410-8394-06c23462781c",
      "WireserverRuleId": "/SUBSCRIPTIONS/<guid>/RESOURCEGROUPS/<rg_name>/PROVIDERS/MICROSOFT.COMPUTE/GALLERIES/GALLERYXX/INVMACCESSCONTROLPROFILES/..."
    }
  },
  "ebpfProgramStatus": {
    "status": "RUNNING",
    "message": "Started Redirector with eBPF maps - 143"
  },
  "proxyListenerStatus": {
    "status": "RUNNING",
    "message": "Started proxy listener 127.0.0.1:3080, ready to accept request - 27"
  },
  "telemetryLoggerStatus": {
    "status": "RUNNING",
    "message": "Telemetry event logger thread started."
  },
  "proxyConnectionsCount": 590
}
```

### Do WireServer and Azure Instance Metadata Service support HTTP proxies?

Don't route MSP metadata traffic through a proxy. WireServer traffic to `168.63.129.16` must remain direct over TCP ports 80 and 32526. Configure HTTP, HTTPS, system, service, and transparent proxies to bypass WireServer. Also bypass Azure Instance Metadata Service at `169.254.169.254` so that local metadata requests remain direct.

Allowing either address through a proxy isn't the same as bypassing the proxy. For more information, see [Network and proxy requirements](./overview.md#network-and-proxy-requirements).

### How do I configure proxy bypass for an Azure VM?

Add `168.63.129.16` and `169.254.169.254` to every applicable proxy bypass or no-proxy configuration. Check machine and system settings, WinHTTP on Windows, environment variables, service-specific settings, and transparent interception. Validate the bypass from the same service context used by the Azure VM Guest Agent and GPA. For diagnostic commands, see [WireServer traffic is being sent through a proxy](./troubleshoot-guide.md#wireserver-traffic-goes-through-a-proxy).

### Why can a VM report status but fail extension or backup operations?

Status reporting doesn't prove that the Azure VM Guest Agent can receive and process new platform instructions. If the WireServer forward path is blocked or intercepted by a proxy, the VM might continue to report some status while extension, backup, restore-point, Guest Agent update, or GPA deployment operations fail. Test direct WireServer HTTP connectivity and inspect proxy logs before you retry the operation.

### Can Azure repair the VM by deploying an extension if WireServer communication is broken?

Not reliably. Extension deployment and Guest Agent self-update depend on the same instruction path that might be unavailable. Restore direct WireServer connectivity through existing RDP, SSH, or Azure Serial Console access first. Contact Azure Support if no in-guest or out-of-band access path is available.

### What is the difference between the Azure VM Guest Agent and GPA?

The Azure VM Guest Agent receives platform instructions, runs VM extensions, and reports VM status. GPA protects requests to WireServer and Azure Instance Metadata Service when MSP is enabled. They're separate components, but GPA installation, updates, and recovery depend on a healthy Guest Agent instruction path.

### Can I provision a new Linux VM with MSP enabled without including the GPA in my image?

No. Linux provisioning doesn't have a step where the platform can install other software before the customer receives the VM. Also, most Linux customers don't want this model. It's more in line with the Windows philosophy.

For security reasons, MSP doesn't allow you to successfully provision a VM if you didn't establish a secure connection. The GPA is responsible for establishing the secure connection, so it needs to already be present.

If you don't want to use an image with the GPA included, you must create the VM first and then enable MSP afterward. During the preview, we monitor usage patterns and evaluate potential ways to support the scenario, by allowing the GPA to be installed as a VM extension rather than directly included.

## Features

### Is ARM64 supported?

Mariner 2.0, Azure Linux 3.0, and Ubuntu 20.04 or later support ARM64. Windows support is x64 only. For the current operating-system matrix, see [Compatibility](./overview.md#compatibility).

## Design

### How is the latched key created, and how does it bind to the VM?

An Azure host generates the latched key and stores it as platform data. The key is unique to each VM. You can use it only on that VM's private connection to WireServer and Azure Instance Metadata Service.

### How is the allow list (policy) provisioned?

The allow list is defined as part of the VM model. The [MSP feature configuration](configuration.md) article explains how to create an allow list.

The Guest Proxy Agent retrieves this policy periodically from WireServer, like any other VM metadata. The allow list allows users to centrally manage the policy in the same way that they would manage other VM settings. It also prevents users within the VM from tampering with it.

### Where is the allow list enforced (GPA or WireServer)?

Both components play a role in enforcement. MSP uses a shared responsibility model:

- WireServer and Instance Metadata Service are responsible for ensuring that only the trusted delegate (the GPA), and clients that the trusted delegate endorses, can access the VM's metadata and secrets.
  
  Metadata services can't, and shouldn't, perform VM introspection. They alone can't determine which software within a VM made a request.

- The trusted delegate (the GPA) is responsible for determining the identity of clients and endorsing requests.
  
  The GPA can rely on the OS kernel to authoritatively identify which process within the VM made a request.

The most important element is that MSP is a *default-closed* model, whereas other security measures (like in guest firewall rules) are *default-open*. If the GPA is down or otherwise bypassed, WireServer rejects any requests because the latched key doesn't endorse them.

### Why is this feature opt-in and not required or automatically enabled?

Nearly every infrastructure as a service (IaaS) VM or virtual machine scale set in Azure uses Instance Metadata Service. The diversity of workloads requires flexibility. Although the design of MSP abstracts away most breaking changes, if a workload is ultimately dependent on a less secure configuration, enforcing stronger security breaks the workload.

### Why does MSP require a new agent instead of using an Azure Guest Agent update?

The GPA has different responsibilities than the Azure Guest Agent. The GPA also has higher performance requirements.
