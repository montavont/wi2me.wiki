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

Implementing a new command is done by inheriting the WirelessNetworkCommand object and implementing its function. A simple example to start with could be the SleepCommand.

## Wi2MeRecherche Command files

Wi2MeRecherche does not have a fixed behavior, but instead, parses a json file at startup in order to detect which commands must be performed, and in what order.
That command file can be specified in the application's preference menu, with the **COMMAND_FILE** entry

### Command file structure

Wi2MeRecherche's command files obey the json syntax, and follow the structure below : 

```
{                                                                                                
        "loopers":{ #This entry is always called this way
                "<name_of_first_looper>":{ #This defines a first command looper
                        "command":{ #This precise a new command is defined
                                "module":"path.to.java.module.of.command", 
                                "params": {
                                                "<name_of_parameter>": "<value_of_parameter",
                                                "<name_of_parameter>2": "<value_of_parameter2",
                                }
                        },
                        "command":{
                                "module":"java.path.to.other.module", #Some commands do not have parameters
                        }
                },
                "<name_of_second_looper>":{ #This defines a second command looper, that will be executed in parallel of the first
                        "command":{ #This precise a new command is defined
                                "module":"path.to.java.module.of.command", 
                                "params": {
                                                "<name_of_parameter>": "<value_of_parameter",
                                                "<name_of_parameter>2": "<value_of_parameter2",
                                }
                        }
                }
        }
}
```


### Shipped command files

Command files can be written by hand, but Wi2MeRecherche ships with some [predefined command files](https://github.com/tkerdonc/wi2me/tree/master/Wi2MeRecherche/assets/commandLoops)

| Command File | Description |
|--------------|-------------|
|ble_counter.json| Connects to a ble device, writes a counter to a ble characteristic, while reading from another characteristic in a second looper |
|ble.json|Connects to a ble device, writes gps coordinates to a ble characteristic, while reading from another characteristic in a second looper |
|cellmon.json|Connects to a cellular network and download a file to stay associated, while monitoring the signal level|
|defconf.json| Same behaviour as wi2me user, scans for wifi access points, connects to the best one by selecting community networks in priority, download, then upload a file. Then performs the same operations over cellular network|
|emulated_connections.json|Requires a rooted device with a binary of the unix tool **iw**. Scans for access points, pretends to pick the best one, then unicast scans on its frequency to monitor its rssi every 100ms |
|passiveScan.json|Continuously performs passive wifi scans, relying on beacons|
|scan.json|Continuously performs wifi scans|
|wifidata.json|Connects to a wifi access points, and download a file|
