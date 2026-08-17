# Windows-11-Wireless-Connectivity-Failure-After-Power-Loss

Following a power outage and subsequent reboot of both the local gateway and the Windows 11 PC, the PC was unable to access the internet. While other network devices (e.g., smart TV, mobile phones) successfully re-established internet connectivity, the PC showed "No Internet, secured" despite being connected to the primary wireless network.

## Environment

**Host OS:** Windows 11
**Primary SSID:** `<PRIMARY_SSID>`
**Alternative SSID:** `<SEGMENTED_IOT_SSID>` (isolated IoT network)

## Troubleshooting Steps & Diagnostics

### Isolate the Scope

Verified that other local devices on the same network had stable internet access, isolating the issue to the Windows 11 host.

### Layer 3 Connectivity Test

Opened Command Prompt and attempted to ping a public DNS server:

```text
ping 8.8.8.8
```

**Result:** Ping failed (100% packet loss), providing additional evidence of a Layer 3 connectivity issue and ruling out DNS resolution as the sole cause.

### System Reboot

Restarted the PC to clear temporary system states.

**Result:** Issue persisted.

### Alternative SSID Test

Attempted to connect to the `<SEGMENTED_IOT_SSID>` network to rule out a primary SSID configuration block.

**Result:** Issue persisted.

### Forget Wireless Profiles

Removed both network profiles (`<PRIMARY_SSID>` and `<SEGMENTED_IOT_SSID>`) from the Windows known networks list and re-established connections.

**Result:** Connection established, but still "No Internet."

## Resolution

The issue was ultimately resolved by performing a full network stack reset on the Windows 11 host:

1. Opened **Settings** (`Win + I`).
2. Navigated to **Network & internet > Advanced network settings > Network reset**.
3. Clicked **Reset now** and confirmed the prompt to reboot the device.
4. After the system restarted and reinstalled the network adapters to their default configurations, reconnected to the primary SSID `<PRIMARY_SSID>`.

**Result:** Internet connectivity was successfully restored.

