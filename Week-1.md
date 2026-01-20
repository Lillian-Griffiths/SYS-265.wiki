

In this week's lab, I configured my initial VM environment for the semester. It includes AD01 (a windows machine without a gui), FW01 (Rocky linux running PFsense), WKS01 (Windows 11), and MGMT01 (Windows Server 2022).

To configure these systems, the following steps must be completed:

Network interfaces must be assigned on fw01. Complete the steps as follows:

    Do not configure VLANs now
    _The WAN interface name should be changed _
    _The LAN interface name should be changed _
    If prompted for an optional interface, just select

Next, the interfaces must be assigned IP addresses. Select option 2, and complete the steps as follows:

    Select 1 to pick the WAN interface
    Do not use DHCP for the WAN IPv4 address
    Enter the Assigned WAN IP
    WAN upstream gateway is 10.0.17.2
    Use the gateway as the IPv4 name server as well
    respond no when asked about DHCP.
    Press to bypass IPv6 configuration
    Do not enable DHCP server on WAN
    When asked about HTTP for the GUI, respond no
    Do the same for the other interface, but use the LAN IP address of 10.0.5.2 instead, with no upstream LAN gateway.

After these steps, add wks01 to your LAN segment by adjusting the bridge in Proxmox.

Complete configuration through the web configurator.

After this, configure AD01 with network configuration and a hostname, then use Powershell to install AD and the Forest.

Finally, join hosts to the domain and configure DNS records and AD DS tools.
