# Windows-11-Wireless-Connectivity-Failure-After-Power-Loss
Following a power outage and subsequent reboot of both the local gateway and the Windows 11 PC, the PC was unable to access the internet. While other network devices (e.g., smart TV, mobile phones) successfully re-established internet connectivity, the PC showed "No Internet, secured" despite being connected to the primary wireless network.


Environment
Host OS: Windows 11

Primary SSID: black FBI van

Alternative SSID: home IOT devices (Segmented network)

Troubleshooting Steps & Diagnostics
Isolate the Scope: Verified that other local devices on the same network had stable internet access, isolating the issue to the Windows 11 host.

Layer 3 Connectivity Test: Opened Command Prompt and attempted to ping a public DNS server:
ping 8.8.8.8
Result: Ping failed (100% packet loss), confirming a complete lack of internet connectivity.

System Reboot: Restarted the PC to clear temporary system states.

Result: Issue persisted.

Alternative SSID Test: Attempted to connect to the segmented home IOT devices network to rule out a primary SSID configuration block.

Result: Issue persisted.

Forget Wireless Profiles: Removed both network profiles (black FBI van and home IOT devices) from the Windows known networks list and re-established connections.

Result: Connection established, but still "No Internet."

Resolution
The issue was ultimately resolved by performing a full network stack reset on the Windows 11 host:

Opened Settings (Win + I).

Navigated to Network & internet > Advanced network settings > Network reset.

Clicked Reset now and confirmed the prompt to reboot the device.

After the system restarted and reinstalled the network adapters to their default configurations, reconnected to the primary SSID black FBI van.

Result: Internet connectivity was successfully restored.
