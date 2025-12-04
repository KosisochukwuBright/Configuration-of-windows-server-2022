## Windows Server 2022 – Clean Installation & Initial Network Configuration with Step-by-Step Guide and Screenshots.
## Below is the exact process I followed to deploy a fresh Windows Server 2022 instance in a lab environment (VMware Workstation / physical server) behind a pfSense firewall and successfully bring it online with internet access using a static IP configuration.

## Step 1. Power on Windows Server 2022
Start by powering on the system with the Windows Server 2022 installation media (which an ISO file mounted in a virtual machine or a bootable USB). This brings up the initial boot screen, where the setup begins loading. This step is essential to initiate the installation process. Tip: Ensure your hardware meets the minimum requirements (e.g., 64-bit processor, 1.4 GHz CPU, 512 MB RAM for Server Core, or 2 GB for Desktop Experience)
![](./img/01.Power_on_windows_server_2022.png)

## Step 2. Select language, time, and currency format
On the initial setup screen, you chose your preferred language (e.g., English), time zone, and currency format. This customizes the installation for your region and ensures proper date/time formatting and keyboard layout. It's a standard first step in Windows setups to avoid localization issues later. If you're in a non-English region, selecting the correct options here prevents mismatches in system displays.
![](./img/02.Select_language_time_and_currency_format.png)

## Step 3. Click on 'Install now'
After language selection, you clicked the "Install now" button to proceed to the main installation wizard. This confirms you're ready to install and loads the product key entry or edition selection screen. This step transitions from setup preparation to the actual installation.
![](./img/03.Click_on_install_now.png)

## Step 4. Select option 2 and click on 'Next'
This likely refers to selecting the Windows Server 2022 edition (e.g., Option 2 might be "Windows Server 2022 Standard (Desktop Experience)" or similar, depending on the list shown). You then clicked "Next" to continue. Choosing the right edition is crucial—Standard is common for general servers, while Datacenter supports more advanced features like unlimited virtualization. If no product key is entered here, it might prompt for one later.
![](./img/04.Select_option_2_click_on_next..png)

## Step 5. Select the terms and conditions and click on 'Next'
You reviewed and accepted the Microsoft license terms by checking the box and clicking "Next." This is a mandatory legal agreement step before proceeding. Skipping or not accepting would halt the installation. Always read the terms for any updates on usage rights. 
![](./img/05.Select_the_terms_and_conditions_and_click_on_next.png)

## 6. Select the second option and click on 'Next'
This probably means selecting the "Custom: Install Windows only (advanced)" option, which allows manual partitioning and a clean install (as opposed to an upgrade). It's the second option in the "Which type of installation do you want?" screen. This choice is ideal for fresh setups or when you need control over disk configuration.
![](./img/06.Select_the_second_option_and_click_on_next.png)

## 7. Select Drive 0 Partition 3
In the disk selection screen, you chose "Drive 0 Partition 3" as the target for installation. This assumes the drive was already partitioned (e.g., Partition 1 might be System Reserved, 2 Recovery, and 3 the main OS partition). Selecting this installs Windows files to that partition. Tip: If the drive was unallocated, you might have created partitions here first. Always back up data if partitions contain important files.
![](./img/07.Select_drive0_partitio3.png)

## 8. Now rebooting
After file copying and initial setup, the system rebooted automatically. This is part of the installation process, where Windows applies configurations and restarts to continue setup in the new environment. Multiple reboots are normal during installation to load drivers and finalize components.
![](./img/08.Now_rebooting.png)

## 09. Fill in your info to create an account
Post-reboot, during the Out-of-Box Experience (OOBE), you entered details like username, password, and security questions to create a local administrator account. This sets up the primary user for the server. In Server 2022, you can choose local or domain-joined accounts; here, it seems local. Strong passwords are critical for security.
![](./img/09.Fill_in_your_info_to_create_an_account.png)

## 10. Configuration complete, now in home page
The installation finished, and you arrived at the desktop (or Server Manager dashboard if Desktop Experience is installed). This indicates all core setup tasks are done, and the OS is ready for use. From here, you can start configuring roles like Active Directory or web servers.
![](./img/10.Configuration_complete_now_in_home_page.png)

## 11. Now trying to browse the internet but failed
You attempted to open a web browser (likely Edge) to access the internet, but it failed due to no network connection. This is common in fresh installs if network settings aren't configured, especially in environments without DHCP (automatic IP assignment). It highlights the need for manual network setup.
![](./img/11.Now_trying_to_browse_the_internet_but_failed.png)

## 12. Settings
You opened the Settings app (via Start menu or Win + I). This is the central hub for system configurations in Windows Server 2022, similar to consumer Windows but with server-focused options.
![](./img/12.Settings.png)

## 13. Network and internet
Within Settings, you navigated to the "Network & Internet" section. This area manages all connectivity options, including Ethernet, Wi-Fi, VPN, and proxy settings. It's the starting point for troubleshooting network issues.
![](./img/13.Network_and_internet.png)

## 14. Go to Ethernet
In Network & Internet, you selected the "Ethernet" tab or status. This shows the current Ethernet connection details, such as status (connected/disconnected) and allows access to advanced settings.
![](./img/14.Go_to_Ethernet.png)

## 15. Go to change adapter options
From the Ethernet page, you clicked "Change adapter options" (or right-clicked the network icon in the system tray and chose it). This opens the Network Connections window, listing all network adapters like Ethernet0.
![](./img/15.Go_to_change_adapter_options.png)

## 16. Ethernet0 currently on unidentifiable network
In Network Connections, your Ethernet0 adapter showed as "Unidentified network," meaning it detected a connection but couldn't identify or get an IP address (likely no DHCP server or mismatched settings). This prevents internet access and is often due to missing IP configuration
![](./img/16.Ethernet0_currently_on_unidentifiable_network.png)

## 17. Go to properties
You right-clicked the Ethernet0 adapter and selected "Properties." This opens a dialog for configuring the adapter's protocols, clients, and services.
![](./img/17.Go_to_properties.png)

## 18. Go to Internet Protocol Version 4 (TCP/IPv4)
In the Properties window, you highlighted "Internet Protocol Version 4 (TCP/IPv4)" and clicked "Properties" again. This is where you configure IP settings, as IPv4 is the standard for most networks.
![](./img/18.Go_to_internet_protocol_version4_TCP_IPv4.png)

## 19. Assigning IP addresses but using pfSense address as Subnet mask and preferred DNS server
In the IPv4 Properties, you switched from "Obtain an IP address automatically" to "Use the following IP address." You assigned a static IP (e.g., something in your local range), but the screenshot suggests a potential error: using your pfSense router's address (common for firewalls like pfSense) incorrectly as the subnet mask and/or DNS server. Typically:
IP address: A unique address in your subnet (e.g., 192.168.1.10).
Subnet mask: Should be something like 255.255.255.0 (not a pfSense IP).
Default gateway: Your pfSense IP (e.g., 192.168.1.1).
Preferred DNS: Could be pfSense if it forwards DNS, or public like 8.8.8.8.
This step is key for manual network setup in non-DHCP environments. If the subnet mask was misused, it might cause issues; correct it to match your network (e.g., /24 for 255.255.255.0).
![](./img/19.Assigning_IP_addresses_but_using_pfsense_address_as_Subnet_mask_and_preferred_DNS_server.png)

## 20. Now seeing network and browsing the internet
After applying the IP settings and closing dialogs, your network status updated to connected, and you successfully browsed the internet. This confirms the static IP configuration worked, allowing communication with your router (pfSense) and external sites. If it failed initially, double-check for typos in IP details or firewall rules on pfSense.
![](./img/20.Now_seeing_network_and_browsing_the_internet.png)

## Summary
This repository documents a complete, production-style deployment of Windows Server 2022 Standard (Desktop Experience) in a secured lab environment behind a pfSense firewall.





