
# CampusNet-QoS
### Integrated Campus Network Infrastructure with Reliable Communication and QoS Management

A software-based campus network simulation project focused on reliable communication, network segmentation, routing, failover mechanisms, and Quality of Service (QoS) management.

---

## 1. Project Overview

CampusNet-QoS aims to design and simulate a reliable campus network infrastructure using network emulation tools.

The project focuses on:

- Organizing campus users into separate VLANs.
- Enabling communication between network segments.
- Implementing static routing.
- Maintaining connectivity through backup communication paths.
- Prioritizing critical network traffic using QoS.
- Evaluating network performance under different conditions.

The proposed infrastructure is implemented in a software-based environment without requiring physical networking equipment.

## 2. Project Objectives

- Design a structured campus network topology.
- Implement VLAN-based network segmentation.
- Enable inter-VLAN communication.
- Configure static routing.
- Establish primary and backup communication paths.
- Demonstrate link-failure detection and failover.
- Apply QoS policies for traffic prioritization.
- Measure throughput, latency, and packet loss.
- Compare network performance under different conditions.

## 3. Technologies and Tools

| Technology | Purpose |
|---|---|
| Mininet | Network topology emulation |
| Open vSwitch | Software-defined switching |
| Linux `tc` | Traffic control and QoS configuration |
| iperf3 | Network performance testing |
| Python | Automation and scripting |
| Linux | Execution environment |

## 4. Proposed Network Architecture

The proposed campus network is divided into three logical departments.

| VLAN ID | Department | Network Subnet |
|---|---|---|
| VLAN 10 | Administration | `10.0.10.0/24` |
| VLAN 20 | Faculty | `10.0.20.0/24` |
| VLAN 30 | Students | `10.0.30.0/24` |

Each department operates in a separate logical network to improve network organization and traffic management.

### Network Architecture Diagram

```mermaid
flowchart TD
    A["Campus Core Network"]
    A --> B["Administration - VLAN 10"]
    A --> C["Faculty - VLAN 20"]
    A --> D["Students - VLAN 30"]

    B --> E["Administration Hosts"]
    C --> F["Faculty Hosts"]
    D --> G["Student Hosts"]

    A --> H["Primary Communication Path"]
    A --> I["Backup Communication Path"]
```

## 5. Key Features

### 5.1 VLAN-Based Network Segmentation

The campus network is divided into separate logical networks for Administration, Faculty, and Students.

This provides an organized network structure and helps manage communication between departments.

### 5.2 Inter-VLAN Communication

Routing is configured to enable communication between different VLANs wherever required.

### 5.3 Static Routing

Static routes are configured to define the paths through which network traffic travels between different network segments.

### 5.4 Reliable Communication and Failover

The network incorporates primary and backup communication paths.

When the primary path becomes unavailable, the backup path is intended to maintain network connectivity.

### 5.5 Quality of Service (QoS)

QoS policies are applied to prioritize selected network traffic.

Critical traffic receives higher priority than ordinary traffic to demonstrate effective traffic management.

### 5.6 Network Performance Monitoring

Network performance is evaluated using iperf3 and Linux traffic-control utilities.

The evaluation focuses on:

- Throughput
- Latency
- Packet loss
- Network reliability
- Performance under different traffic conditions

## 6. Implementation Workflow

The project follows these implementation stages:

1. Design the campus network topology.
2. Create the network topology using Mininet.
3. Configure Open vSwitch.
4. Implement VLAN-based segmentation.
5. Configure IP addressing and static routing.
6. Establish primary and backup communication paths.
7. Implement failover testing.
8. Configure QoS policies using Linux `tc`.
9. Generate network traffic using iperf3.
10. Analyze and compare network performance.

## 7. Testing and Evaluation

The network will be evaluated through the following test scenarios.

| Test Scenario | Evaluation |
|---|---|
| Basic Connectivity | Verify communication between hosts |
| VLAN Segmentation | Verify logical network separation |
| Inter-VLAN Routing | Verify communication between VLANs |
| Link Failure | Test backup path availability |
| QoS Configuration | Observe traffic prioritization |
| Performance Testing | Measure throughput, latency, and packet loss |

**Note:** Experimental results will be added after implementation and testing.

## 8. Software Requirements

The following software and tools are required:

- Linux operating system or compatible Linux environment
- Python 3
- Mininet
- Open vSwitch
- iperf3
- Linux traffic-control utilities (`tc`)

### Installation on Ubuntu

Update the package list:

```bash
sudo apt update
```

Install the required tools:

```bash
sudo apt install mininet openvswitch-switch iperf3 iproute2 python3 -y
```

Verify the installations:

```bash
mn --version
iperf3 --version
python3 --version
```

## 9. Project Structure

The planned repository structure is:

```text
TEAM_CNNP/
│
├── Project/
│   └── ABSTRACT.docx
│
├── README.md
│
├── topology/
│   └── campus_topology.py
│
├── scripts/
│   ├── vlan_config.py
│   ├── routing_config.py
│   ├── qos_config.py
│   └── failover_test.py
│
├── results/
│   └── performance_results/
│
└── docs/
    └── architecture.md
```

*The structure represents the planned organization of project files. Additional files will be added as implementation progresses.*

## 10. Expected Outcomes

The project aims to demonstrate:

- Successful communication between campus network segments.
- Effective logical network segmentation.
- Reliable communication through backup paths.
- Traffic prioritization through QoS policies.
- Measurable network performance under different conditions.
- Practical understanding of campus network infrastructure and reliability.

## 11. Future Enhancements

- Dynamic routing implementation.
- Automated network monitoring.
- Advanced QoS scheduling techniques.
- Network traffic visualization.
- Performance analysis dashboards.
- More comprehensive failover mechanisms.

## 12. Project Team

| Name | Role |
|---|---|
| Noor Ul Huda | Team Member |
| P. Mokshitha | Team Member |
| P. Jaahnavi | Team Member |

**Project Guide:** E. Soumya

**Institution:** KLH

## 13. Conclusion

CampusNet-QoS demonstrates the design and implementation of a reliable campus network infrastructure using software-based network emulation.

By combining network segmentation, routing, failover mechanisms, and QoS policies, the project aims to provide practical insights into reliable communication and network performance management.

---

**Project Title:** Integrated Campus Network Infrastructure with Reliable Communication and QoS Management

**Repository:** TEAM_CNNP
