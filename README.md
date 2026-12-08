*This project has been created as part of the 42 curriculum by mel-badd.*

# NetPractice

## Description
NetPractice is a networking exercise made of 10 levels. Each level shows a small network (hosts, switches, routers, and the internet) that does not work. The goal is to configure it correctly so that every required connection works.

The exercise covers TCP/IP addressing basics:
* **IP addresses** and **subnet masks**, in dotted (`255.255.255.0`) and CIDR (`/24`) notation
* **Network ranges:** network address, broadcast address, and usable host addresses
* **Subnetting:** splitting a range into smaller, non-overlapping networks
* **Routing:** default gateways, route destinations, and next hops
* **Public vs private addresses:** private ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) cannot be routed on the internet

## Contents
Each `levelN.json` file is the exported configuration (interfaces and routes) that solves level `N`.

```
.
├── level1.json
├── level2.json
├── ...
└── level10.json
```

## Instructions
1. Open the NetPractice training interface (`index.html` from the project archive provided by 42) in a web browser.
2. Enter your login and start the training.
3. Open a level, then use **Load** to import the matching `levelN.json` file.
4. Click **Check again** to confirm that every goal is reached.

## Key ideas
* Two interfaces on the same network must share the same mask and network address, and have different host addresses.
* The network and broadcast addresses of a range can't be assigned to a host.
* A host needs a route (or a `default` route) whose gateway is on its own network to reach other networks.
* A router forwards a packet only if it has a route to the destination network.

## Resources
* [RFC 1918: Address Allocation for Private Internets](https://datatracker.ietf.org/doc/html/rfc1918)
* [RFC 4632: Classless Inter-domain Routing (CIDR)](https://datatracker.ietf.org/doc/html/rfc4632)
* [Subnet calculator](https://www.subnet-calculator.com/)
