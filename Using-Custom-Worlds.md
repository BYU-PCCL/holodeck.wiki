If you have built a custom Unreal world using the [Holodeck backend](https://github.com/BYU-PCCL/Holodeck) you can now follow this tutorial to use it for training agents from the python bindings.

## Packaging
Before packaging the project, ensure that you have completed the following:
* You have followed the [pre-build checks](https://github.com/BYU-PCCL/Holodeck/wiki/Pre-Build-Checks)
* You know the names of the levels and agents in the world that you plan to use
* If you are packaging for linux you have followed [this tutorial](https://github.com/BYU-PCCL/Holodeck/wiki/Cross-Compiling-for-Linux)

After packaging, you should have a directory called WindowsNoEditor or LinuxNoEditor depending on what os you packaged it for.

## Rewriting the Config File
Clone the Holodeck Python Bindings and run the install.py script. This will produce the folder _Holodeck_ at the location you specified. In Holodeck/worlds/(WindowsDefaultWorlds or LinuxDefaultWorlds) you will find a config.json file. This file contains information about each world and informs the python bindings of which worlds to load up. Change the file to reflect the details of your custom world by editing elements of the "maps" data field such that:
* The "name" of each map element corresponds to the name of the level in the UE4 editor
* The "agent_name" of each agent element is the same as the agent's name in the UE4 editor
* The "agent_type" is correct ("UAVAgent" or "DiscreteSphereAgent")
* The "sensors" array is correct for the agent type (see the Usage section of the [readme](https://github.com/BYU-PCCL/HolodeckPythonBinding/blob/master/README.md) )

***

Note that the first "name" field does not need to be named anything specific and won't cause an error if left as "DefaultWorlds". The "resx" line sets the default window size for the game and can be changed if necessary. The default map elements in the array can be deleted. The DefaultWorlds.txt file can be deleted or ignored.

## Replacing the Default Worlds with Your Custom World
The default WindowsNoEditor or LinuxNoEditor directory can now be deleted and replaced with your custom packaged world. The package directory and the config file can be relocated anywhere in the _worlds_ directory, so long as the "path" field in the config file correctly directs to the Holodeck.exe file in the package directory.

## Using the World
You can now use the env = Holodeck.make("YOUR_MAP_NAME") to run your custom world.