

\# CampusNet-QoS

\## Integrated Campus Network Infrastructure with Reliable Communication and QoS Management



A software-based campus network simulation project designed to demonstrate reliable communication, network segmentation, routing, failover, and Quality of Service (QoS) management.



\---



\## 1. Project Overview



CampusNet-QoS simulates a structured campus network infrastructure using network emulation tools. The project focuses on improving communication reliability, managing network traffic, and maintaining connectivity during link failures.



The proposed network divides campus users into separate VLANs, implements routing between network segments, and applies QoS policies to prioritize important traffic.



The project uses a software-based environment, allowing network configurations and performance to be tested without requiring physical networking equipment.



\## 2. Objectives



\- Design a structured campus network topology.

\- Implement VLAN-based network segmentation.

\- Enable communication between different network segments.

\- Configure static routing.

\- Implement primary and backup communication paths.

\- Demonstrate link-failure detection and failover.

\- Apply QoS policies to prioritize critical network traffic.

\- Measure and compare network performance.

\- Evaluate reliability, latency, throughput, and packet loss.



\## 3. Technologies and Tools



| Technology | Purpose |

|---|---|

| Mininet | Network emulation |

| Open vSwitch | Software-defined switching |

| Linux `tc` | Traffic control and QoS configuration |

| iperf3 | Network performance testing |

| Python | Automation and scripting |

| Linux | Execution environment |



\## 4. Proposed Network Architecture



The proposed campus network consists of three logical departments.



| VLAN | Department | Subnet |

|---|---|---|

| VLAN 10 | Administration | 10.0.10.0/24 |

| VLAN 20 | Faculty | 10.0.20.0/24 |

| VLAN 30 | Students | 10.0.30.0/24 |



Each department operates in a separate logical network to improve organization and traffic management.



\### Architecture Diagram



```mermaid

flowchart TD

&#x20;   A\[Campus Core Network]

&#x20;   A --> B\[Administration - VLAN 10]

&#x20;   A --> C\[Faculty - VLAN 20]

&#x20;   A --> D\[Students - VLAN 30]



&#x20;   B --> E\[Administration Hosts]

&#x20;   C --> F\[Faculty Hosts]

&#x20;   D --> G\[Student Hosts]



&#x20;   A --> H\[Primary Communication Link]

&#x20;   A --> I\[Backup Communication Link]

```



\## 5. Key Features



\### 5.1 VLAN-Based Network Segmentation



The campus network is divided into separate logical networks for Administration, Faculty, and Students.



This helps organize network traffic and provides a foundation for managing communication between departments.



\### 5.2 Inter-VLAN Communication



Routing is configured to allow communication between different VLANs where required.



\### 5.3 Static Routing



Static routes are configured to define paths through which network traffic travels between different network segments.



\### 5.4 Reliable Communication and Failover



The network includes a primary communication path and a backup path.



When the primary path becomes unavailable, the backup path is intended to maintain communication between network segments.



\### 5.5 Quality of Service (QoS)



QoS policies are applied to prioritize selected network traffic.



Critical traffic receives higher priority than ordinary traffic to demonstrate how traffic management can improve network performance.



\### 5.6 Network Performance Monitoring



Network performance is evaluated using iperf3 and Linux traffic-control tools.



The evaluation focuses on:



\- Throughput

\- Latency

\- Packet loss

\- Network reliability

\- Performance under different traffic conditions



\## 6. Implementation Workflow



The project follows these implementation stages:



1\. Design the campus network topology.

2\. Create the network topology using Mininet.

3\. Configure Open vSwitch.

4\. Implement VLAN-based segmentation.

5\. Configure IP addressing and static routing.

6\. Establish primary and backup communication paths.

7\. Implement failover testing.

8\. Configure QoS policies using Linux `tc`.

9\. Generate network traffic using iperf3.

10\. Analyze and compare network performance.



\## 7. Testing and Evaluation



The network is evaluated through different test scenarios.



| Test Scenario | Evaluation |

|---|---|

| Basic Connectivity | Verify communication between hosts |

| VLAN Segmentation | Verify logical network separation |

| Inter-VLAN Routing | Verify communication between VLANs |

| Link Failure | Test backup path availability |

| QoS Configuration | Observe traffic prioritization |

| Performance Testing | Measure throughput, latency, and packet loss |



\*\*Note:\*\* Actual experimental results will be added after implementation and testing.



\## 8. Software Requirements



\- Linux operating system or a compatible Linux environment

\- Python 3

\- Mininet

\- Open vSwitch

\- iperf3

\- Linux traffic-control utilities (`tc`)



\### Installation (Ubuntu)



```bash

sudo apt update

sudo apt install mininet openvswitch-switch iperf3 iproute2 python3 -y

```



Verify the installations:



```bash

mn --version

iperf3 --version

python3 --version

```



\## 9. Project Structure



The repository is organized as follows:



```text

TEAM\_CNNP/

│

├── Project/

│   └── ABSTRACT.docx

│

├── README.md

│

├── topology/

│   └── campus\_topology.py

│

├── scripts/

│   ├── vlan\_config.py

│   ├── routing\_config.py

│   ├── qos\_config.py

│   └── failover\_test.py

│

├── results/

│   └── performance\_results/

│

└── docs/

&#x20;   └── architecture.md

```



\*The structure represents the planned organization of project files. Additional files will be added as implementation progresses.\*



\## 10. Expected Outcomes



The project aims to demonstrate:



\- Successful communication between campus network segments.

\- Effective logical network segmentation.

\- Reliable communication through backup paths.

\- Improved traffic management through QoS policies.

\- Measurable network performance under different conditions.

\- Better understanding of campus network infrastructure and reliability.



\## 11. Future Enhancements



\- Dynamic routing implementation.

\- Automated network monitoring.

\- Advanced QoS scheduling techniques.

\- Network traffic visualization.

\- Performance analysis dashboards.

\- More comprehensive failover mechanisms.



\## 12. Project Team



| Name | Role |

|---|---|

| Noor Ul Huda | Team Member |

| P. Mokshitha | Team Member |

| P. Jaahnavi | Team Member |



\*\*Project Guide:\*\* E. Soumya



\*\*Institution:\*\* KLH



\## 13. Conclusion



CampusNet-QoS demonstrates the design and implementation of a reliable campus network infrastructure using software-based network emulation.



By combining network segmentation, routing, failover mechanisms, and QoS policies, the project aims to provide a practical understanding of reliable communication and network performance management.



\---



\*\*Project:\*\* Integrated Campus Network Infrastructure with Reliable Communication and QoS Management



\*\*Repository:\*\* TEAM\_CNNP



