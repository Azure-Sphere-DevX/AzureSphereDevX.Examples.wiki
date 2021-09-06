# Build Tools

- The PowerShell build tools are supported on Linux and Windows.
- The **Update Config** tool should be run first to update all the projects in the AzureSphereDevX.Examples folder.
- The **Build All** tool should be run after the **Update Config** tool. The Build All tool will do a command line build of all the projects in AzureSphereDevX.Examples folder.

## Install PowerShell

- Install latest PowerShell:
  - [Linux](https://docs.microsoft.com/en-us/powershell/scripting/install/installing-powershell-core-on-linux)
  - [Windows](https://docs.microsoft.com/en-us/powershell/scripting/install/installing-powershell-core-on-windows)

## Update Config tool

The Update Config tool updates all projects in the Examples folder to the latest TOOLS_REVISION and TARGET_API_SET that is install on your computer.

The CMakeLists.txt file for each project has an include statement to the cmake/azsphere_config.cmake file. 

```cmake
# Azure Sphere TOOLS_REVISION and TARGET_API_SET set in azsphere_config.txt
include(cmake/azsphere_config.cmake)
```

The azsphere_config.cmake file contains the following two configuration commands:

```cmake
azsphere_configure_tools(TOOLS_REVISION "nn.nn")
azsphere_configure_api(TARGET_API_SET "nn")
```

The update_config.ps1 tool updates the azsphere_config.cmake for each project.

### To run the Update Config tool

1. Open command prompt
1. Navigate to the AzureSphereDevX.Examples folder
1. Run the tool.
  ```pwsh
  pwsh .\tools\build-tools\update_config.ps1
  ```

## Build All

The Build All tool builds all the examples in the \AzureSphereDevX.Examples folder.