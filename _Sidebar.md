**[Home](Home)**

**[Using](Using)**
* [1. Adding it to a project](Using#1-adding-it-to-a-project)
* [2. Serial port](Using#2-serial-port)
* [3. HID](Using#3-hid)
* [4. USB Ethernet, raw frames](Using#4-usb-ethernet-raw-frames)
* [5. TCP/IP on the device](Using#5-tcpip-on-the-device)
* [6. Configuration](Using#6-configuration)
* [7. Interrupt context](Using#7-interrupt-context)
* [8. Choosing the core for USB interrupts](Using#8-choosing-the-core-for-usb-interrupts)
* [9. Rebooting](Using#9-rebooting)
* [10. Starting up without timing assumptions](Using#10-starting-up-without-timing-assumptions)
* [11. Console over the network](Using#11-console-over-the-network)
* [12. SSH client](Using#12-ssh-client)
* [13. SSH console server](Using#13-ssh-console-server)
* [14. Mass storage](Using#14-mass-storage)

**[Host Windows](Host-Windows)**
* [1. Internet Connection Sharing](Host-Windows#1-internet-connection-sharing)
* [2. Bridging](Host-Windows#2-bridging)
* [3. Two things that look like faults and are not](Host-Windows#3-two-things-that-look-like-faults-and-are-not)
* [4. Making the host survive a reboot](Host-Windows#4-making-the-host-survive-a-reboot)
* [5. Recovering the machine](Host-Windows#5-recovering-the-machine)
* [6. The device's name in Device Manager, and why there is no INF file](Host-Windows#6-the-devices-name-in-device-manager-and-why-there-is-no-inf-file)

**[Design](Design)**
* [Goals](Design#goals)
* [Layers](Design#layers)
* [Start-up](Design#start-up)
* [Interrupt handler](Design#interrupt-handler)
* [Endpoint 0](Design#endpoint-0)
* [Endpoints 1 to 15](Design#endpoints-1-to-15)
* [Thread context and the second core](Design#thread-context-and-the-second-core)
* [CDC/ACM](Design#cdcacm)
* [HID](Design#hid)
* [CDC/NCM](Design#cdcncm)
* [CDC/NCM with lib_pico_ipv4](Design#cdcncm-with-lib_pico_ipv4)
* [CDC/NCM as a DHCP client](Design#cdcncm-as-a-dhcp-client)
* [A server on the device](Design#a-server-on-the-device)
* [Mass storage](Design#mass-storage)
* [Microsoft OS descriptors](Design#microsoft-os-descriptors)
* [What is deliberately not here](Design#what-is-deliberately-not-here)
* [Adding a class](Design#adding-a-class)

**[Timing](Timing)**
* [1. One full-speed frame](Timing#1-one-full-speed-frame)
* [2. CDC/NCM and the stack worker](Timing#2-cdcncm-and-the-stack-worker)
* [3. Mass storage and its worker](Timing#3-mass-storage-and-its-worker)
