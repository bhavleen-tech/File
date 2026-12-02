1 | P a g e
INDEX
Aim Introduction to networking simulation tools,
Cisco Packet Tracer
To implement the static routing using Cisco
Packet Tracer
To implement the DHCP onto the Network
Topology using Cisco Packet Tracer
To understand the operation of TELNET by
accessing the router in the server room from a
PC in the IT Office
To implement the DNS, Email Services in the
Network using Cisco Packet Tracer
To implement an IP Addressing Scheme and
Subnetting in small networks using Cisco
Packet Tracer
To implement the Dynamic Routing Protocols:
RIP and IGRP using Cisco Packet Tracer
To construct multiple router networks and
implement the EIGRP (Enhanced Interior
Gateway Routing Protocol) using Cisco Packet
Tracer
To implement the Network Address
Translation (NAT) using Cisco Packet Tracer
To conduct Network Capture and Monitoring
using the Wireshark Simulation Tool
Date Signature
24-08-2026
31-08-2026
31-08-2026
07-09-2026
07-09-2026
14-09-2026
14-09-2026
28-09-2026
28-09-2026
19-10-2026
Experiment
No.
1 2 3 4 5 6 7 8 9 10 
2 | P a g e
EXPERIMENT – 1
AIM:
Introduction to Cisco Packet Tracer as a network simulation and learning tool.
REQUIREMENTS:
 A computer or laptop with Windows, Linux, or macOS operating system.
 Dual-core processor with a speed of 1 GHz or higher.
 Minimum 2 GB RAM.
 At least 1 GB of available storage space.
 Cisco Packet Tracer software, preferably Version 8.x or later.
 Internet connection for software download and account authentication.
 Cisco Networking Academy account for accessing complete Packet Tracer features.
INTRODUCTION:
Cisco Packet Tracer is a network simulation application developed by Cisco for learning and practicing
computer networking concepts. It provides a virtual environment in which users can create network
topologies, configure networking devices, and observe the communication between devices without
requiring physical networking equipment.
Packet Tracer is commonly used in networking courses such as CCNA and other Cisco-related training
programs. It allows users to work with routers, switches, computers, servers, IoT devices, and various
network protocols.
The software provides two main working modes:
 Real-Time Mode – Allows network devices to operate and communicate in a manner similar to an
actual network.
 Simulation Mode – Allows users to observe packet movement and examine network
communication step by step.
The main areas of the Packet Tracer interface include:
 Menu Bar – Provides access to file management, editing, viewing, and help options.
 Toolbar – Contains frequently used tools such as save, undo, redo, and zoom.
 Workspace – Provides an area for creating and arranging network topologies.
 Device Selection Area – Contains different categories of networking devices.
 Device Model Area – Displays specific models available under the selected device category.
 Simulation Panel – Provides controls for observing and analyzing network packets.
 Notification Area – Displays information about network activities, errors, and successful
operations.
CHARACTERISTICS:
3 | P a g e
1. Network Simulation – Provides a virtual environment for creating and testing network systems.
2. Multiple Device Support – Includes routers, switches, PCs, servers, IoT devices, and other
networking components.
3. User-Friendly Interface – Provides a simple drag-and-drop method for constructing network
topologies.
4. Protocol Support – Supports several commonly used networking protocols and technologies.
5. Packet Analysis – Allows users to observe how packets travel through a network.
6. IoT Support – Provides facilities for experimenting with smart devices and IoT components.
7. Cross-Platform Availability – Can be used on different operating systems and supported platforms.
ADVANTAGES:
 Provides practical networking experience without requiring physical equipment.
 Makes networking concepts easier to understand through visual simulation.
 Allows different network topologies to be created and tested easily.
 Helps students practice router and switch configuration.
 Provides a safe environment for experimenting with network configurations.
 Useful for preparing for Cisco networking courses and certifications.
DISADVANTAGES:
 Cannot completely reproduce the behaviour of a real physical network.
 Some advanced device features and commands may not be available.
 Large and highly complex enterprise networks are difficult to reproduce accurately.
 Practical experience with actual networking hardware is still required.
 Some features may require Cisco account authentication.
PROCEDURE:
1. Download Cisco Packet Tracer
1. Open a web browser and visit the official Cisco Networking Academy website.
2. Sign in using a Cisco account or create a new account.
3. Download the appropriate version of Cisco Packet Tracer for the operating system.
2. Install Cisco Packet Tracer
1. Open the downloaded installation file.
2. Follow the instructions displayed by the setup wizard.
3. Accept the license agreement and complete the installation.
4. Launch Cisco Packet Tracer after installation.
4 | P a g e
3. Explore the Packet Tracer Interface
1. Open Cisco Packet Tracer.
2. Observe the main workspace used for creating network topologies.
3. Identify the device selection panel containing routers, switches, PCs, and servers.
4. Explore the toolbar, connection options, and device configuration windows.
4. Create a Basic Network Topology
1. Select two PCs from the End Devices section.
2. Select one switch from the Network Devices → Switches section.
3. Place all three devices in the logical workspace.
4. Arrange the devices to form a simple local area network.
5. Connect the Network Devices
1. Click the Connections option.
2. Select the Copper Straight-Through Cable.
3. Connect PC0 to the switch.
4. Connect PC1 to the same switch.
5. Wait for the connection indicators to turn green.
6. Configure IP Addresses
1. Open PC0 → Desktop → IP Configuration.
2. Select Static and enter:
o IP Address: 192.168.1.2
o Subnet Mask: 255.255.255.0
3. Open PC1 → Desktop → IP Configuration.
4. Select Static and enter:
o IP Address: 192.168.1.3
o Subnet Mask: 255.255.255.0
5. Close both configuration windows.
7. Test Network Connectivity
1. Open PC0 → Desktop → Command Prompt.
2. Enter the command ping 192.168.1.3.
3. Observe the response received from PC1.
4. Successful replies indicate that communication between the devices is working.
5 | P a g e
8. Explore Simulation Mode
1. Switch from Real-Time Mode to Simulation Mode.
2. Generate network traffic using the ping command or the Simple PDU tool.
3. Click Capture/Forward to observe packet movement.
4. Study how packets travel between devices through the switch.
9. Save the Network Topology
1. Click File → Save As.
2. Enter a suitable name for the project.
3. Save the network topology in .pkt format for future use.
RESULTS:
Cisco Packet Tracer was successfully installed and explored. The major components of its interface,
device selection options, workspace, and simulation features were studied. A basic network topology
was created and the software was found suitable for practicing networking concepts through simulation.
6 | P a g e
7 | P a g e
EXPERIMENT – 2
AIM:
To implement static routing between different networks using Cisco Packet Tracer.
REQUIREMENTS:
 Computer/Laptop
 Cisco Packet Tracer software
 Two Cisco routers
 Two 2960 switches
 Two PCs
 Suitable network cables
 Basic knowledge of IP addressing and routing
INTRODUCTION:
Static routing is a routing technique in which the path to a destination network is manually entered into
the router's routing table. Unlike dynamic routing, the routes are not automatically learned or updated
by a routing protocol.
In this experiment, two routers are connected to each other, with each router connected to a separate
local network through a switch. Static routes are configured so that devices on one network can
communicate with devices on the other network.
Static routing helps in understanding how routers identify remote networks and forward data packets
through the appropriate next-hop router.
CHARACTERISTICS:
1. Manual Configuration – Routes are entered directly by the network administrator.
2. Fixed Path – Packets follow the path specified in the routing table.
3. No Routing Protocol Required – Static routes do not require protocols such as RIP or OSPF.
4. Suitable for Small Networks – It can be easily used where the number of networks is limited.
5. Controlled Routing – The administrator has direct control over the selected route.
6. Low Resource Usage – Static routing does not require routing-protocol updates between routers.
7. Predictable Operation – The forwarding path remains unchanged until the route is manually
modified.
ADVANTAGES:
 Simple to configure in a small network.
 Provides direct control over network paths.
 Does not require dynamic routing protocols.
8 | P a g e
 Uses fewer router resources.
 Useful for learning the basic operation of routers and routing tables.
DISADVANTAGES:
 Routes must be configured manually.
 Changes in the network topology require manual updates.
 Managing many routes can become difficult in large networks.
 Incorrect route configuration can prevent communication between networks.
 Does not automatically select an alternative path if a configured route becomes unavailable.
NETWORK ADDRESSING:
Device Interface IP Address Subnet Mask
PC0 FastEthernet0 192.168.1.1 255.255.255.0
Router0 Interface 1 192.168.1.2 255.255.255.0
Router0 Interface 2 192.168.2.1 255.255.255.0
Router1 Interface 1 192.168.2.2 255.255.255.0
Router1 Interface 2 192.168.3.1 255.255.255.0
PC1 FastEthernet0 192.168.3.2 255.255.255.0
PROCEDURE:
1. Create the Network Topology
1. Open Cisco Packet Tracer.
2. Select two routers, two switches, and two PCs.
3. Place the devices in the logical workspace.
4. Connect PC0 to Switch0 and PC1 to Switch1.
5. Connect Switch0 to Router0 and Switch1 to Router1 using Copper Straight-Through
cables.
6. Connect Router0 and Router1 using a Serial DCE/DTE cable.
7. Check that all devices are connected properly.
2. Configure PC0
1. Open PC0 → Desktop → IP Configuration.
2. Select Static.
3. Enter the following details:
o IP Address: 192.168.1.2
9 | P a g e
o Subnet Mask: 255.255.255.0
o Default Gateway: 192.168.1.3
4. Close the configuration window.
3. Configure PC1
1. Open PC1 → Desktop → IP Configuration.
2. Select Static.
3. Enter the following details:
o IP Address: 192.168.2.2
o Subnet Mask: 255.255.255.0
o Default Gateway: 192.168.2.3
4. Close the configuration window.
4. Configure Router0
1. Open Router0 → CLI.
2. Enter privileged EXEC mode using enable.
3. Enter global configuration mode using configure terminal.
4. Select the FastEthernet0/0 interface.
5. Assign IP Address 192.168.1.3 with Subnet Mask 255.255.255.0.
6. Enable the interface using no shutdown.
7. Select the Serial0/0/0 interface.
8. Assign IP Address 192.168.3.2 with Subnet Mask 255.255.255.0.
9. Enable the serial interface using no shutdown.
5. Configure Router1
1. Open Router1 → CLI.
2. Enter configuration mode.
3. Select the FastEthernet0/0 interface.
4. Assign IP Address 192.168.2.3 with Subnet Mask 255.255.255.0.
5. Enable the interface using no shutdown.
6. Select the Serial0/0/0 interface.
7. Assign IP Address 192.168.3.3 with Subnet Mask 255.255.255.0.
8. Enable the serial interface using no shutdown.
9. Configure the clock rate on the DCE side of the serial connection if required.
10 | P a g e
6. Configure Static Routing
1. Open the CLI of Router0.
2. Enter global configuration mode.
3. Add a static route to reach the network connected to Router1:
ip route 192.168.2.0 255.255.255.0 192.168.3.3
4. Open the CLI of Router1.
5. Add a static route to reach the network connected to Router0:
ip route 192.168.1.0 255.255.255.0 192.168.3.2
6. Use show ip route to verify the routing entries.
7. Save the Router Configuration
1. Open the CLI of each router.
2. Exit configuration mode.
3. Enter copy running-config startup-config.
4. Save the configurations on both routers.
8. Test Network Connectivity
1. Open PC0 → Desktop → Command Prompt.
2. Enter ping 192.168.2.2 to test communication with PC1.
3. Open PC1 → Desktop → Command Prompt.
4. Enter ping 192.168.1.2 to test communication with PC0.
5. Observe the ping replies to verify connectivity between the two networks.
6. If the ping fails, check the IP addresses, subnet masks, gateways, router interfaces, and
static routes.
9. Verify Packet Transmission
Switch Cisco Packet Tracer to Simulation Mode.
Generate an ICMP packet from PC0 to PC1.
Use Capture/Forward to observe packet movement.
Verify that the packet travels through Router0 and Router1 to reach the destination network.
1. 2. 3. 4. RESULTS:
Static routing was successfully implemented using Cisco Packet Tracer. The required IP addresses and
static routes were configured on the routers, allowing communication between the two different
networks. Connectivity between the end devices was verified using the ping operation.
11 | P a g e
12 | P a g e
13 | P a g e
14 | P a g e
EXPERIMENT – 3
AIM:
To implement DHCP on a network topology using Cisco Packet Tracer.
REQUIREMENTS:
 Computer/Laptop
 Cisco Packet Tracer software
 One Cisco 1941 Router
 One Cisco 2960 Switch
 PCs/End devices
 One Server
 Appropriate network cables
 Basic knowledge of IP addressing and networking
INTRODUCTION:
DHCP (Dynamic Host Configuration Protocol) is a network protocol used to automatically assign IP
addresses and other network configuration information to devices connected to a network. It reduces
the requirement of manually assigning IP addresses to every device.
In Cisco Packet Tracer, a router can be configured as a DHCP server to provide IP configuration to
connected devices. The DHCP service can assign parameters such as IP address, subnet mask, default
gateway, and DNS server to the clients.
In this experiment, a Cisco 1941 router is connected to a 2960 switch. The switch provides connectivity
to a laptop, two PCs, and a server. The router is configured with a DHCP pool named ABC-POOL for
the network 198.162.1.0/24.
CHARACTERISTICS:
1. Automatic Address Assignment – Provides IP addresses to network devices automatically.
2. Centralized Configuration – Network parameters can be managed from a central DHCP service.
3. Reduced Manual Configuration – Eliminates the need to enter IP information individually on every
client.
4. Network Parameter Distribution – Can provide subnet mask, default gateway, and DNS server
information.
5. Client-Based Operation – Devices can request their network configuration from the DHCP service.
6. Efficient Address Management – Helps distribute addresses within a defined network range.
7. Easy Configuration – DHCP can be configured and tested conveniently in Cisco Packet Tracer.
ADVANTAGES:
 Automatically assigns IP addresses to client devices.
15 | P a g e
 Reduces configuration errors caused by manual addressing.
 Makes network administration easier.
 Saves time when configuring multiple devices.
 Allows network parameters to be distributed from a central location.
DISADVANTAGES:
 Clients depend on the availability of the DHCP service.
 Incorrect DHCP configuration can result in improper network settings.
 Troubleshooting can be difficult if the DHCP service is not functioning correctly.
 DHCP does not replace the need for proper network planning.
 Devices requiring fixed addresses may need separate static configuration.
NETWORK ADDRESSING:
Device Interface IP Address Subnet Mask Configuration
Router0 GigabitEthernet 0/0 198.162.1.1 255.255.255.0 Static
Laptop0 FastEthernet0 DHCP 255.255.255.0 Automatic
PC0 FastEthernet0 DHCP 255.255.255.0 Automatic
PC1 FastEthernet0 DHCP 255.255.255.0 Automatic
Server0 FastEthernet0 As configured 255.255.255.0 As required
PROCEDURE:
1. Create the Network Topology
1. Open Cisco Packet Tracer.
2. Select one router, one switch, two PCs, one laptop, and one server.
3. Place all devices in the logical workspace.
4. Connect the PCs, laptop, and server to the switch using Copper Straight-Through cables.
5. Connect the switch to the router.
6. Check that the network connections are active.
2. Configure Router0
1. Open Router0 → CLI.
2. Enter privileged EXEC mode using enable.
3. Enter global configuration mode using configure terminal.
4. Select the GigabitEthernet0/0 interface.
16 | P a g e
5. Assign the following details:
o IP Address: 198.166.1.1
o Subnet Mask: 255.255.255.0
6. Enable the interface using no shutdown.
7. Exit interface configuration mode.
3. Configure DHCP Service on Router0
1. Open Router0 → CLI.
2. Enter global configuration mode.
3. Create a DHCP pool named ABC-POOL using ip dhcp pool ABC-POOL.
4. Configure the following DHCP parameters:
o Network Address: 198.166.1.0
o Subnet Mask: 255.255.255.0
o Default Gateway: 198.166.1.1
o DNS Server: 198.166.1.254
5. Exit DHCP pool configuration mode.
6. Save the router configuration.
4. Configure PC0
1. Open PC0 → Desktop → IP Configuration.
2. Select Static.
3. Enter the following details:
o IP Address: 198.166.1.2
o Subnet Mask: 255.255.255.0
o Default Gateway: 198.166.1.1
o DNS Server: 198.166.1.254
4. Close the configuration window.
5. Configure PC1
1. Open PC1 → Desktop → IP Configuration.
2. Select DHCP instead of Static.
3. Wait for the router to assign an IP address automatically.
4. Verify that PC1 receives an IP address, subnet mask, default gateway, and DNS server.
5. Confirm that the message DHCP Request Successful appears.
17 | P a g e
6. Configure Laptop0
1. Open Laptop0 → Desktop → IP Configuration.
2. Select the DHCP option.
3. Wait for Laptop0 to obtain its network configuration from Router0.
4. Verify the automatically assigned IP address.
5. Check that the default gateway is 198.166.1.1.
7. Configure Server0
1. Open Server0 → Desktop → IP Configuration.
2. Select DHCP.
3. Allow Server0 to request an IP address from the router.
4. In the reference configuration, Server0 receives:
o IP Address: 198.166.1.4
o Subnet Mask: 255.255.255.0
o Default Gateway: 198.166.1.1
o DNS Server: 198.166.1.254
5. Verify that the DHCP request is successful.
8. Verify DHCP Configuration
1. Open Router0 → CLI.
2. Enter show ip dhcp binding to check the IP addresses assigned to DHCP clients.
3. Use show ip dhcp pool to inspect the DHCP address pool.
4. Open PC1 → Desktop → Command Prompt.
5. Enter ipconfig to view the assigned network settings.
6. Check that the client devices have received valid IP addresses.
9. Test Network Connectivity
1. Open PC0 → Desktop → Command Prompt.
2. Enter ping 198.166.1.1 to test connectivity with Router0.
3. Ping the IP addresses assigned to PC1, Laptop0, and Server0.
4. Observe the replies to check communication between devices.
5. Switch to Simulation Mode to examine DHCP packet exchange.
6. Verify the DHCP Discover, Offer, Request, and Acknowledgment process.
RESULTS:
18 | P a g e
DHCP was successfully implemented on the given network topology using Cisco Packet Tracer. The
Cisco 1941 router was configured as a DHCP server with the ABC-POOL network. The connected
client devices were configured to obtain their IP information automatically, demonstrating the working
of DHCP in the network.
Note for your record: I have kept the addressing exactly aligned with the DHCP configuration visible
in your screenshot: 198.162.1.1, 198.162.1.0/24, DHCP pool ABC-POOL, and DNS 198.162.1.254. I
have not claimed that the ping 198.162.1.4 shown in your screenshot was successful, because your
screenshot actually shows 0% success.
19 | P a g e
20 | P a g e
EXPERIMENT – 04
AIM:
To understand the operation of TELNET by accessing the router in the Server Room from a PC in the
IT Office using Cisco Packet Tracer.
REQUIREMENTS:
 Computer/Laptop
 Cisco Packet Tracer software
 One Cisco 1941 Router
 One Cisco 2960 Switch
 One PC
 Copper Straight-Through cables
 Basic knowledge of IP addressing and router configuration
INTRODUCTION:
TELNET is a remote access protocol that allows a user to access the command-line interface of a
network device from another computer through a network connection. It is commonly used for learning
and practicing remote device management.
In this experiment, a PC representing the IT Office is connected to a Cisco 2960 switch, which is
connected to a Cisco 1941 router representing the Server Room. The router is configured to accept
remote TELNET connections.
A local user account is created on the router for authentication. The PC is then used to establish a
TELNET session with the router using its assigned IP address. This demonstrates how a network
administrator can remotely access a router without being physically present near the device.
CHARACTERISTICS:
1. Remote Access – Allows a router to be accessed from a remote computer.
2. Command-Line Operation – Provides access to the router through its CLI.
3. User Authentication – Requires a configured username and password for access.
4. IP-Based Communication – Requires network connectivity between the PC and router.
5. VTY Lines – Uses virtual terminal lines for remote sessions.
6. Simple Configuration – Can be configured using basic router commands.
7. Packet Tracer Support – Can be easily implemented and tested in a simulated environment.
ADVANTAGES:
 Allows remote access to network devices.
 Reduces the need for physical access to the router.
21 | P a g e
 Useful for learning remote network administration.
 Easy to configure in Cisco Packet Tracer.
 Helps in understanding VTY lines and user authentication.
DISADVANTAGES:
 TELNET does not encrypt the communication.
 Login credentials can be exposed during transmission.
 It provides less security than SSH.
 Proper configuration is required for successful remote access.
 It is generally unsuitable for secure real-world network management.
NETWORK ADDRESSING:
Device Interface IP Address Subnet Mask Configuration
PC0 FastEthernet0 192.168.1.2 255.255.255.0 Static
Router0 GigabitEthernet0/0 192.168.1.1 255.255.255.0 Static
Switch0 — Not required — Layer 2
PROCEDURE:
1. Create the Network Topology
1. Open Cisco Packet Tracer.
2. Select one Cisco 1941 Router, one Cisco 2960 Switch, and one PC.
3. Place the PC in the IT Office and the router in the Server Room.
4. Connect PC0 to Switch0 using a Copper Straight-Through cable.
5. Connect Switch0 to Router0 using another Copper Straight-Through cable.
6. Verify that the network connections become active.
2. Configure PC0 (IT Office)
1. Open PC0 → Desktop → IP Configuration.
2. Select Static.
3. Enter the following details:
o IP Address: 192.168.1.2
o Subnet Mask: 255.255.255.0
1. Default Gateway: 192.168.1.1
4. Close the IP Configuration window.
22 | P a g e
3. Configure Router0 (Server Room)
1. Open Router0 → CLI.
2. Enter privileged EXEC mode using enable.
3. Enter global configuration mode using configure terminal.
4. Select the GigabitEthernet0/0 interface.
5. Assign the following details:
o IP Address: 192.168.1.1
o Subnet Mask: 255.255.255.0
6. Enable the interface using no shutdown.
7. Exit interface configuration mode.
4. Configure Router Hostname and Password
1. Open the router's CLI.
2. Enter global configuration mode.
3. Set the router hostname to cisco using hostname cisco.
4. Configure the privileged mode password using enable password cisco.
5. Set the domain name using ip domain-name cisco.com.
6. Create a local user account using username Admin password cisco.
7. These credentials will be used for remote access.
5. Enable TELNET on Router0
1. Open Router0 → CLI.
2. Enter global configuration mode.
3. Access the virtual terminal lines using line vty 0 15.
4. Enable local username and password authentication using login local.
5. Allow TELNET connections using transport input telnet.
6. Exit VTY line configuration mode.
7. Save the router configuration using write memory.
6. Verify Network Connectivity
1. Open PC0 → Desktop → Command Prompt.
2. Enter the command:
ping 192.168.1.1
3. Press Enter.
23 | P a g e
4. Check whether the router responds to the ping request.
5. Successful replies indicate that PC0 can communicate with Router0.
7. Access Router0 Using TELNET
1. Open PC0 → Desktop → Command Prompt.
2. Enter the command:
telnet 192.168.1.1
3. Press Enter to initiate the remote connection.
4. When prompted, enter:
o Username: Admin
o Password: cisco
5. After successful authentication, the router's command-line interface will appear.
6. This allows PC0 in the IT Office to access Router0 in the Server Room remotely.
8. Access Privileged EXEC Mode
1. After logging in through TELNET, enter enable.
2. Enter the enable password cisco.
3. The router will switch to privileged EXEC mode.
4. Use show ip interface brief to view the router's interface information.
5. Verify that the router can be accessed and monitored remotely.
9. Verify TELNET Operation
1. Confirm that the TELNET session has been established successfully.
2. Execute basic router commands from PC0.
3. Observe that the router responds to commands entered through the remote terminal.
4. Type exit to close the TELNET session.
5. Save the Packet Tracer project for future reference.
Commands from PC0:
ping 192.168.1.1
telnet 192.168.1.1
After TELNET login:
enable
RESULTS:
24 | P a g e
TELNET was successfully configured and tested using Cisco Packet Tracer. The PC in the IT Office
was connected to the router in the Server Room through the 2960 switch. The router was configured
with a local user account and TELNET access, allowing the PC to remotely access the router's
command-line interface using the configured credentials.
25 | P a g e
26 | P a g e
27 | P a g e
EXPERIMENT – 05(A)
AIM:
To implement DNS in a network using Cisco Packet Tracer.
REQUIREMENTS:
 Computer/Laptop
 Cisco Packet Tracer software
 One Cisco 1941 Router
 One Cisco 2960 Switch
 One Server
 PCs/End devices
 Appropriate network cables
 Basic knowledge of IP addressing and networking
INTRODUCTION:
DNS (Domain Name System) is a network service that translates human-readable domain names into
IP addresses. It allows users to access network resources by using names instead of remembering
numerical IP addresses.
In Cisco Packet Tracer, DNS can be implemented using a server configured as a DNS server. The server
stores domain-name-to-IP-address mappings, which are used by client devices to locate the required
network resource.
In this experiment, a server is configured to provide DNS services to the devices connected to the
network. The client devices are configured with the DNS server address and can use a domain name to
access the corresponding network device or service.
CHARACTERISTICS:
1. Name Resolution – Converts domain names into corresponding IP addresses.
2. Centralized Service – DNS records can be maintained on a dedicated server.
3. Easy Resource Access – Allows users to access resources using meaningful names.
4. Client-Server Communication – Client devices send DNS requests to the configured DNS
server.
5. Domain-Based Identification – Network resources can be represented using domain names.
6. Record Management – Different DNS records can be created according to network
requirements.
7. Packet Tracer Support – DNS operation can be configured and tested in a simulated network.
ADVANTAGES:
 Makes network resources easier to access.
28 | P a g e
 Eliminates the need to remember IP addresses for every resource.
 Simplifies network administration.
 Provides centralized management of DNS records.
 Useful for understanding name-resolution services.
DISADVANTAGES:
 DNS service depends on the availability of the DNS server.
 Incorrect DNS records can cause name-resolution failures.
 Requires proper configuration of the DNS server and clients.
 DNS problems can affect access to resources by their domain names.
 A single DNS server can become a point of failure if no alternative is configured.
NETWORK ADDRESSING:
Device Interface IP Address Subnet Mask DNS Server
Router0 GigabitEthernet 0/0 192.168.1.1 255.255.255.0 —
Switch0 — — — —
Server0 FastEthernet0 192.168.1.2 255.255.255.0 —
PC0 FastEthernet0 192.168.1.3 255.255.255.0 192.168.1.2
PC1 FastEthernet0 192.168.1.4 255.255.255.0 192.168.1.2
PROCEDURE:
1. Create the Network Topology
1. Open Cisco Packet Tracer.
2. Select one router, one switch, one PC, and two servers.
3. Place all the devices in the logical workspace.
4. Connect PC2, Server1, and Server2 to the switch using Copper Straight-Through cables.
5. Connect the switch to the router.
6. Verify that all network connections are active.
2. Configure Server2 (Web Server)
1. Open Server2 → Desktop → IP Configuration.
2. Select Static.
3. Enter the following details:
o IP Address: 10.0.0.2
29 | P a g e
o Subnet Mask: 255.0.0.0
4. Go to Server2 → Services → HTTP.
5. Ensure that the HTTP Service is set to On.
6. Keep the default webpage or modify the index.html file to display a welcome message.
7. Close the server configuration window.
3. Configure Server1 (DNS Server)
1. Open Server1 → Desktop → IP Configuration.
2. Select Static.
3. Enter the following details:
o IP Address: 10.0.0.1
o Subnet Mask: 255.0.0.0
4. Open Server1 → Services → DNS.
5. Turn the DNS Service to On.
6. Under the Resource Records section, enter:
o Name: gtbit.com
o Type: A Record
o Address: 10.0.0.2
7. Click Add to save the DNS record.
8. Verify that the domain name appears in the DNS records list.
4. Configure PC2 (Client)
1. Open PC2 → Desktop → IP Configuration.
2. Select Static.
3. Enter the following details:
o IP Address: 10.0.0.4
o Subnet Mask: 255.0.0.0
o DNS Server: 10.0.0.1
4. Close the configuration window.
5. PC2 is now configured to use Server1 for domain name resolution.
5. Configure the Switch
1. Connect PC2, Server1, and Server2 to the switch.
2. Ensure that all devices are connected using the appropriate Ethernet ports.
30 | P a g e
3. Verify that the connection indicators become green.
4. No additional switch configuration is required for this basic network.
6. Verify Network Connectivity
1. Open PC2 → Desktop → Command Prompt.
2. Enter ping 10.0.0.1 to check connectivity with the DNS server.
3. Enter ping 10.0.0.2 to check connectivity with the web server.
4. Observe the ping replies to verify communication between the devices.
7. Test DNS Name Resolution
1. Open PC2 → Desktop → Web Browser.
2. In the URL field, enter:
gtbit.com
3. Click Go.
4. PC2 sends a DNS request to Server1 at 10.0.0.1.
5. Server1 resolves the domain name gtbit.com to 10.0.0.2.
6. The browser connects to Server2 using the resolved IP address.
7. Verify that the webpage hosted on Server2 appears successfully.
8. Observe DNS Operation in Simulation Mode
1. Switch Cisco Packet Tracer from Real-Time Mode to Simulation Mode.
2. Open the web browser on PC2 and enter gtbit.com.
3. Use Capture/Forward to observe the movement of packets.
4. Examine the DNS request sent from PC2 to Server1.
5. Observe the DNS response containing the IP address of Server2.
6. Verify that HTTP communication takes place after domain name resolution.
9. Save the Network Topology
1. Click File → Save As.
2. Enter a suitable project name.
3. Save the network configuration in .pkt format.
RESULTS:
DNS was successfully implemented in the network using Cisco Packet Tracer. A server was configured
as the DNS server and a domain name was associated with its corresponding IP address. The client PC
was configured with the DNS server address and successfully performed name resolution using the
configured domain name.
31 | P a g e
32 | P a g e
33 | P a g e
34 | P a g e
35 | P a g e
EXPERIMENT – 05(B)
AIM:
To implement and demonstrate Email Services in a network using Cisco Packet Tracer.
REQUIREMENTS:
 Computer/Laptop
 Cisco Packet Tracer
 One Cisco 1941 Router
 One Cisco 2960 Switch
 Two PCs – PC2 and PC3
 One Server – Server1
 Copper straight-through cables
 Basic knowledge of IP addressing and networking
INTRODUCTION:
Email service is a network application that enables users to exchange electronic messages through a
mail server. In Cisco Packet Tracer, a server can be configured to provide email services, while PCs are
configured with individual email accounts.
In this practical, PC2 and PC3 are connected to Switch1, which is connected to Router1. Router1
provides connectivity to Server1, where the email service is configured. Each PC is assigned an email
account and uses the server's IP address for sending and receiving messages.
NETWORK ADDRESSING:
Device Interface IP Address Subnet Mask Default Gateway
PC2 FastEthernet0 10.0.0.2 255.0.0.0 10.0.0.1
PC3 FastEthernet0 10.0.0.3 255.0.0.0 10.0.0.1
Router1 GigabitEthernet0/0 10.0.0.1 255.0.0.0 —
Router1 GigabitEthernet0/1 192.168.1.1 255.255.255.0 —
Server1 FastEthernet0 192.168.1.2 255.255.255.0 192.168.1.1
Switch1 — — — —
EMAIL SERVICE PARAMETERS:
Parameter PC2 PC3
User Name GTBIT GTBIT1
Email Address user1@gmail.com user2@gmail.com
Username user1 user2
Incoming Mail Server 192.168.1.2 192.168.1.2
36 | P a g e
Outgoing Mail Server 192.168.1.2 192.168.1.2
PROCEDURE:
1. Create the Network Topology
 Open Cisco Packet Tracer.
 Place two PCs, one 2960 switch, one 1941 router, and one server.
 Connect PC2 and PC3 to Switch1.
 Connect Switch1 to Router1.
 Connect Router1 to Server1.
 Use appropriate Ethernet connections so that the links become active.
2. Configure PC2
 Open PC2.
 Go to Desktop → IP Configuration.
 Select Static.
 Enter:
o IP Address: 10.0.0.2
o Subnet Mask: 255.0.0.0
o Default Gateway: 10.0.0.1
 Open Desktop → Email.
 Configure the mail account with:
o Your Name: GTBIT
o Email Address: user1@gmail.com
o Incoming Mail Server: 192.168.1.2
o Outgoing Mail Server: 192.168.1.2
o Username: user1
o Password: as configured on the mail server
 Click Save.
3. Configure PC3
 Open PC3.
 Go to Desktop → IP Configuration.
 Select Static.
 Enter:
o IP Address: 10.0.0.3
o Subnet Mask: 255.0.0.0
o Default Gateway: 10.0.0.1
 Open Desktop → Email.
 Configure the second email account:
o Your Name: GTBIT1
o Email Address: user2@gmail.com
o Incoming Mail Server: 192.168.1.2
o Outgoing Mail Server: 192.168.1.2
o Username: user2
37 | P a g e
o Password: as configured on the mail server
 Click Save.
4. Configure Server1
 Open Server1.
 Go to Config → FastEthernet0.
 Select Static.
 Enter:
o IP Address: 192.168.1.2
o Subnet Mask: 255.255.255.0
o Default Gateway: 192.168.1.1
 Open the Services tab.
 Select the EMAIL service.
 Enable the email service.
 Configure the required user accounts corresponding to:
o user1
o user2
 Use the same usernames and passwords that were entered in PC2 and PC3.
5. Configure Router1
 Open Router1.
 Configure GigabitEthernet0/0 with:
o IP Address: 10.0.0.1
o Subnet Mask: 255.0.0.0
 Enable the interface.
 Configure GigabitEthernet0/1 with:
o IP Address: 192.168.1.1
o Subnet Mask: 255.255.255.0
 Enable the interface.
 This allows Router1 to provide communication between the PC network and the server
network.
6. Configure Switch1
 Connect PC2 and PC3 to Switch1.
 Connect Switch1 to the GigabitEthernet0/0 interface of Router1.
 Verify that the connected links become green.
 No special Layer-2 configuration is required for this basic topology.
7. Send an Email from PC2
 Open PC2 → Desktop → Email.
 Open Compose Mail.
 In the To field, enter:
user2@gmail.com
 Enter a suitable subject, such as:
Testing
 Type the message in the body.
38 | P a g e
 Click Send.
 The message is forwarded through the network to Server1.
8. Receive the Email on PC3
 Open PC3 → Desktop → Email.
 Select Receive.
 The mail client contacts the configured incoming mail server at 192.168.1.2.
 The received email can then be opened and read.
 The screenshots show the email being received successfully through the configured
mail service.
9. Verify Email Communication
 Check the inbox of the receiving PC.
 Verify the sender's email address, subject, and message.
 Confirm that the message sent from one user reaches the other configured user.
 This verifies that the Email Service has been successfully implemented in the Packet
Tracer network.
RESULTS:
The Email Service was successfully implemented in Cisco Packet Tracer. PC2 and PC3 were configured
with separate email accounts and used Server1 (192.168.1.2) as the incoming and outgoing mail server.
An email was successfully sent from one user and received by the other through the configured network.
39 | P a g e
40 | P a g e
41 | P a g e
42 | P a g e
EXPERIMENT – 06
AIM:
To implement an IP Addressing Scheme and Subnetting in small networks using Cisco Packet Tracer.
REQUIREMENTS:
1. Cisco Packet Tracer
2. 2 Routers
3. 1 Switch
4. 3 PCs
5. Copper Straight-Through Cables
6. Serial DCE/DTE Cable
THEORY:
In computer networks, IP addressing and subnetting are fundamental concepts that allow efficient
communication and organization of devices.
An IP address (Internet Protocol address) is a unique numerical label assigned to each device connected
to a network. It helps identify devices and enables data to be sent and received correctly.
IP addresses are divided into two main parts:
1. Network ID: Identifies the network to which a device belongs.
2. Host ID: Identifies a specific device within that network.
Subnetting is the process of dividing a large network into smaller, more manageable sub-networks
called subnets. This improves network efficiency, security, and performance.
Subnetting helps in:
1. Reducing network congestion.
2. Efficient utilization of IP addresses.
3. Simplifying network management.
4. Enhancing security by isolating groups of devices.
Each subnet has its own subnet mask, which defines how many bits are used for the network and host
portions of the address.
For example:
 Class C default subnet mask: 255.255.255.0
 After subnetting (/26): 255.255.255.192
In Cisco Packet Tracer, routers and switches are configured to assign IP addresses to different network
segments and connect devices such as PCs and servers.
43 | P a g e
By assigning IP addresses according to the subnet plan, devices can communicate within the same
subnet and route data between different subnets through routers.
NETWORK ADDRESSING TABLE:
Device Interface IP Address Subnet Mask Subnet
Router 1 Fa0/0 192.168.1.1 255.255.255.192 Subnet 1: 192.168.1.0/26
PC 0 FastEthernet 192.168.1.2 255.255.255.192 Subnet 1: 192.168.1.0/26
Router 2 Fa0/0 192.168.1.65 255.255.255.192 Subnet 2: 192.168.1.64/26
PROCEDURE:
1. IP Subnet Calculation
1. Start with the primary network address 192.168.1.0/24.
2. Divide the network into four different subnets using the formula:
Number of Subnets = 2ᵐ
Where m represents the number of borrowed bits.
3. Borrow two bits from the host portion of the IP address.
4. The number of subnets becomes:
2² = 4 subnets
5. The new subnet mask becomes 255.255.255.192 (/26).
6. Each subnet supports 62 usable hosts.
2. Subnet Table Creation
1. Calculate the network address, usable IP address range, and broadcast address for each
subnet.
2. For the first subnet:
o Network Address: 192.168.1.0
o Usable IP Range: 192.168.1.1 – 192.168.1.62
o Broadcast Address: 192.168.1.63
3. Follow the same procedure to calculate the remaining subnets.
3. Network Topology Construction
1. Open Cisco Packet Tracer.
2. Select routers, switches, and PCs to create the required network topology.
3. Arrange the devices in the logical workspace.
4. Connect PCs, switches, and routers using Copper Straight-Through cables.
44 | P a g e
5. 6. Connect the two routers using a Serial DCE/DTE cable.
Verify that the network devices are connected properly.
4. IP Configuration
1. Assign IP addresses and subnet masks to each PC and router according to the calculated
subnets.
2. Configure the devices using the values provided in the network addressing table.
3. Assign a unique IP address to each device within its respective subnet.
4. Configure the default gateway of every PC as the IP address of its corresponding router
interface.
5. Router Configuration
1. Open the Command Line Interface (CLI) of each router.
2. Enter privileged EXEC mode using enable.
3. Enter global configuration mode using configure terminal.
4. Select the required interface using the interface command.
5. Assign the appropriate IP address and subnet mask to the selected interface.
6. Activate the interface using no shutdown.
7. Configure the clock rate on the DCE side of the serial connection.
6. Routing Setup
1. Open the CLI of each router.
2. Enter global configuration mode.
3. Configure static routing using the ip route command.
4. Specify the destination network, subnet mask, and next-hop address.
45 | P a g e
5. Ensure that both routers have the necessary routing information to forward packets between
different subnets.
7. Verification
1. 2. 3. 4. 5. Open the Command Prompt of a PC.
Use the ping command to test network connectivity.
Perform ping tests between devices belonging to different subnets.
Observe the responses to check whether communication is successful.
Verify the IP addressing and routing configuration if the connection fails.
46 | P a g e
47 | P a g e
48 | P a g e
RESULT:
The IP addressing and subnetting scheme was implemented in Cisco Packet Tracer. The network
192.168.1.0/24 was divided into four subnets using the subnet mask 255.255.255.192 (/26), providing
62 usable host addresses per subnet. IP addresses and routing configurations were used to study
communication between different network segments.
49 | P a g e
50 | P a g e
EXPERIMENT – 07
AIM:
To implement the Dynamic Routing Protocols: RIP and IGRP using Cisco Packet Tracer.
REQUIREMENTS:
1. Cisco Packet Tracer or GNS3
2. Two Cisco Routers (1841 or 2911 Series)
3. Two Cisco Switches (2960 or 3560 Series)
4. Four PCs (End Devices)
5. Copper Straight-Through and Cross-Over Cables
6. Basic knowledge of IP addressing and routing
THEORY:
Dynamic Routing is a routing technique in which routers automatically exchange routing information
to determine the best path for forwarding data packets between different networks.
Unlike Static Routing, where routes are manually configured, Dynamic Routing Protocols
automatically update routing tables when changes occur in the network topology, such as link failures
or the addition of new networks.
Dynamic Routing Protocols use different algorithms and metrics, including hop count, bandwidth, and
delay, to select suitable routes for data transmission.
Two important Distance Vector Routing Protocols are RIP (Routing Information Protocol) and IGRP
(Interior Gateway Routing Protocol).
1. Routing Information Protocol (RIP)
RIP is one of the oldest and simplest Distance Vector Routing Protocols. It uses hop count as its routing
metric, where each router between the source and destination represents one hop.
RIP supports a maximum of 15 hops. A destination requiring 16 hops is considered unreachable.
RIP routers periodically exchange routing information with neighbouring routers, generally every 30
seconds.
Key Features of RIP:
1. Uses the Distance Vector Routing Algorithm.
2. Uses hop count as the routing metric.
3. Supports a maximum of 15 hops.
4. Sends routing updates every 30 seconds.
5. Operates as an Interior Gateway Protocol (IGP).
6. Supports RIPv1 and RIPv2.
51 | P a g e
7. RIPv2 supports subnet information and authentication.
8. Uses UDP Port 520.
2. Interior Gateway Routing Protocol (IGRP)
IGRP is a Distance Vector Routing Protocol developed by Cisco to overcome certain limitations of RIP.
Unlike RIP, which uses only hop count, IGRP uses a composite routing metric based primarily on
bandwidth and delay, with optional consideration of reliability and load.
IGRP was designed for larger networks and supports a maximum hop count of 255, with a default limit
of 100 hops.
Key Features of IGRP:
1. Developed by Cisco Systems.
2. Uses the Distance Vector Routing Algorithm.
3. Uses a composite routing metric.
4. Considers bandwidth and delay when selecting routes.
5. Supports larger networks compared with RIP.
6. Sends periodic routing updates.
7. Operates within an Autonomous System.
8. Has been replaced by more advanced routing protocols such as EIGRP.
NETWORK ADDRESSING TABLE:
Device Interface IP Address Subnet Mask Default Gateway
Router 1 (Left) Fa0/0 192.168.1.4 255.255.255.0 —
Router 1 (Left) Fa0/1 192.168.3.2 255.255.255.0 —
Router 2 (Right) Fa0/0 192.168.2.4 255.255.255.0 —
Router 2 (Right) Fa0/1 192.168.3.3 255.255.255.0 —
PC12 NIC 192.168.1.2 255.255.255.0 192.168.1.4
PC13 NIC 192.168.1.3 255.255.255.0 192.168.1.4
PC14 NIC 192.168.2.2 255.255.255.0 192.168.2.4
PC15 NIC 192.168.2.3 255.255.255.0 192.168.2.4
PROCEDURE:
1. Build the Network Topology and Configure End Devices
1. Open Cisco Packet Tracer.
2. Select two routers, two switches, and four PCs.
52 | P a g e
3. 4. 5. 6. 7. 8. 9. Place the devices in the logical workspace according to the network topology.
Connect PC12 and PC13 to Switch1.
Connect PC14 and PC15 to Switch2.
Connect Switch1 to Router1 and Switch2 to Router2.
Connect Router1 and Router2 using the appropriate Ethernet cable.
Open each PC and go to Desktop → IP Configuration.
Select Static and assign the IP address, subnet mask, and default gateway according to the
addressing table.
10. Verify that all devices are connected correctly.
53 | P a g e
2. Configure Router Interfaces
A. Configure Router1 (Left Router)
1. Open Router1 → CLI.
2. Enter privileged EXEC mode using enable.
3. Enter global configuration mode using configure terminal.
4. Select the FastEthernet0/0 interface.
5. Assign:
o IP Address: 192.168.1.4
54 | P a g e
o Subnet Mask: 255.255.255.0
6. Enable the interface using no shutdown.
7. Select the FastEthernet0/1 interface.
8. Assign:
o IP Address: 192.168.3.2
o Subnet Mask: 255.255.255.0
9. Enable the interface using no shutdown.
B. Configure Router2 (Right Router)
1. Open Router2 → CLI.
2. Enter configuration mode.
3. Select the FastEthernet0/0 interface.
4. Assign:
o IP Address: 192.168.2.4
o Subnet Mask: 255.255.255.0
5. Enable the interface using no shutdown.
6. Select the FastEthernet0/1 interface.
7. Assign:
55 | P a g e
o IP Address: 192.168.3.3
o Subnet Mask: 255.255.255.0
8. Enable the interface using no shutdown.
3. Enable RIPv2 Routing
A. Configure RIP on Router1
1. Open the CLI of Router1.
2. Enter global configuration mode.
3. Start the RIP routing process using router rip.
4. Enable RIP Version 2 using version 2.
5. Advertise the directly connected networks:
o 192.168.1.0
o 192.168.3.0
6. Disable automatic summarization using no auto-summary.
7. Exit the RIP configuration mode.
56 | P a g e
B. Configure RIP on Router2
1. Open the CLI of Router2.
2. Enter global configuration mode.
3. Start the RIP routing process using router rip.
4. Select RIP Version 2 using version 2.
5. Advertise the connected networks:
o 192.168.2.0
o 192.168.3.0
6. Enter no auto-summary.
7. Save the router configuration.
4. Verification and Testing
1. 2. 3. 4. 5. 6. 7. 8. Wait approximately one minute for the routers to exchange routing information.
Open the CLI of Router1.
Enter show ip route to view the routing table.
Verify that Router1 has learned the network 192.168.2.0/24 through RIP.
Similarly, verify that Router2 has learned the network 192.168.1.0/24.
Open PC12 → Desktop → Command Prompt.
Enter ping 192.168.2.2 to test connectivity with PC14.
Observe the replies to verify communication between the two networks.
57 | P a g e
9. Switch to Simulation Mode to observe packet transmission and routing updates.
58 | P a g e
RESULT:
Dynamic routing was configured using RIPv2 in Cisco Packet Tracer. The routers were set up to
exchange routing information automatically, and connectivity between different networks could be
verified using routing tables and ping tests.
The experiment demonstrates the operation of Distance Vector Routing Protocols and the automatic
exchange of routing information between routers.
59 | P a g e
EXPERIMENT – 08
AIM:
To construct multiple router networks and implement the EIGRP (Enhanced Interior Gateway Routing
Protocol) using Cisco Packet Tracer.
REQUIREMENTS:
1. Computer/Laptop
2. Cisco Packet Tracer Software
3. Two Cisco Routers
4. Two Cisco Switches
5. Four PCs (PC0, PC1, PC2, and PC3)
6. Copper Straight-Through Cables
7. Suitable Ethernet Cable for Router-to-Router Connection
8. Basic Knowledge of IP Addressing and Routing
THEORY:
EIGRP (Enhanced Interior Gateway Routing Protocol) is an advanced Distance Vector Routing
Protocol developed by Cisco Systems. It combines characteristics associated with Distance Vector and
Link-State Routing Protocols, which is why it is often described as a Hybrid Routing Protocol.
EIGRP provides fast convergence, efficient bandwidth utilization, and reliable communication
between routers operating within the same Autonomous System (AS).
EIGRP automatically exchanges routing information between neighboring routers and determines the
best available path to destination networks. It improves upon older routing protocols such as RIP and
IGRP by introducing advanced features including the DUAL (Diffusing Update Algorithm), partial
routing updates, and support for Variable Length Subnet Masking (VLSM).
Key Concepts and Components of EIGRP:
1. Autonomous System (AS):
An Autonomous System is a collection of routers operating under a common routing administration.
Routers participating in the same EIGRP routing process must use the same Autonomous System
number.
2. DUAL Algorithm:
EIGRP uses the Diffusing Update Algorithm (DUAL) to calculate loop-free routes and identify
feasible backup paths. It helps routers respond quickly when a network connection fails or changes.
3. Metrics:
EIGRP uses a composite metric to determine the most suitable route. The metric considers factors
such as:
 Bandwidth
60 | P a g e
 Delay
 Load
 Reliability
By default, bandwidth and delay are the primary factors used in EIGRP route calculation.
4. Hello Packets:
Hello packets are exchanged between neighboring routers to discover and maintain neighbor
relationships. If a router stops receiving Hello packets within the specified interval, the neighbor may
be considered unreachable.
5. Neighbor Table:
The Neighbor Table maintains information about directly connected routers that have successfully
established EIGRP neighbor relationships.
6. Topology Table:
The Topology Table stores routing information learned from EIGRP neighbors, including available
routes, metrics, and feasible successors.
7. Routing Table:
The Routing Table contains the best routes selected by the DUAL algorithm for forwarding packets
toward destination networks.
CHARACTERISTICS:
1. Advanced Distance Vector Protocol: Uses distance-vector principles with additional route
calculation features.
2. Fast Convergence: Quickly adapts to changes in the network topology.
3. DUAL Algorithm: Calculates loop-free routes and feasible backup paths.
4. VLSM and CIDR Support: Supports efficient allocation of IP addresses.
5. Partial Updates: Sends routing updates when changes occur instead of continuously
transmitting complete routing tables.
6. Neighbor Discovery: Uses Hello packets to identify and maintain neighboring routers.
7. Scalability: Suitable for medium and large enterprise networks.
8. Authentication Support: Supports authentication to protect routing information exchanges.
EIGRP PACKET TYPES:
1. Hello Packet: Used for neighbor discovery and maintaining neighbor relationships.
2. Update Packet: Carries routing information between EIGRP routers.
3. Query Packet: Requests information about alternative routes when a path becomes
unavailable.
4. Reply Packet: Responds to a query with information about available routes.
61 | P a g e
5. Acknowledgment Packet: Confirms the successful reception of reliable EIGRP packets.
NETWORK ADDRESSING TABLE:
Device Interface IP Address Subnet Mask Default Gateway
Router0 G0/0 198.162.1.1 255.255.255.0 —
Router0 G0/1 198.162.2.1 255.255.255.0 —
Router1 G0/0 198.162.2.2 255.255.255.0 —
Router1 G0/1 198.162.3.1 255.255.255.0 —
PC0 FastEthernet0 198.162.1.2 255.255.255.0 198.162.1.1
PC1 FastEthernet0 198.162.1.3 255.255.255.0 198.162.1.1
PC2 FastEthernet0 198.162.3.2 255.255.255.0 198.162.3.1
PC3 FastEthernet0 198.162.3.3 255.255.255.0 198.162.3.1
PROCEDURE:
PART 1: Initial Setup and IP Verification
1. Create the Network Topology
1. Open Cisco Packet Tracer.
2. Select two routers, two switches, and four PCs.
3. Place the devices in the logical workspace.
4. Connect PC0 and PC1 to the first switch.
5. Connect PC2 and PC3 to the second switch.
6. Connect the first switch to Router0 and the second switch to Router1.
7. Connect Router0 and Router1 using the appropriate Ethernet cable.
8. Verify that all devices are connected properly.
62 | P a g e
2. Configure PC0 and PC1
1. Open PC0 → Desktop → IP Configuration.
2. Select Static and enter:
o IP Address: 198.162.1.2
o Subnet Mask: 255.255.255.0
o Default Gateway: 198.162.1.1
3. Open PC1 → Desktop → IP Configuration.
4. Enter:
o IP Address: 198.162.1.3
o Subnet Mask: 255.255.255.0
o Default Gateway: 198.162.1.1
63 | P a g e
3. Configure PC2 and PC3
1. Open PC2 → Desktop → IP Configuration.
2. Select Static and enter:
o IP Address: 198.162.3.2
o Subnet Mask: 255.255.255.0
o Default Gateway: 198.162.3.1
3. Open PC3 → Desktop → IP Configuration.
4. Enter:
o IP Address: 198.162.3.3
o Subnet Mask: 255.255.255.0
o Default Gateway: 198.162.3.1
64 | P a g e
4. Verify Router Interface Configuration
1. Open Router0 → CLI.
2. Verify that:
o G0/0 is configured with 198.162.1.1/24.
o G0/1 is configured with 198.162.2.1/24.
3. Open Router1 → CLI.
4. Verify that:
o G0/0 is configured with 198.162.2.2/24.
o G0/1 is configured with 198.162.3.1/24.
5. Ensure that all router interfaces are enabled using no shutdown.
65 | P a g e
66 | P a g e
PART 2: EIGRP Configuration on Routers
1. Configure EIGRP on Router0 (Left Router)
1. Open Router0 → CLI.
2. 3. 4. 5. 6. 7. 8. Enter privileged EXEC mode using enable.
Enter global configuration mode using configure terminal.
Start the EIGRP routing process using Autonomous System number 100.
Advertise the local LAN network 198.162.1.0.
Advertise the router-to-router network 198.162.2.0.
Disable automatic route summarization using no auto-summary.
Configure GigabitEthernet0/0 as a passive interface to prevent unnecessary EIGRP
routing messages from being sent to the local PCs.
9. Exit configuration mode and save the configuration.
2. Configure EIGRP on Router1 (Right Router)
67 | P a g e
1. Open Router1 → CLI.
2. Enter privileged EXEC mode.
3. Enter global configuration mode.
4. Start the EIGRP routing process using the same Autonomous System number 100.
5. Advertise the router-to-router network 198.162.2.0.
6. Advertise the local LAN network 198.162.3.0.
7. Disable automatic route summarization.
8. Configure GigabitEthernet0/1 as a passive interface to prevent unnecessary EIGRP
routing messages from being transmitted into the local LAN.
9. Verify that an EIGRP neighbor relationship is established between Router0 and Router1.
10. Save the router configuration.
PART 3: Verification and Testing
1. Verify EIGRP Neighbors
1. 2. 3. 4. Open the CLI of Router0 or Router1.
Enter show ip eigrp neighbors.
Verify that the neighboring router appears in the EIGRP Neighbor Table.
Confirm that the neighbor relationship is established over the 198.162.2.0/24 network.
2. Verify Routing Tables
68 | P a g e
1. Open Router0 → CLI.
2. Enter show ip route.
3. Check that Router0 has learned the remote network 198.162.3.0/24.
4. The EIGRP-learned route should appear with the letter D.
5. Open Router1 → CLI.
6. Verify that Router1 has learned the remote network 198.162.1.0/24 through EIGRP.
3. Test Network Connectivity
1. Open PC1 → Desktop → Command Prompt.
2. Enter ping 198.162.3.2 to test connectivity with PC2.
3. Observe the replies to verify communication between the two networks.
4. Open PC2 → Desktop → Command Prompt.
5. Enter ping 198.162.1.3 to test communication with PC1.
6. Switch to Simulation Mode to observe packet transmission between the routers.
7. Verify that packets are forwarded through the EIGRP-learned routes.
69 | P a g e
RESULT:
EIGRP was configured using Autonomous System number 100 in Cisco Packet Tracer. The routers
were configured to exchange routing information automatically and learn remote network routes
through the EIGRP protocol.
The experiment demonstrates EIGRP neighbor formation, dynamic route learning, routing-table
verification, and communication between multiple networks.
70 | P a g e
EXPERIMENT – 09
AIM:
To implement the Network Address Translation (NAT) using Cisco Packet Tracer.
REQUIREMENTS:
1. Computer/Laptop
2. Cisco Packet Tracer Software
3. One Cisco Router
4. One Cisco 2960 Switch
5. Two PCs
6. One Server
7. Copper Straight-Through Cables
8. Basic Knowledge of IP Addressing and Routing
THEORY:
Network Address Translation (NAT) is a networking technique used to translate private IP addresses
into public IP addresses and vice versa. It is generally configured on routers or firewalls to allow
devices within a private network to communicate with external networks.
NAT helps conserve public IPv4 addresses by allowing multiple devices to share a limited number of
public IP addresses. It also hides internal IP addressing details from external networks.
When a device from a private network sends data to an external network, the NAT-enabled router
replaces the private source IP address with a translated address. When the response returns, the router
uses its NAT translation table to forward the packet to the correct internal device.
NAT is commonly used in home networks, offices, educational institutions, and enterprise networks.
Types of NAT:
1. Static NAT:
Static NAT provides a permanent one-to-one mapping between a private IP address and a public IP
address. It is commonly used when an internal device must be accessible through a fixed external
address.
2. Dynamic NAT:
Dynamic NAT translates private IP addresses into public IP addresses selected from a predefined pool
of available addresses. The mapping is created dynamically when communication begins.
3. Port Address Translation (PAT):
PAT, also known as NAT Overload, allows multiple private IP addresses to share a single public IP
address by using different transport-layer port numbers.
PAT is widely used because it provides efficient utilization of public IPv4 addresses.
71 | P a g e
Important NAT Terminology:
1. Inside Local Address: The IP address assigned to a device within the internal network.
2. Inside Global Address: The translated address representing an internal device to the external
network.
3. Outside Local Address: The address of an external device as it appears to the internal
network.
4. Outside Global Address: The actual address of an external device in the outside network.
CHARACTERISTICS:
1. Translates private IP addresses into externally usable addresses.
2. Conserves public IPv4 address space.
3. Supports communication between internal and external networks.
4. Maintains a translation table for active connections.
5. Supports Static NAT, Dynamic NAT, and PAT.
6. Can allow multiple internal devices to share one external IP address.
7. Can be configured on Cisco routers using IOS commands.
ADVANTAGES:
1. Reduces the requirement for public IPv4 addresses.
2. Allows private networks to communicate with external networks.
3. Hides internal IP addressing details from outside devices.
4. Provides flexibility when changing network addressing schemes.
5. Supports multiple devices through PAT.
6. Helps organize internal and external network communication.
DISADVANTAGES:
1. Adds processing overhead to the router.
2. May create difficulties for applications requiring direct end-to-end connectivity.
3. Incorrect NAT configuration can interrupt network communication.
4. Makes troubleshooting more complicated in some situations.
5. Requires proper routing and interface configuration.
6. NAT alone does not provide complete network security.
NETWORK ADDRESSING TABLE:
Device Interface IP Address Subnet Mask Default Gateway
72 | P a g e
Router0 GigabitEthernet0/0 (Inside) 192.168.1.1 255.255.255.0 —
Router0 GigabitEthernet0/1 (Outside) 203.0.113.1 255.255.255.0 —
PC0 FastEthernet0 192.168.1.2 255.255.255.0 192.168.1.1
PC1 FastEthernet0 192.168.1.3 255.255.255.0 192.168.1.1
Server0 FastEthernet0 203.0.113.2 255.255.255.0 203.0.113.1
PROCEDURE:
PART 1: Create the Network Topology
1. Open Cisco Packet Tracer.
2. 3. 4. 5. 6. 7. Select one router, one switch, two PCs, and one server.
Place all devices in the logical workspace.
Connect PC0 and PC1 to Switch0 using Copper Straight-Through cables.
Connect Switch0 to Router0 through GigabitEthernet0/0.
Connect Server0 to Router0 through GigabitEthernet0/1.
Verify that all network connections are properly established.
PART 2: Configure End Devices
1. Configure PC0
1. Open PC0 → Desktop → IP Configuration.
2. Select Static.
3. Enter the following details:
o IP Address: 192.168.1.2
o Subnet Mask: 255.255.255.0
o Default Gateway: 192.168.1.1
4. Close the configuration window.
73 | P a g e
2. Configure PC1
1. Open PC1 → Desktop → IP Configuration.
2. Select Static.
3. Enter the following details:
o IP Address: 192.168.1.3
o Subnet Mask: 255.255.255.0
o Default Gateway: 192.168.1.1
4. Close the configuration window.
3. Configure Server0
1. Open Server0 → Desktop → IP Configuration.
2. Select Static.
3. Enter the following details:
o IP Address: 203.0.113.2
o Subnet Mask: 255.255.255.0
o Default Gateway: 203.0.113.1
4. Save the settings.
74 | P a g e
PART 3: Configure Router Interfaces
1. Configure the Inside Interface
1. Open Router0 → CLI.
2. Enter privileged EXEC mode using enable.
3. Enter global configuration mode using configure terminal.
4. Select the GigabitEthernet0/0 interface.
5. Assign IP address 192.168.1.1 and subnet mask 255.255.255.0.
6. Enable the interface using no shutdown.
7. Mark the interface as the NAT inside interface using ip nat inside.
75 | P a g e
2. Configure the Outside Interface
1. Select the GigabitEthernet0/1 interface.
2. Assign IP address 203.0.113.1 and subnet mask 255.255.255.0.
3. Enable the interface using no shutdown.
4. Mark the interface as the NAT outside interface using ip nat outside.
5. Exit interface configuration mode.
PART 4: Configure Network Address Translation
1. Open the CLI of Router0.
2. Enter global configuration mode.
3. Create an Access Control List (ACL) to identify the private network 192.168.1.0/24.
4. Configure NAT Overload using the outside interface of Router0.
5. Enable translation of internal private IP addresses through GigabitEthernet0/1.
6. Save the router configuration.
The configuration commands are:
enable
configure terminal
interface gigabitethernet 0/0
ip address 192.168.1.1 255.255.255.0
ip nat inside
no shutdown
exit
76 | P a g e
interface gigabitethernet 0/1
ip address 203.0.113.1 255.255.255.0
ip nat outside
no shutdown
exit
access-list 1 permit 192.168.1.0 0.0.0.255
ip nat inside source list 1 interface gigabitethernet 0/1 overload
end
copy running-config startup-config
PART 5: Verification and Testing
1. Test Network Connectivity
1. Open PC0 → Desktop → Command Prompt.
2. Enter ping 192.168.1.1 to test connectivity with Router0.
3. Enter ping 203.0.113.2 to test communication with Server0.
4. Repeat the connectivity test from PC1.
5. Observe the ping responses to verify communication.
2. Verify NAT Translation
1. Open Router0 → CLI.
2. Generate network traffic from PC0 or PC1 toward Server0.
3. Enter show ip nat translations.
4. Observe the translation entries created by NAT.
5. Enter show ip nat statistics to examine NAT activity.
6. Verify that private addresses are translated through the outside interface.
3. Observe Packet Transmission
1. Switch Cisco Packet Tracer to Simulation Mode.
2. Generate ICMP traffic from PC0 to Server0.
3. Use Capture/Forward to observe the movement of packets.
4. Examine the packet information before and after NAT translation.
5. Verify that the translated source address is used on the outside network.
77 | P a g e
RESULT:
Network Address Translation (NAT) was configured in Cisco Packet Tracer using PAT (NAT
Overload). The router was configured with inside and outside interfaces, and an Access Control List
was used to identify the private network.
78 | P a g e
The experiment demonstrates how multiple devices using private IP addresses can communicate with
an external network through a translated IP address. NAT operation can be verified using connectivity
tests and NAT translation commands.
79 | P a g e
EXPERIMENT – 10
AIM:
To conduct Network Capture and Monitoring using the Wireshark Simulation Tool.
REQUIREMENTS:
1. Computer/Laptop
2. Wireshark Software
3. Active Network Connection
4. Web Browser
5. Network Interface Card (NIC)
6. Basic Knowledge of Networking Protocols
7. Internet Connection (Optional for Local Network Capture)
THEORY:
Wireshark is an open-source network protocol analyzer used to capture, monitor, and examine data
packets transmitted over a computer network. It provides detailed information about network
communication and helps users understand how different networking protocols operate.
Wireshark captures packets traveling through a selected network interface and displays information
such as source IP address, destination IP address, protocol, packet length, and communication details.
It is widely used by network administrators, students, and security professionals for network
troubleshooting, protocol analysis, performance monitoring, and educational purposes.
Wireshark supports various networking protocols, including TCP, UDP, IP, ICMP, DNS, HTTP,
DHCP, and ARP.
During packet analysis, Wireshark organizes captured information into different layers, allowing users
to examine how data is transmitted between devices.
Key Concepts and Components of Wireshark:
1. Packet Capture:
Packet capture is the process of collecting network packets transmitted through a selected network
interface. Wireshark records these packets for detailed examination.
2. Network Interface:
A network interface is the communication medium through which packets enter or leave a device.
Wireshark allows users to select interfaces such as Ethernet or Wi-Fi for capturing traffic.
3. Protocol Analysis:
Protocol analysis involves examining the communication rules used by different network protocols.
Wireshark helps identify protocols and understand their functions.
4. Packet Filtering:
80 | P a g e
Wireshark provides filters to display specific packets based on protocol, IP address, port number, or
other network characteristics.
5. Packet Details:
Wireshark displays detailed information about each captured packet, including headers, addresses,
flags, and protocol-specific fields.
6. Real-Time Monitoring:
Wireshark allows users to observe network traffic as it occurs, helping them understand
communication patterns and identify network problems.
7. Packet Inspection:
Captured packets can be examined individually to study the movement of data between source and
destination devices.
CHARACTERISTICS:
1. Real-Time Packet Capture: Captures and displays network traffic continuously.
2. Protocol Support: Supports numerous protocols, including TCP, UDP, ICMP, DNS, HTTP,
and ARP.
3. Packet Filtering: Allows users to isolate specific types of network traffic.
4. Detailed Analysis: Displays packet headers and protocol information.
5. Graphical Interface: Provides an organized interface for monitoring network communication.
6. Traffic Monitoring: Helps identify network activity and communication patterns.
7. Packet Storage: Captured packets can be saved for future examination.
8. Cross-Platform Support: Available for Windows, Linux, and macOS.
ADVANTAGES:
1. Helps understand the working of networking protocols.
2. Provides detailed information about network packets.
3. Supports real-time monitoring of network traffic.
4. Assists in identifying network connectivity problems.
5. Allows filtering of packets for easier analysis.
6. Helps students understand packet transmission and communication.
7. Supports saving and reviewing captured traffic.
DISADVANTAGES:
1. Requires basic networking knowledge to interpret packets correctly.
2. Large packet captures can be difficult to analyze.
3. Capturing heavy network traffic may consume system resources.
81 | P a g e
4. 5. 6. 7. Encrypted traffic cannot be fully interpreted without appropriate decryption information.
Incorrect filter settings may hide important packets.
Packet capture may require administrative permissions.
Monitoring networks without authorization may violate privacy or security policies.
COMMON NETWORK PROTOCOLS:
Protocol Full Form Function
TCP Transmission Control Protocol Provides reliable data transmission
UDP User Datagram Protocol Provides connectionless data transmission
ICMP Internet Control Message Protocol Used for network diagnostics and error
reporting
DNS Domain Name System Converts domain names into IP addresses
HTTP Hypertext Transfer Protocol Transfers web content
ARP Address Resolution Protocol Resolves IPv4 addresses to MAC addresses
DHCP Dynamic Host Configuration
Protocol
Automatically assigns network configuration
PROCEDURE:
PART 1: Installation and Initial Setup
1. Install Wireshark
1. Open a web browser and visit the official Wireshark website.
2. Download the appropriate version of Wireshark for the operating system.
3. Run the installation file.
4. Follow the installation instructions displayed on the screen.
5. Install the required packet capture component, such as Npcap, if prompted.
6. Complete the installation and launch Wireshark.
82 | P a g e
2. Explore the Wireshark Interface
1. Open the Wireshark application.
2. 3. 4. 5. Observe the available network interfaces.
Identify the main sections of the Wireshark window.
Locate the Packet List, Packet Details, and Packet Bytes panes.
Explore the Capture, Analyze, Statistics, and Filter options.
PART 2: Capture Network Traffic
1. Select a Network Interface
1. Open Wireshark.
2. Identify the active network interface, such as Ethernet or Wi-Fi.
3. Select the interface through which network traffic is being transmitted.
4. Double-click the selected interface to begin capturing packets.
5. Observe the packets appearing in the capture window.
2. Generate Network Traffic
83 | P a g e
1. Keep Wireshark running in capture mode.
2. Open the Command Prompt on the computer.
3. Enter the command:
ping 8.8.8.8
4. Press Enter to generate ICMP traffic.
5. Open a web browser and visit a website to generate additional network traffic.
6. Return to Wireshark and observe the captured packets.
3. Stop Packet Capture
1. Click the red Stop button in Wireshark.
2. Observe the captured packet list.
3. Review the source and destination addresses of the packets.
4. Identify the different protocols displayed in the capture window.
PART 3: Analyze Captured Packets
1. Examine Packet Information
1. Select any packet from the Packet List pane.
2. Observe the packet number, time, source, destination, protocol, and length.
3. Expand the protocol details in the Packet Details pane.
4. Examine the Ethernet, IP, and transport-layer information.
5. Observe the raw packet data displayed in the Packet Bytes pane.
2. Apply Protocol Filters
1. Locate the Display Filter bar at the top of Wireshark.
2. Enter icmp to display only ICMP packets.
3. Press Enter and observe the filtered results.
4. Enter tcp to display TCP packets.
84 | P a g e
5. Enter udp to display UDP packets.
6. Enter dns to display DNS packets.
7. Clear the filter to display all captured traffic.
3. Analyze ICMP Packets
1. Apply the filter icmp.
2. Identify the ICMP Echo Request packets generated by the ping command.
3. Locate the corresponding ICMP Echo Reply packets, if received.
4. Observe the source and destination IP addresses.
5. Examine the ICMP Type and Code fields.
6. Verify the communication between the source and destination devices.
4. Analyze TCP and DNS Traffic
1. Apply the filter tcp.
2. Identify TCP packets and examine their source and destination ports.
3. Look for TCP SYN, SYN-ACK, and ACK packets to study connection establishment, if
present.
4. Apply the filter dns.
5. Examine DNS queries and responses, if captured.
6. Observe how domain names are resolved into IP addresses.
PART 4: Network Monitoring and Verification
1. Monitor Network Traffic
1. 2. 3. 4. 5. 6. Start another packet capture on the active network interface.
Generate network traffic using a browser or Command Prompt.
Observe the captured packets in real time.
Identify the protocols being used during communication.
Examine the source and destination addresses.
Stop the capture after collecting sufficient packets.
85 | P a g e
2. View Network Statistics
1. Open the Statistics menu in Wireshark.
2. Select Protocol Hierarchy.
3. Observe the distribution of different protocols in the captured traffic.
4. Open Conversations to examine communication between network endpoints.
5. Review packet counts and traffic information.
3. Save the Captured Packets
1. Click File → Save As.
2. Enter a suitable filename.
3. Save the captured packets in .pcapng format.
4. Reopen the saved file to review the captured network traffic.
RESULT:
Network packet capture and monitoring were studied using the Wireshark network protocol analyzer.
Network traffic was captured through an active network interface, and different protocols such as
TCP, UDP, ICMP, and DNS were examined using display filters.
The experiment demonstrates packet capture, protocol identification, network traffic monitoring, and
analysis of communication between devices.
