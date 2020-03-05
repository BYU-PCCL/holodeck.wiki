# WORK IN PROGRESS

### Fair Warning:

Adding custom agents in holodeck is not for the faint of heart.

If you just want a variation on an agent, it might be best to modify an existing
agent and swap out the mesh or modify its behavior.

## Overview

You will need to modify both [holodeck-engine](https://github.com/BYU-PCCL/holodeck-engine)
and [holodeck](https://github.com/BYU-PCCL/holodeck). Be sure to have both of
those set up and ready for development (see [Onboarding](https://github.com/BYU-PCCL/holodeck/wiki/Holodeck-Onboarding)).

Particularly, follow
 - [Building Holodeck Engine](https://github.com/BYU-PCCL/holodeck/wiki/Building-Holodeck-Engine)
 - [Developing `holodeck` package](https://github.com/BYU-PCCL/holodeck/wiki/Developing-%60holodeck%60-package)

During this tutorial we will make a "TeapotAgent". It is assumed that you will
be **using Windows**. While not impossible in Linux, it's harder to get
debuggers and an IDE set up. When working on the engine we primarily use
Windows.

#### `holodeck` changes
- Subclass `HolodeckAgent`, implement:
  - `agent_type`
  - `control_schemes`
  - `__repr__`
  - `__act__`
- Create identifiers for control schemes (`ControlSchemes` class)
- Add type key to `AgentDefinition` (maps agent name, ie `"SphereAgent"`, to the class)

 ## Part 0: Validating Dev Setup

 Let's make sure that you're ready to build holodeck. 

Open `holodeck.uproject` from `holodeck-engine`. It may tell you that it needs 
to rebuild, allow it to. The Unreal Editor should open and 
[show the example level](images/editor.png). 

Right click on `holodeck.uproject` and select "Generate Visual Studio Project 
Files". Opoen `Holodeck.sln`, Visual Studio (not VSCode!) should load. Build it
to make sure that Visual Studio can build it too.

