# Overview
cea-os has a ZeroMQ API. It uses protobuf serialized messages for compatibility across platforms. Over time, this API will be the preferred method for communication between external networked sensors/actuators and cea-os.
You can use this API to:
  - [ ] Get sensor values
  - [ ] Set actuator positions
  - [ ] Get a list of sensors and actuators in the farm
  - [ ] Update sensor values

## Message Types
ZeroMQ communicates in raw bytes, so keeping our messages structured and simple is key. We'll use JSON as our standard communication format, and python native serialization and de-serialization to keep ourselves sane. Using protobuf is an option in the future for greater communication efficiency (and potential microcontroller support).

### Example Request Message
```json
{
  "action": "actuator.set",
  "cea-addr": "farm.env1.thermostat1", // This is the address within the farm to get to the desired target object
  "payload": [23,'C'] // Setpoint that is understood by setter function
}
```




