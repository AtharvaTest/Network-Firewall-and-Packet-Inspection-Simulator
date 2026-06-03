# Network Firewall and Packet Inspection Simulator

A full-stack network security simulator that models real-world packet transmission, packet inspection, and firewall rule enforcement using Ethernet, IPv4, and TCP protocols.

The project was developed to demonstrate how software firewalls analyze network packets and apply inbound/outbound security policies before allowing communication between machines.

## Demo

🎥 Demo Video: https://youtu.be/SQL4VmFA7DY?si=xQ0untcbr7pXm34B

## Overview

In modern networks, every communication between devices is performed through packets that contain multiple protocol headers. Firewalls inspect these packets and determine whether traffic should be allowed or blocked based on predefined security rules.

This project simulates that process by:

* Creating virtual machines
* Generating network packets
* Building Ethernet, IP, and TCP headers
* Applying inbound and outbound firewall rules
* Inspecting packets
* Allowing or rejecting traffic
* Visualizing communication between machines

The goal is to provide a practical understanding of packet filtering, firewall operation, and TCP/IP networking concepts.

---

## Key Features

### Machine Management

* Create virtual machines
* Assign MAC addresses
* Assign IP addresses
* Assign network ports
* Store machine information in MongoDB

### Packet Generation

Generate network packets by constructing:

#### Ethernet Header

Contains:

* Source MAC Address
* Destination MAC Address
* EtherType

#### IPv4 Header

Contains:

* Version
* Header Length
* Total Length
* TTL
* Protocol Type
* Source IP Address
* Destination IP Address

#### TCP Header

Contains:

* Source Port
* Destination Port
* Sequence Number
* Acknowledgment Number
* Window Size
* Checksum

### Firewall Configuration

Configure:

#### Inbound Rules

Control incoming traffic.

Examples:

* Allow traffic from specific IPs
* Block traffic from specific IPs
* Allow traffic on specific ports
* Reject traffic on specific ports

#### Outbound Rules

Control outgoing traffic.

Examples:

* Allow access to selected destinations
* Restrict communication to specific ports
* Block unwanted network connections

### Packet Inspection Engine

The firewall engine:

1. Receives generated packets
2. Extracts packet information
3. Identifies source and destination endpoints
4. Matches packet attributes against configured rules
5. Applies firewall policies
6. Returns:

* Accepted
* Rejected

### Traffic Monitoring

Displays:

* Source machine
* Destination machine
* Source IP
* Destination IP
* Source Port
* Destination Port
* Packet Content
* Firewall Decision

---

## Architecture

```text
+-------------------+
|   React Frontend  |
+---------+---------+
          |
          v
+-------------------+
|    Flask APIs     |
+---------+---------+
          |
          v
+-------------------+
| Packet Generator  |
+---------+---------+
          |
          v
+-------------------+
| Firewall Engine   |
+---------+---------+
          |
          v
+-------------------+
| Rule Validation   |
+---------+---------+
          |
          v
+-------------------+
| Allow / Reject    |
+---------+---------+
          |
          v
+-------------------+
|    MongoDB        |
+-------------------+
```

---

## Technology Stack

### Frontend

* React.js
* CSS
* JavaScript

### Backend

* Python
* Flask
* Flask-CORS

### Database

* MongoDB
* PyMongo

### Networking Concepts

* TCP/IP
* Ethernet Frames
* IPv4 Packet Structure
* TCP Header Structure
* Packet Filtering
* Firewall Policies
* Access Control
* Network Security

---

## Sample Workflow

### Step 1

Create two virtual machines.

Machine A

* MAC: AA:BB:CC:DD:EE:01
* IP: 192.168.1.10
* Port: 8080

Machine B

* MAC: AA:BB:CC:DD:EE:02
* IP: 192.168.1.20
* Port: 80

### Step 2

Configure firewall rules.

Example:

* Allow 192.168.1.20:80
* Reject 10.0.0.5:22

### Step 3

Generate packet.

The system creates:

Ethernet Header + IP Header + TCP Header + Payload

### Step 4

Send packet to firewall engine.

### Step 5

Firewall inspects packet.

### Step 6

Traffic is either:

* Accepted
* Rejected

---

## Learning Outcomes

This project demonstrates practical understanding of:

* Computer Networks
* TCP/IP Protocol Suite
* Network Packet Structures
* Packet Processing
* Firewall Design
* Network Security Principles
* Rule-Based Access Control
* Backend API Development
* Database Integration

---

## Potential Future Enhancements

* Stateful Firewall Support
* CIDR-Based Rule Matching
* UDP Packet Inspection
* Deep Packet Inspection (DPI)
* Intrusion Detection System (IDS)
* Real Packet Capture using Scapy
* Attack Detection (Port Scan, SYN Flood)
* Firewall Logging Dashboard
* Network Traffic Analytics
* Role-Based Access Control

---

## Use Cases

* Network Security Education
* Cybersecurity Demonstrations
* Firewall Concepts Visualization
* Computer Networks Learning
* Academic Projects
* Security Research Prototypes

---

## Author

Atharva Mangesh Wagh

Computer Engineering Student

Interested in:

* Cybersecurity
* Network Security
* Cloud Infrastructure
* Distributed Systems
* Artificial Intelligence

---

## License

This project is licensed under the MIT License.
