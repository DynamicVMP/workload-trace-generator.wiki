Welcome to the workload-trace-generator wiki!


## JSON Configuration Input:
The Trace Workload generator uses a JSON configuration file as input passed as an argument to the JAR when it is executed. 

The following shows the root fields of the configuration JSON structure and the simple object types that applies. The details of each field is explained in the next block.

    {
        "scenarioStartTime": [integer],
        "scenarioEndTime": [integer],
        "numberOfServices": [integer],
        "maxNumberOfVMPerService": [integer],
        "revenueCPU": [float],
        "revenueRAM": [float],
        "revenueNET": [float],
        "instanceTypesFileLocation": [fileLocation],
        "outputFileLocation": [fileLocation],
        "staticServiceGeneration": [boolean],
        "horizontalElasticityConfiguration": [distributionFunction],
        "verticalElasticityConfiguration": [distributionFunction],
        "serverOverbookingConfiguration": [distributionFunction],
        "networkOverbookingConfiguration": [distributionFunction]
    }


***

### Field Details
* Workload Simulation Time configuration

The workload uses two parameters to establish the starting time unit and ending time unit.

`scenarioStartTime`: positive integer.

`scenarioEndTime`: positive integer. Must be bigger than the `scenarioStartTime`.

* Services and VM configuration

The number of VMs that will be simulated can be divided into Cloud Service groups. That means, a Service has a maximum number of VMs associated to it at any time of the simulation.

`numberOfServices`: positive integer

`maxNumberOfVMPerService`: positive integer

_Obs:_ If a fixed number of VMs is required, then it is recommended to configure the simulator with only one service, the fixed amount of VMs as the maximum number of VMs per Service and the _Horizontal Elasticity Configuration_ to be a Uniform distribution with a _floor_ and _ceiling_ equal to the fixed amount of VMs per Service.

* Revenue configuration

In order to simulate dynamic revenue the simulator uses three parameters, one for each resource that can be simulated. The revenue a _VM_ can create in a specific time _t_ for the datacenter administrators is the multiplication between the _revenue value_ and the _resource unit_ associated to the _VM_ at time _t_.

`revenueCPU`: a positive float that represents the revenue value of a single CPU unit.

`revenueRAM`: a positive float that represents the revenue value of a single RAM unit.

`revenueNET`: a positive float that represents the revenue value of a single NET unit.


* VM Type configuration

The generator takes as input a file that determines VM types. A VM type defines the tuple of resource values associated to each resource type CPU, RAM and NET. The VM types can change in time according to the _Vertical Elasticity configuration_.

`instanceTypesFileLocation`: an existing file location


* Workload output file

Defines the output file in which the generated workload trace will be written in. It is **required** that the file exists or the generator will fail.

`outputFileLocation`: an existing file location

* 
`staticServiceGeneration`: a boolean flag

### Distribution Function Definitions:
#### Uniform:
    {
        "distributionType": "UNIFORM",
        "floor": 100,
        "ceiling": 100
    }

#### Poisson:
    {
        "distributionType": "POISSON",
        "lambda": "70F"
    }

### Example:
    {
        "scenarioStartTime": 1,
        "scenarioEndTime": 100,
        "numberOfServices": 1,
        "maxNumberOfVMPerService": 100,
        "revenueCPU": "0.01F",
        "revenueRAM": "0.002F",
        "revenueNET": "0.0004F",
        "instanceTypesFileLocation": "input/instanceTypesDahmani.csv",
        "outputFileLocation": "output/outputDahmani.csv",
        "staticServiceGeneration": true,
        "horizontalElasticityConfiguration": {
            "distributionType": "UNIFORM",
            "floor": 100,
            "ceiling": 100
        },
        "verticalElasticityConfiguration": {
            "distributionType": "POISSON",
            "lambda": "70F"
        },
        "serverOverbookingConfiguration": {
            "distributionType": "POISSON",
            "lambda": "70F"
        },
        "networkOverbookingConfiguration": {
            "distributionType": "POISSON",
            "lambda": "70F"
        }
    }
