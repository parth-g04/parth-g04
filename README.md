# Parth Gupta

I build backend systems in Java and Go. My favourite way to test them is to interrupt a write, stop a worker or replay a request and see what survives.

I'm a third-year Computer Science and Engineering student at Ramdeobaba University, Nagpur (2024–2028), with a **9.94/10 CGPA through Semester 5**. I'm looking for a **2027 internship** in backend, infrastructure or data engineering.

[Portfolio and interactive Raft demo](https://parth-g04.github.io/) · [Résumé](https://parth-g04.github.io/resume.pdf) · [LinkedIn](https://www.linkedin.com/in/parth-gupta-b33028321) · [Email](mailto:parthg0504@gmail.com)

## Selected work

### [J-Raft](https://github.com/parth-g04/JRAFT) · Java 21, TCP, Docker

What happens to writes when the leader disappears? I stopped the leader of a three-node key-value store under load. After recovery, all three nodes reached commit index 1,579. Porcupine checked the recorded history of 2,649 operations for linearizability.

### [PayFlow](https://github.com/parth-g04/payflow) · Java, Spring Boot, PostgreSQL, Redis, Kafka

I built payment routing with idempotent requests and a double-entry ledger, then simulated a gateway outage. Across 50,000 attempts per strategy, Thompson sampling achieved 87.41% authorization success versus 78.45% for round robin.

### [FlowForge](https://github.com/parth-g04/flowforge) · TypeScript, Node.js, PostgreSQL, React

An approval worker can crash after calling an HR service but before recording success. I tested this failure with a mock service, retry keys and expiring task leases. All 187 tests passed across the engine, API, validation and mock service.

## More projects

| Repository | What I tested |
| --- | --- |
| [StreamLake](https://github.com/parth-g04/streamlake) | Whether replaying old PostgreSQL events through Kafka and Spark could restore deleted orders in Iceberg. All 64 local tests passed. |
| [SwiftDispatch](https://github.com/parth-g04/swiftdispatch) | In a 400-driver simulation, batch matching assigned more orders within a minute than greedy ETA (44.05% vs 37.04%), but estimated pickups took 17 seconds longer on average. |
| [BidStream](https://github.com/parth-g04/bidstream) | A Go ad exchange with bidder deadlines and Redis budget pacing. In a simulated day across three campaigns, the largest pacing error was 1.17% of daily budget. |
| [ClusterDoctor](https://github.com/parth-g04/clusterdoctor) | Ranked likely causes using Linux eBPF signals and service dependencies. The expected host and cause ranked first in ten constructed scenarios. |
| [InsightPilot](https://github.com/parth-g04/insightpilot) | Tested a natural-language SQL assistant on 771,927 synthetic prescription records in DuckDB. It declined a profit question when cost data was missing. |
| [Deep Packet Inspection Engine](https://github.com/parth-g04/Deep_Packet_Analyser) | Compared Java packet parsers on one 42,240-packet capture. One thread processed 61,758 packets/s versus 34,034 with multiple workers. |
| [XShield](https://github.com/parth-g04/XShield) | Destination port alone predicted every label in the TQH-C2 benchmark. I tested how well traffic classifiers transferred across testbeds. |

## Research

**Machine learning research · Collaborative project with IIT Bombay · 2026**

I led the generative augmentation stage for drone imagery. I used PyTorch and FLUX.1 Kontext to vary weather and lighting in 3D Gaussian Splatting renders, then established a MEt3R consistency baseline across five adjacent camera pairs.

**[Computer Vision Intern](https://github.com/parth-g04/night-wildlife) · Ramdeobaba University · 4–20 December 2026**

In faculty-supervised research on NVIDIA DGX, I evaluated YOLOv8m on nighttime Snapshot Serengeti camera-trap images. Nighttime test mAP@50 was 48.57% with daytime training data, 51.63% after adding simulated night images and 89.51% after adding real night images. These preliminary runs used one seed and unequal training set sizes.

## Beyond code

I'm Vice President of RBU's Entrepreneurship and Innovation Cell, Publicity Co-Lead for the CSE Society and co-editor of its technical magazine. I've also solved [250+ problems on LeetCode](https://leetcode.com/u/Parth_g04/).
