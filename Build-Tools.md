## Purpose

The purpose of the update and build tools is to ensure the examples in this repo are updated to match the Azure Sphere SDK installed on your computer.

## Supported platforms

The PowerShell build tools are supported on Linux and Windows.

## Introduction

- **Update Config:** Run the *update_config* tool to update the *azsphere_config.cmake* configuration file for each project in the **AzureSphereDevX.Examples** folder. The update_config tool updates the Target API and Toolset revision in the *azsphere_config.cmake* configuration file to match the Azure Sphere SDK installed on your computer.
- **Build All:** Run the build_all tool after the **Update Config** tool. The build_all tool will build of all the projects in **AzureSphereDevX.Examples** folder. On completion, check the output of the **build_all** script to confirm success or failure of the build process.  

## Software requirements

For information on installing the following software on your computer, refer to the [appendix](#Appendix).

1. Install the Azure Sphere SDK
1. Install PowerShell
1. Install CMake and Ninja
1. Install GNU Arm Embedded Toolchain.    The *build_all* PowerShell script expects to find the toolchain at /opt/gcc-arm-none\<version>

## Update Config tool

The **update_config** tool updates the **TOOLS_REVISION** and **TARGET_API_SET** for all high-level projects in the **AzureSphereDevX.Examples** folder to match the Azure Sphere SDK installed on your computer.

The CMakeLists.txt file for all high-level projects include a reference to cmake/azsphere_config.cmake.

```cmake
# Azure Sphere TOOLS_REVISION and TARGET_API_SET set in azsphere_config.txt
include(cmake/azsphere_config.cmake)
```

The azsphere_config.cmake file contains the following two Azure Sphere configuration commands:

```cmake
azsphere_configure_tools(TOOLS_REVISION "nn.nn")
azsphere_configure_api(TARGET_API_SET "nn")
```

Follow these steps to run the update_config tool:

1. Open command prompt
1. Navigate to the AzureSphereDevX.Examples folder
1. Run the tool.
  ```PowerShell
  pwsh .\tools\build-tools\update_config.ps1
  ```

## Build All

The **Build All** tool:

1. builds all the examples in the \AzureSphereDevX.Examples folder.
1. assumes the Azure Sphere toolchains are installed in their default locations.

Follow these steps to run the Build All tool:

1. Open command prompt
1. Navigate to the AzureSphereDevX.Examples folder
1. Run the tool.
  ```PowerShell
  pwsh .\tools\build-tools\build_all.ps1
  ```

Note the completion status message to ensure all examples built correctly. The Build All tool will halt on the first error encountered.

---

## Appendix

## Install the Azure Sphere SDK

These tools and the examples in the AzureSphereDevX.Examples folder assume the **latest** [Azure Sphere SDK](https://docs.microsoft.com/azure-sphere/install/overview) is installed on your computer and the new **CLI V2** is enabled.

## Install PowerShell

Install latest version of PowerShell on your computer.

- [Linux](https://docs.microsoft.com/en-us/powershell/scripting/install/installing-powershell-core-on-linux)
- [Windows](https://docs.microsoft.com/en-us/powershell/scripting/install/installing-powershell-core-on-windows)

## Install CMake and Ninja

The tools require CMake and Ninja to be installed on your computer.

### Windows

From the [CMake website](https://cmake.org/download/), download and install CMake .MSI file. Install for the current user, and add to the path.

Download [Ninja](https://github.com/ninja-build/ninja/releases) zip file for Windows. To install Ninja, open the zip file, select Extract All, and note the file location of the extracted file ninja.exe.

Add the directory containing ninja.exe to your PATH environment variable. To find information about setting this environment variable in Windows, type "path" in the Search box.

### Linux

On Linux, install the CMake and Ninja applications using the following command.

```bash
sudo apt install cmake ninja-build
```

## Install the GNU Arm Embedded Toolchain for Azure Sphere real-time apps

There are real-time applications examples in the AzureSphereDevX.Examples folder.

### Windows

Install the GNU Arm Embedded Toolchain for Windows.

1. Download the [GNU Arm Embedded Toolchain for Windows](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads).
1. Install the GNU Arm Embedded Toolchain

### Linux

On Linux, you need to manually install the GNU Arm Embedded Toolchain. The Build All tool assumes the installation location is in the **opt** folder.

To install the GCC ARM compiler, follow these steps:

1. Download the [GNU Arm Embedded Toolchain](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads). At the time of writing this is Version gcc-arm-none-eabi-10.3-2021.07-x86_64-linux.tar.bz2.
1. Install the downloaded package. The following installs the toolchain in the /opt directory.
  ```bash
  sudo tar -xjvf gcc-arm-none-eabi-10.3-2021.07-x86_64-linux.tar.bz2 -C /opt
  ```
1. Update your path. Open ~/.bashrc and add to the end.
  ```text
  export PATH=$PATH:/opt/gcc-arm-none-eabi-10.3-2021.07/bin
  ```
1. Optional: The real-time core debugger relies on the libncurses.so.5 library. Depending on your system setup, this library may already be install, if not, then run the following commands.

  ```bash
  sudo add-apt-repository universe
  sudo apt-get install libncurses5
  ```

## Installing Azure Sphere SDK and toolchains in WSL (Ubuntu 20.04)

> Tip: This assumes your default WSL distro is Ubuntu 20.04. Download required software from Windows. Navigate to Downloads folder, open a Windows command prompt in the Downloads folder, run `wsl`, this will open Ubuntu in the Windows downloads folder. From Ubuntu, install the required software.

1. Follow the guide to installing [Azure Sphere for Linux](https://docs.microsoft.com/azure-sphere/install/install-sdk-linux?pivots=vs-code-linux) tools.
1. Update the PATH statement in ~/.bashrc

    ```text
    export PATH=/opt/azurespheresdk/Tools_v2:$PATH
    export PATH=/opt/gcc-arm-none-eabi-10.3-2021.07/bin:$PATH
    ```

1. Update the PATH for current session.

    ```bash
    source ~/.bashrc
    ```
