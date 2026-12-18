# Corporate Network Infrastructure with OSPF

## Project overview

This project implements a corporate network infrastructure in Cisco Packet Tracer, with three Cisco 2911 routers connected in a triangular topology and configured with the OSPF (*Open Shortest Path First*) dynamic routing protocol.

The infrastructure includes IPv4 addressing, network segmentation, point-to-point links, and different network segments, including networks for the Help Desk, servers, and the IT team, as well as a wireless infrastructure.

Network services such as DHCP, DNS, web, and FTP were also configured.

OSPF was used to enable dynamic neighbor discovery, the exchange of routing information, and routing table updates among the routers.

## Network topology

The network uses three Cisco 2911 routers organized in a triangular topology, with point-to-point links and local networks distributed among the devices.

The topology image is available in the `evidence/` directory.

## Technologies and concepts used

- Cisco Packet Tracer
- Cisco 2911 routers
- OSPF dynamic routing protocol
- IPv4 addressing and subnetting
- Subnet masks and network addresses
- Point-to-point links
- LAN and WLAN networks
- DHCP, DNS, web, and FTP services
- Cisco IOS router configuration and validation

## OSPF validation

The routing protocol was validated using the following Cisco IOS commands:

- `show ip ospf neighbor`
- `show ip route`

The recorded results show that the three routers established OSPF adjacencies in the `FULL` state, identifying their respective neighbors.

The routing tables also show routes learned dynamically through OSPF, demonstrating the exchange of routing information among the devices.

The individual results for each router are documented in the `results/` directory.

## Repository structure

```
corporate-network-ospf/
|
|-- configurations/
|   |-- README.md
|   |-- RT_1.txt
|   |-- RT_2.txt
|   `-- RT_3.txt
|
|-- evidence/
|   |-- README.md
|   `-- topology.png
|
|-- results/
|   |-- README.md
|   |-- RT_1.txt
|   |-- RT_2.txt
|   `-- RT_3.txt
|
|-- .gitignore
|-- README.md
`-- corporate-network-ospf.pkt
```

## How to view the project

1. Download the `corporate-network-ospf.pkt` file available in this repository.
2. Open Cisco Packet Tracer.
3. Open the downloaded file.
4. Explore the topology, devices, and network infrastructure configurations.

## Academic context

This academic project was developed as a hands-on computer networking study activity, focusing on router configuration, IPv4 addressing, dynamic routing, and documentation of a corporate infrastructure.

**Note:** This project was developed as a study practice based on a video tutorial on building and configuring an OSPF network in Cisco Packet Tracer. This repository documents the implementation and validation performed during that practice.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
