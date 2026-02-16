# NFV Service Function Chaining (SFC) Project - Gi-LAN Use Case

This repository implements a realistic **Gi-LAN Service Chain** using TOSCA for orchestration and P4 for data plane programmability. It demonstrates the transition from high-level Intent to low-level network configuration.

## Project Architecture

- **Service Chain**: `Probe` -> `TCP Optimizer (TCO)` -> `Firewall`
- **Orchestration**: TOSCA (ETSI SOL001 compliant)
- **Data Plane**: P4 Programmable Switches (BMv2)

## Repository Structure

### 1. Orchestration (Definitions/)
Contains the TOSCA descriptors derived from the **ADE Training Atelier**:
- `Gi-LAN-NSD.yaml`: Defines the Network Service topology and VNF forwarding paths.
- `Firewall-VNFD.yaml`: Descriptor for the Firewall VNF, including **instantiation levels**.

### 2. Data Plane (DataPlane/)
Contains P4 programs utilized in the **SDN Labs**:
- `tunneling.p4`: Implements the custom tunneling logic (MyTunnel) to enforce the Service Function Chain forwarding between nodes.

### 3. Lifecycle Management (Policies/)
Defines **Day 2 Operations**:
- `scaling_rules.yaml`: Extraction of the auto-scaling policies defined in the VNFDs to support dynamic load adaptation.

## Usage
This package is designed to be onboarded onto an NFV Orchestrator (like ONAP or Tacker) to instantiate the Gi-LAN service.