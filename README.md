# Coordination System - Gautam Girotra

## Overview
This project implements a **multi-agent coordination framework for disaster resource allocation**.  
Multiple autonomous agents — Medical, Fire, and Logistics — operate within a shared environment that simulates crisis sites.  
Agents make independent decisions, negotiate over limited shared resources, and execute actions in real time.

### Objectives
- Allocate limited resources (ambulances, fire trucks, supply trucks) efficiently.
- Model realistic negotiation between agents with competing goals.
- Observe emergent coordination patterns in repeated interactions.

### Features
- **Simulation Environment**: DisasterEnvironment with urgency and people in danger at each site.
- **Tool Interface**: RequestResourceTool for controlled access to resources.
- **Negotiation Protocol**: Multi-round conflict resolution with possible fallback assignment.
- **Emergent Behavior**: Unplanned cooperation or resource division patterns arise from local decision making.

### How to Run
cd implementation

python main_simulation.py
