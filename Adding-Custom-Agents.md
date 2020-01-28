# WORK IN PROGRESS

### Fair Warning:

Adding custom agents in holodeck is not for the faint of heart.

If you just want a variation on an agent, it might be best to modify an existing agent and swap out the mesh or modify its behavior.

## Overview

You will need to modify both [holodeck-engine](https://github.com/BYU-PCCL/holodeck-engine) and [holodeck](https://github.com/BYU-PCCL/holodeck). Be sure to have both of those set up and ready for development (see [Onboarding](https://github.com/BYU-PCCL/holodeck/wiki/Holodeck-Onboarding)).

#### `holodeck` changes
- Subclass `HolodeckAgent`, implement:
  - `agent_type`
  - `control_schemes`
  - `__repr__`
  - `__act__`
- Create identifiers for control schemes (`ControlSchemes` class)
- Add type key to `AgentDefinition` (maps agent name, ie `"SphereAgent"`, to the class)

 