This page will describe the stable API for acting as a Homekit controller with this python module.

# Use Cases

The HomeKit Controller API will cover the following use cases:
 1. discover HomeKit enabled devices
 2. identify unpaired and paired HomeKit devices
 3. pair HomeKit devices
 4. read out the HomeKit accessories of a device
 5. read out one or more characteristics of an accessory
 6. write back one or more characteristics of an accessory
 7. register for events send back by the accessory to the controller
 8. remove the pairing with a device

**Important**
Only IP Accessories are currently supported. No Bluetooth LE yet.

# Implementation

The use cases are split into two main classes. These are shown in the class diagram below:

![UML Class diagram for Controller API](https://github.com/jlusiardi/homekit_python/wiki/controller.png)

To make handling of paired accessories easier, pairings will have an alias as a shortcut in the controller objects.

## homekit.Controller

This class replaces the iOS Device acting as Controller in typical scenarios.

### homekit.Controller.discover

This method uses Bonjour / Zeroconf technology to gather HomeKit Accessories from within the same IP network.

#### Parameters
 1. `max_seconds` (default: 10): how many seconds is the inquiry running. After that time the result is prepared and 
    returned.
    
#### Result
The method returns a list of the discovered devices. The devices are represented by dicts that contain the following 
keys:
 * `name`: the Bonjour name of the HomeKit accessory (i.e. Testsensor1._hap._tcp.local.)
 * `address`: the IP address of the accessory
 * `port`: the used IP port
 * `c#`: the configuration number 
 * `ff` / `flags`: the numerical and human readable version of the feature flags (supports pairing or not, see table 5-8 page 69 or homekit.model.FeatureFlags) 
 * `id`: the accessory's pairing id 
 * `md`: the model name of the accessory 
 * `pv`: the protocol version
 * `s#`: the current state number
 * `sf`: the status flag (see table 5-9 page 70)
 * `ci` / `category`: the category identifier in numerical and human readable form. For more information see table 12-3 page 254 or homekit.model.Categories


### homekit.Controller.identify

This method is used to trigger the identification of an unpaired HomeKit Accessory. It is depending on the device's implementation on how it reacts to this call. A light bulb may be flashing in a specific pattern or a switch plug might turn its status LED on and off.

#### Parameters

 1. `accessory_id`: the HomeKit accessory's pairing id (field `id` of the results of `discover`).
    
#### Result

This method does not return anything but raises a `AccessoryNotFoundError` if no device with the `accessory_id` could be looked up via Bonjour. 

### homekit.Controller.load_data

This method loads previously stored data about the pairings known to this controller from a file. Should be performed at the beginning of a program that uses the controller.

#### Parameters

 1. `filename`: The file that should be loaded. 

#### Result

This method does not return anything but raises `ConfigLoadingError` on any error while loading the data.

### homekit.Controller.save_data

This method saves data about the pairings known to this controller to a file. Should be performed after all methods that change pairing information (`perform_pairing` and `remove_pairing`).

#### Parameters

 1. `filename`: The file that should be saved to. 

#### Result

This method does not return anything but raises `ConfigSavingError` on any error while loading the data.


### homekit.Controller.get_pairings

This method offers access to all known pairing of the controller. 

#### Parameters

No parameter is required.

#### Result

This method returns a dict of aliases to pairing objects. The aliases are defined while performing a pairing operation. 

### homekit.Controller.perform_pairing

This method performs a pairing operation with a previously unpaired device. After a successful pairing the method 
`save_data` should be called to persist the pairing data.

#### Parameters

 1. `alias`: The alias under which the device will be known to the controller, e.g. `KitchenLight`.
 2. `accessory_id`: The HomeKit accessory's pairing id (field `id` of the results of `discover`).
 3. `pin`: The HomeKit accessory's pairing PIN as printed on the device. 

#### Result

No return value but there are some exceptions to be raised on errors :
 * `AccessoryNotFoundError`: no device with the `accessory_id` could be found
 * `AlreadyPairedError`: the alias is already used for a pairing
 * `UnavailableError`: the device is already paired to some other controller. Unpair it first.
 * `MaxTriesError`: if the device received more than 100 unsuccessful pairing attempts
 * `BusyError`: if a parallel pairing is ongoing
 * `AuthenticationError`: if the verification of the device's SRP proof fails, e.g. on a wrong pin
 * `MaxPeersError`: if the device cannot accept an additional pairing
 * `IllegalDataError`: if the verification of the accessory's data fails

### homekit.Controller.remove_pairing

Removes a pairing between controller and accessory. Pairing data is cleared on both ends so the accessory can be paired by controller's again.

#### Parameters

 1. `alias`: The alias under which the device will be known to the controller, e.g. `KitchenLight`.

#### Result

No return value but there are some exceptions to be raised on errors :
 * `AuthenticationError`: no device with the `accessory_id` could be found
 * `AccessoryNotFoundError`: if the device can not be found via zeroconf e.g. if it is out of reach or turned off
 * `UnknownError`: on unknown errors

## homekit.Pairing

This class represents the pairing between the controller and a HomeKit accessory.


### homekit.Pairing.list_accessories_and_characteristics

Retrieves the accessories and characteristics behind a pairing. 

#### Parameters

No parameters are required.

#### Result

If the call is successful, it returns data as specified in chapter 5.6 page 71 ff in the specification. In addtion it may raise the following error:
 * `AccessoryNotFoundError`: if the device can not be found via zeroconf e.g. if it is out of reach or turned off
 
 The resulting data is structured like this:
 ```
 [
    {
        'aid': 1,
        'services': [
            {
                'iid': 2,
                'type': '0000003E-0000-1000-8000-0026BB765291',
                'characteristics': [
                    {
                        'iid': 3,
                        'perms': ['pw'],
                        'format': 'bool',
                        'maxDataLen': 2097152,
                        'description': 'Identify',
                        'type': '00000014-0000-1000-8000-0026BB765291',
                        'maxLen': 64
                    }, 
                ]
             }
        ]
    }
]
```

### homekit.Pairing.get_characteristics

#### Parameters

#### Result


### homekit.Pairing.get_events

#### Parameters

#### Result


### homekit.Pairing.list_pairings

#### Parameters

#### Result


### homekit.Pairing.put_characteristics

#### Parameters

#### Result


### homekit.Pairing.identify

#### Parameters

#### Result
