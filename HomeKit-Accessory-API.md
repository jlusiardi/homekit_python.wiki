This page will describe how to implement a HomeKit Accessory with this package.

# Example

```python
# create server
server = AccessoryServer(config_file, logger)

# create an accessory
accessory = Accessory('Name', 'Manufacturer', 'Model', 'SerialNumber', 'FirmwareRevision')

# create a service 
lightBulbService = LightBulbService()
lightBulbService.set_on_set_callback(callback_function)

# add the service to the accessory
accessory.add_services(lightBulbService)

# add accessory to the server
server.add_accessory(accessory)

# start the server
server.publish_device()
server.serve_forever()

# let it run, e.g. until KeyboardInterrupt and clean up after that
server.unpublish_device()
server.shutdown()
```