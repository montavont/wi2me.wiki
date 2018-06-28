# Wi2me 

## Adding features to Wi2Me

Wi2Me was designed to be modular, and reusable in experiments that had little in common. For that reason, it relies on services, and commands:

### Services

Services are generally implemented in the [Wi2MeCore](https://github.com/tkerdonc/wi2me/tree/master/Wi2MeCore/src/telecom/wi2meCore/controller/services) library. They are used to connect the application to an aspect of the system, such as a network interface, or a state of the phones. The following services are implemented :

| Service         | Description                                                                           |
|-----------------|---------------------------------------------------------------------------------------|
|bluetooth        |handles the bluetooth connectivity of the device, sends and receives messages          |
|cell             |Handles the cellular connectivity of the device, scans, and monitor its status         |
|communityNetworks|Connects to community networks over wifi (once associated)                             |
|persistance      |Stores event in a persistent storage, currently a csv file                             |
|wifi             |handles the wifi connectivity of the device, scans for aps, and associates to the best |

### Commands
Commands are operations that can be performed by a wi2me application. They are stored in CommandLoopers, and performed one after another by the application. There can be several command loopers commands being performed in parallel.

Commands can be specific to one of the wi2me application, but most of them are implemented in the [Wi2MeCore](https://github.com/tkerdonc/wi2me/tree/master/Wi2MeCore/src/telecom/wi2meCore/model) library.
The following commands are available :

| Command                              | Description                                      |
|--------------------------------------|--------------------------------------------------|
|BLEReadCharacteristicCommand          |Read a characteristic over BLE                    |
|BLEWriteCounterToCharacteristicCommand|Write a counter integer over BLE                  |
|BLEWriteGPSToCharacteristicCommand    |Write the phone's Location to a BLE characteristic|
|CellConnector                         |Connects to a cellular network                    |
|CellDownloader                        |Downloads a file over a cellular network          |
|CellScanner                           |Scans for cellular networks                       |
|CellUploader                          |Uploads a file over a cellular network            |
|ShellPoppingCommand                   |Pops a shell and writes a command                 |
|SleepCommand                          |Sleeps a given amount of seconds                  |
|WifiDownloader                        |Downloads a file over wifi                        |
|WifiPassiveScanner                    |Performs a passive wifi scan                      |
|WifiScanner                           |performs a regular wifi scan                      |
|WifiUploader                          |Uploads a file over wifi                          |
|WifiWebPageDownloader                 |Downloads an entire web page over wifi            |

Many of these commands require parameters in order to run. These parameters are given to the command's constructor in the java code, or specified in the json command file, as specified in the [Wi2MeRecherche Command files section](https://github.com/tkerdonc/wi2me/wiki#wi2merecherche-command-files)

## Wi2MeRecherche Command files

Wi2MeRecherche does not have a fixed behavior, but instead, parses a json file at startup in order to detect which commands must be performed, and in what order.
That command file can be specified in the application's preference menu, with the **COMMAND_FILE** entry

### Command file structure

Wi2MeRecherche's command files obey the json syntax, and follow the structure below : 

`{                                                                                                `
        `"loopers":{`
                `"bleWrite":{`
                        `"command":{`
                                `"module":"telecom.wi2meCore.model.bluetoothCommands.BLEWriteGPSToCharacteristicCommand",`
                                `"params": {`
                                                `"device_address": "24:0A:C4:00:CC:A0",`
                                                `"service_uuid": "30323631-3331-3130-3237-303330353137",`
                                                `"characteristic_uuid": "35353138-3738-3634-3235-333033353134"`
                                `}`
                        `},`
                        `"command":{`
                                `"module":"telecom.wi2meCore.model.SleepCommand",`
                                `"params": {`
                                        `"sleep_ms":"10000"`
                                `}`
                        `}`
                `},`
                `"bleRead":{`
                        `"command":{`
                                `"module":"telecom.wi2meCore.model.bluetoothCommands.BLEReadCharacteristicCommand",`
                                `"params": {`
                                                `"device_address": "24:0A:C4:00:CC:A0",`
                                                `"service_uuid": "38303434-3533-3331-3631-323235363132",`
                                                `"characteristic_uuid": "38353731-3338-3736-3936-323131343935",`
                                                `"backoff_on_null":"4000"`
                                `}`
                        `}`
                `}`
        `}`
`}`


### Shipped command files

