# Wi-Fi Security Testing & Defense

This module is for securing networks you own or are explicitly authorized to assess. Never attempt to access a neighbor's, college's, office's or public Wi-Fi without written permission.

## 1. Wireless foundations
- 802.11 basics, 2.4/5/6 GHz bands, channels, channel width and interference.
- Access points, clients, SSIDs, BSSIDs, roaming and guest networks.
- WPA2-Personal, WPA3-Personal, WPA2/WPA3-Enterprise, 802.1X and RADIUS.
- Authentication vs encryption; why hidden SSIDs and MAC filtering are not meaningful security controls.

## 2. Defensive configuration checklist
- Prefer WPA3 where supported; otherwise WPA2-AES/CCMP. Disable WEP, WPA/TKIP and obsolete modes.
- Use a long, unique passphrase; change default router/admin credentials.
- Update router/AP firmware; disable WPS and remote administration unless there is a documented need.
- Separate guest, IoT and work devices with guest networks/VLANs and firewall rules.
- Use 802.1X/RADIUS for managed enterprise networks; certificate-based EAP methods where practical.
- Enable management-frame protection (802.11w/PMF) where compatible.
- Review connected clients, DHCP leases and AP logs; remove unknown devices and rotate credentials after staff/contractor changes.
- Back up configuration and document SSID, AP inventory, owners and change history.

## 3. Authorized assessment workflow
1. Obtain written scope: SSIDs/BSSIDs, buildings, dates, test devices, permitted methods and emergency contact.
2. Inventory AP models, firmware, encryption mode, guest isolation and management exposure.
3. Observe channel utilization and signal coverage using passive tools in the approved area.
4. Review configuration against the checklist; test guest/client isolation using test devices you control.
5. Record evidence without collecting other people's traffic or credentials.
6. Rate findings by impact and likelihood; provide exact remediation and retest.

## 4. Tools to learn safely
- Wireshark: inspect your own lab captures and understand 802.11 frame metadata.
- Kismet: wireless discovery/monitoring in a controlled lab; understand local laws and consent.
- Router/AP vendor controller: configuration review, client inventory and event logs.
- Ekahau-style site survey concepts: coverage, interference and channel planning.

Do not use deauthentication, credential capture, rogue access points, password cracking or interception against real networks. If such concepts are covered academically, use only isolated training equipment and platform-provided exercises.

## 5. Portfolio labs
- Harden a home/lab router and submit before/after configuration checklist.
- Design a guest + IoT network segmentation diagram.
- Produce a wireless site survey report using your own AP and test client.
- Create an incident runbook for an unknown access point or suspected Wi-Fi credential leak.

## Interview questions
Explain WPA2 vs WPA3, WPS risk, guest isolation, 802.1X/RADIUS, PMF, channel overlap, rogue AP response and how you would safely scope a wireless assessment.
