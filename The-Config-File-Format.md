# The Config File

In order to make custom worlds, you will need to write a config file to inform holodeck about the worlds and agents you have made. The config file is written in json and this page will show you how it should be structured by walking through an example line by line. This is the basic example file:

    {  
       "name":"MyWorld",
       "platform":"Linux",
       "version":1.04,
       "path" : "LinuxNoEditor/Holodeck/Binaries/Linux/Holodeck",
       "maps":[  
           {  
              "name":"MazeWorld",
              "agents":[  
                 {  
                    "agent_name":"sphere0",
                    "agent_type":"DiscreteSphereAgent",
                    "sensors":[  
                       "PixelCamera",
                       "OrientationSensor",
                       "LocationSensor"
                    ]
                 }
              ],
              "window_width":1280,
              "window_height":720,
              "camera_width":256,
              "camera_height":256,
              "pre_start_steps":3
           }
        ]
    }

The first field is the name of the package. For custom worlds, this value is inconsequential.

`"name":"DefaultWorlds",`


The platform must be either "Win64" or "Linux"

`"platform":"Win64",`


The version denotes the package version and is also inconsequential for custom worlds.

`"version":1.04,`


The path field depends on the structure of the packaged project. 
If no changes have been made to its file structure, the given examples should work.
The path is also dependent on the operating system. 
* For Windows 64 bit: `"path" : "WindowsNoEditor\\Holodeck\\Binaries\\Win64\\Holodeck.exe",`
* For Linux : `"path" : "LinuxNoEditor/Holodeck/Binaries/Linux/Holodeck",`


The maps array contains a list of all available levels in the packaged binary.

`"maps":[`


The name of each map element must correspond exactly to the name of a level in the world

`"name":"MazeWorld",`


Each world has a list of agents that have been manually placed in the world in editor

`"agents":[ `


Each agent must have a unique name, which is given to them in editor

`"agent_name":"sphere0",`


Each agent must have a type and a list of all corresponding sensors. 
See the Usage section of the [ReadMe](https://github.com/BYU-PCCL/HolodeckPythonBinding/blob/master/README.md) for a list of available agent types and their corresponding sensors

    "agent_type":"DiscreteSphereAgent",
    "sensors":[ 
        "PixelCamera",
        "OrientationSensor",
        "LocationSensor"
    ]         


Following the agent definitions, each map has a series additional fields. The first of these are the default window width and height for the viewport (what you see).

    "window_width":1280,
    "window_height":720,

The camera_width and camera_height defines the size of the pixel camera (what the agent sees)

    "camera_width":256,
    "camera_height":256,

Finally, the pre_start_steps define the number of ticks that occur before the python bindings can interact with the world. This value should always be at least 3 to avoid rendering issues that corrupt pixel camera data

`"pre_start_steps":3`

Each world can contain multiple maps and each map can contain multiple agents. 


