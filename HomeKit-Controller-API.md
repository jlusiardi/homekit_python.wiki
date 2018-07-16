This page will describe the stable API for working as a Homekit controller with this python module.

# Use Cases

The HomeKit Controller Api will cover the following use cases:
 1. discover HomeKit enabled devices
 2. identify unpaired and paired HomeKit devices
 3. pair HomeKit devices
 4. read out the HomeKit accessories of a device
 5. read out one or more characteristics of a accessory
 6. write back one or more characteristics of a accessory
 7. register for events send back by the accessory
 8. remove the pairing with a device

Wifi only at the moment!

# Implementation

The use cases are split onto two main classes. These are shown in the class diagram below:

![UML Class diagram for Controller API](https://github.com/jlusiardi/homekit_python/wiki/controller.png)

To make handling of paired accessories easier, pairings will have an alias as a shortcut.

# homekit.Controller

The controller class has to static methods:
 1. `discover()` is used to find all HomeKit Accessories within the network. This list paired and unpaired accessories.
    Data from the result contains the Accessory's id, which is important for the other calls.
 2. `identify()` can be used to identify Accessories if you have a bunch of the same type. This should trigger a 
    specific action on the Accessory.
 3. `load_data()` / `save_data()` to handle persistence of the controller's data.
 4. `get_pairings()` returns all pairings known to the controller
 5. `perform_pairing()` / `remove_pairing()` these methods perform pairings or release them. 

# homekit.Pairing

