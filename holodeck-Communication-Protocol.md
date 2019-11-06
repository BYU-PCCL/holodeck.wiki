In this wiki page, I explain how the two halves of holodeck
([`holodeck`](https://github.com/BYU-PCCL/holodeck) and
 [`holodeck-engine`](https://github.com/BYU-PCCL/holodeck-engine)) communicate.

This page is based off [these slides](protocol/protocol.pptx).


### Prerequisite Reading
Brush up on [semaphores](https://en.wikipedia.org/wiki/Semaphore_(programming))
and [shared memory](https://en.wikipedia.org/wiki/Shared_memory).

## The Two Halves of holodeck
What we call "holodeck" is actually two seperate projects and git repositories.

### `holodeck`
- Known as:
  - "python side"
  - "client"
    - but initializes the "server"
- Is a pip-installable python package
- User interacts with this exclusively
- Mostly shuffles information to and from the engine
- Responsible for initializing the engine and training scenarios

### `holodeck-engine`
- Known as:
  - "c++ side"
  - "engine"
- Unreal Engine project (`.uproject`)
- Compiled binaries are downloaded and installed by holodeck package
- Requires Unreal Developer account to install Unreal Editor and build/package 
  (see https://www.unrealengine.com/)
- 

## Simple Usage Example

In this walkthrough, we are going to explain what communication between 
`holodeck` and `holodeck-engine` needs to happen to make this example work:

```python

import holodeck

# (1). start up the engine
env = holodeck.make("UrbanCity-MaxDistance")

for i in range(10):
  # intitialize the level and the main agent inside of it
  env.reset()

  # prepare a command to be sent to the main agent
  command = [0, 0, 2, 1000]
  for _ in range(1000):
    # (2). send the command to the agent, step the simulation, and return
    #      information from the engine
    state, reward, terminal, _ = env.step(command)

```

## Part 1: `holodeck.make()`

The `holodeck.make()` function is mostly a helper function to instantiate a
`HolodeckEnvironment` object. `.make()` loads a configuration file and passes
the appropriate paramaters to the `__init__()` of `HolodeckEnvironment`.

The `__init__()` function does three main things:

1. Starts `holodeck-engine` process and tells it the minimum it needs to load
2. Creates HolodeckClient instance
   - Creates synchronization semaphores
   - Provides malloc() function for allocating shared memory on the client
    - Sensors, agents, etc use this function
3. Instantiates agents, sensors, which use malloc() to allocate buffers

### Creating Loading Semaphore

A "loading semaphore" is created by the client and signaled by the engine.

After starting the server process, the client will wait for the server to 
signal it so that the client knows the server has initialized.

![first diagram](protocol/loading-1.svg)

### Starting Subprocess

Next, client will create the engine subprocess. It will pass a UUID on the
engine's command line that will be used to create unique semaphore names.

![](protocol/loading-2.svg)

#### A note on UUIDs
The names for semaphores and shared memory (eg  `/HOLODECK_LOADING_SEM`) are 
global for all processes in the entire operating system.

To avoid collisions between different instances of holodeck, `holodeck.make()`
generates a UUID for each environment it makes and sends it to the engine as 
command line argument, eg

`holodeck.exe --HolodeckUUID=8ac7059c-fb71-48fb-a0b1-a1ea8a4c6c10`

The UUID is appended to semaphore/shared memory names to allow multiple 
instances to run, eg

`/HOLODECK_LOADING_SEM8ac7059c-fb71-48fb-a0b1-a1ea8a4c6c10`

If no `--HolodeckUUID` is provided, it defaults to `""`
This proves very useful for debugging.

### Waiting for engine to load

Now that the engine is initializing itself, the client waits on the 
`/HOLODECK_LOADING_SEM`.

![](protocol/loading-3.svg)

### Engine is done loading

Once the engine finishes loading, the engine will wait on another semaphore 
while the client does more stuff.

![](protocol/loading-4.svg)

At this point, the client spawns agents, sensors, tasks, by sending a series of
commands.

This isn’t covered in this page, but for our purposes, the important part is 
that each agent and sensor allocates shared memory buffers to allow 
communication between the engine and the client.

### Main Synchronization Semaphores

