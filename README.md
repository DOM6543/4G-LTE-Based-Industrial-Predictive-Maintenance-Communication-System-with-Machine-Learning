# Project 41 — Problem Definition and System Requirements

**Proposed Project Title:**

Design and Simulation of a 4G LTE-Based Industrial Predictive Maintenance Communication System with Machine Learning

**Project Category:** Telecommunications, Industrial IoT, Machine Learning and Network Simulation

**Implementation Approach:** Software-based simulation

**Team Size:** 6 Members

---

# 1. Problem Background

Industrial machines such as motors, pumps and compressors operate continuously in manufacturing environments. Their operating conditions can gradually deteriorate due to component wear, excessive temperature, abnormal torque and other mechanical or operational issues.

Unexpected machine failures can interrupt production, increase maintenance costs and affect operational efficiency.

Traditional maintenance approaches generally involve:
- Reactive maintenance: repairing equipment after failure.
- Preventive maintenance: performing maintenance at predetermined intervals.

Predictive maintenance offers another approach. It uses machine-condition information and data analysis to identify patterns associated with potential equipment failures before they occur.

However, collecting machine information is only one part of the problem. Industrial monitoring systems also require a reliable communication infrastructure to transfer machine data to a remote monitoring station.

This project investigates how a simulated 4G LTE communication network can support industrial machine monitoring and how machine learning can assist in identifying potential equipment failures.

# 2. Problem Statement

Industrial equipment requires continuous condition monitoring to identify abnormal operating behaviour and potential failures.

A monitoring system must collect machine-condition data, communicate the information to a remote monitoring server and analyse it to identify possible failure risks.

The communication system must also be evaluated under different network conditions, including varying traffic loads and communication delays.

Therefore, the problem addressed by this project is:

**To design and simulate a 4G LTE-based industrial monitoring communication system that transmits machine-condition information to a remote server, applies machine-learning techniques to identify potential equipment failures, and evaluates the reliability and performance of the communication network under varying operating conditions.**

# 3. Proposed Solution

The proposed system consists of four major components.

### A. Industrial Machine Data Generation

Create virtual industrial machines that generate or replay operating-condition measurements.

The initial machine parameters will include:
- Air temperature
- Process temperature
- Rotational speed
- Torque
- Tool wear

The UCI AI4I 2020 Predictive Maintenance Dataset will be considered as the initial machine-condition dataset.

### B. 4G LTE Communication Network

Develop a simulated LTE network consisting of:
- User Equipment (UE): represents the machine's cellular communication device.
- eNodeB: represents the LTE base station.
- Evolved Packet Core (EPC): represents the cellular core network.
- Remote server: receives the machine-condition information.

The network will transmit machine-monitoring packets from virtual machines to the remote server.

### C. Machine Learning-Based Predictive Maintenance

Develop a machine-learning model that analyses the received machine-condition measurements.

The initial objective is to classify machine operating conditions and identify observations associated with potential failure.

Decision Tree and Random Forest will be considered as initial algorithms.

### D. Remote Monitoring Dashboard

Develop a dashboard that presents:
- Machine identification.
- Current operating parameters.
- Predicted machine condition.
- Maintenance warnings.
- LTE communication status.
- Network performance statistics.

# 4. Project Objectives

The project aims to:

1. Understand the fundamentals of industrial machine-condition monitoring.
2. Understand the architecture and operation of 4G LTE networks.
3. Develop a simulated LTE communication environment.
4. Transmit industrial machine-monitoring data through the simulated network.
5. Develop a machine-learning model for machine-condition classification.
6. Integrate machine data, LTE communication and machine-learning components.
7. Evaluate network performance under different traffic conditions.
8. Investigate priority-based handling of critical maintenance alerts.
9. Visualise machine condition and network performance through a unified dashboard.

# 5. System Architecture

The proposed end-to-end architecture is:

Industrial Machine Simulation / Dataset
        |
        v
Machine Monitoring Data Generation
        |
        v
Virtual LTE User Equipment (UE)
        |
        v
LTE Base Station (eNodeB)
        |
        v
Evolved Packet Core (EPC)
        |
        v
Remote Monitoring Server
        |
        +----------------------+
        |                      |
        v                      v
Machine Learning Model    Network Statistics
        |                      |
        v                      |
Failure Risk Assessment       |
        |                      |
        +----------+-----------+
                   |
                   v
          Monitoring Dashboard
                   |
                   v
          Maintenance Alert

# 6. Functional Requirements

Functional requirements describe what the proposed system must do.

### FR-01: Machine Data Generation
The system shall generate or replay machine-condition data for virtual industrial machines.

### FR-02: Machine Identification
The system shall identify individual machines using unique machine identifiers.

### FR-03: Data Packet Formation
The system shall convert machine-condition measurements into a consistent data format suitable for transmission.

### FR-04: LTE Network Configuration
The system shall model a 4G LTE communication network containing virtual user equipment, an LTE base station and a core network.

### FR-05: Data Transmission
The system shall transmit machine-monitoring packets from virtual machine devices to a remote server through the simulated LTE network.

### FR-06: Data Reception
The remote server shall receive and process successfully delivered machine-monitoring information.

### FR-07: Machine Condition Prediction
The system shall apply a trained machine-learning model to received machine-condition measurements.

### FR-08: Failure Risk Identification
The system shall identify observations associated with potential machine failure and generate an appropriate warning.

### FR-09: Monitoring Dashboard
The system shall display machine information, operating conditions, AI predictions and communication statistics.

### FR-10: Network Performance Evaluation
The system shall measure end-to-end latency, throughput and packet delivery ratio under different simulation conditions.

### FR-11: Alert Prioritisation
The extended system shall investigate priority-based handling of critical maintenance messages and compare its performance with ordinary traffic handling.

# 7. Non-Functional Requirements

These describe the quality and constraints of the system.

### NFR-01: Software-Based Implementation
The project shall be implementable without requiring physical industrial machines, LTE modules or dedicated hardware.

### NFR-02: Modularity
Machine data generation, LTE simulation, machine learning and dashboard development shall be maintained as separate modules with defined interfaces.

### NFR-03: Scalability
The simulation architecture should allow additional virtual machines and network traffic sources to be introduced.

### NFR-04: Reproducibility
Experiments shall use documented configurations and repeatable test conditions.

### NFR-05: Data Consistency
All system components shall follow a common machine-data specification.

### NFR-06: Performance Measurement
The system shall produce measurable results that allow different communication scenarios to be compared.

### NFR-07: Maintainability
Source code, simulation configurations, datasets and experimental results shall be organised and documented.

### NFR-08: Explainability
The team shall be able to explain the operation of each major system component and the reasoning behind its outputs.

# 8. Hardware and Software Requirements

### Hardware Requirements

- Computers or laptops for development and simulation.
- Internet access for downloading software, dependencies and datasets.
- No physical LTE equipment is required.
- No physical industrial machines or sensors are required.

### Software Requirements

| Software / Library | Purpose |
|---|---|
| OMNeT++ | Network simulation |
| Simu5G | LTE/5G network modelling; LTE is our initial focus |
| Python | Machine data generation and processing |
| Jupyter Notebook | Data analysis and ML experiments |
| Pandas | Dataset processing |
| NumPy | Numerical operations |
| Scikit-learn | Machine learning |
| Matplotlib | Experimental visualisation |
| Streamlit | Monitoring dashboard |
| GitHub | Source-code management |

Software versions and compatibility shall be verified before finalising the development environment.

# 9. Performance Evaluation Requirements

The system shall be evaluated using two groups of measurements.

### A. Telecommunications Performance

| Metric | Purpose |
|---|---|
| End-to-end latency | Measure packet delivery delay |
| Throughput | Measure successfully delivered data per unit time |
| Packet Delivery Ratio | Measure the proportion of transmitted packets successfully received |
| Packet Loss Ratio | Measure unsuccessful packet delivery |
| Network Load | Investigate the effect of increasing communication traffic |

### B. Machine Learning Performance

| Metric | Purpose |
|---|---|
| Accuracy | Overall prediction correctness |
| Precision | Reliability of failure predictions |
| Recall | Ability to identify actual failure cases |
| F1-score | Balance between precision and recall |
| Confusion Matrix | Analyse correct and incorrect classifications |

The model shall be evaluated using separate training and testing data. The team shall account for class imbalance and avoid using failure labels as prediction inputs.

# 10. Project Scope

### Included in the Initial Project

- Software-based industrial machine simulation or dataset replay.
- Machine-condition data generation and processing.
- 4G LTE network simulation.
- Machine-to-server communication.
- Machine-learning-based condition classification.
- Remote monitoring dashboard.
- Network performance experiments.
- Comparison of ordinary and priority-based alert communication, if supported by the validated network model.

### Excluded from the Initial Project

- Physical industrial equipment deployment.
- Actual commercial 4G network connection.
- Physical LTE modem and SIM-card integration.
- Real-time industrial control.
- Automatic shutdown or control of industrial machinery.
- Deep learning and reinforcement learning.
- Commercial-grade predictive maintenance deployment.
- Exact remaining-useful-life estimation unless suitable temporal data and a validated method are added.

# 11. Expected Final Outcome

The expected outcome is a working software-based industrial predictive maintenance communication system.

The final demonstration shall show:

1. Virtual industrial machines generating operating-condition data.
2. Machine-monitoring data being transmitted through a simulated 4G LTE network.
3. A remote server receiving the transmitted information.
4. A trained machine-learning model identifying potential failure-related conditions.
5. A monitoring dashboard displaying machine conditions and maintenance warnings.
6. Network performance being measured under different traffic conditions.
7. A comparison of communication performance with and without priority-based maintenance alert handling, if implemented.

# 12. Project Success Criteria

The project shall be considered successful when:

- The industrial machine data source operates correctly.
- A functional LTE simulation is demonstrated.
- Machine-monitoring packets reach the remote server.
- The machine-learning model produces reproducible predictions on unseen test observations.
- The dashboard displays actual system outputs.
- Network performance measurements are collected and analysed.
- The complete system is demonstrated as an integrated pipeline.
- All six members can explain their respective components and the overall architecture.

**Final Engineering Objective:**

To demonstrate how industrial condition monitoring, cellular telecommunications and machine learning can be integrated into a software-based predictive maintenance system, while studying the fundamentals and evaluating the performance of each component.

---

**Document Status:** Initial project definition — subject to technical feasibility verification and team approval.
