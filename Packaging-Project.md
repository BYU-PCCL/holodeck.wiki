An Unreal project needs to be packaged before it can be distributed. This 
process produces the engine executables and bundles up all of the assets that
are needed for the client to start up the engine by itself without starting it
from the editor or Visual Studio.

This process will compile the C++ code for Holodeck and "cook" the `.uasset`
files (including blueprints!) into one large `.pak` file, and create the 
directory structure needed.

## Cooking Content
When you are running `holodeck-engine` from Visual Studio, you may need to cook
the content to "refresh" the assets, levels, and blueprints that 
`holodeck-engine` reads. 

**From Unreal Editor:**

File ➡ Cook Content for Windows

## Packaging holodeck-engine

**From Unreal Editor:**

1. File ➡ Package Project ➡ Windows x64/Linux
   ![menus to package project](images/package-project.png)

2. Select an output folder
    
   I usually pick "dist" inside the root of the `holodeck-engine` repo