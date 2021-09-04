# Hardware Definitions

## Hardware definitions

Azure Sphere hardware is available from multiple vendors, and each vendor may expose features of the underlying chip in different ways. Azure Sphere applications manage hardware dependencies by using hardware definition files. For further information, review the [Managing target hardware dependencies](https://docs.microsoft.com/azure-sphere/app-development/manage-hardware-dependencies?azure-portal=true) article.

The [DevX examples](https://github.com/Azure-Sphere-DevX/AzureSphereDevX.Examples/tree/master) that have hardware dependencies include a reference to the [Hardware Definitions](https://github.com/Azure-Sphere-DevX/AzureSphereDevX.Examples/tree/master/HardwareDefinitions) for the AVNET and Seeed Studio Azure Sphere developer boards.

The definition file is included in main.c for each example.

```c
#include "hw/azure_sphere_learning_path.h"
```
