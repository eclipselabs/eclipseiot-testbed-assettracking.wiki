The Asset Tracking Management testbed can be extended in several 

# List of interfaces

## Sensors

### TI SensorTag

Out of the box, any TI SensorTag sensor(s) in proximity of a Kura gateway running the "com.redhat.iot.demo.package" app and with BLE enabled, will be collecting values and uploading them to the Kapua/EDC cloud backend. Values reported to the cloud are: humidity, light, and ambient temperature (see "[Interface to the cloud](#interface-to-the-cloud)" section below).

## Interface to the cloud

Data is being pushed from the Eclipse Kura gateway over MQTT, using [Kura's MQTT topic & payload format](http://eclipse.github.io/kura/ref/mqtt-namespace.html).
The Kura payload is a set of metrics corresponding to the different values being sensed (e.g "Acceleration X", "Humidity", "Ambient" temperature, "Pressure", …).

Depending on the sensor effectively being used, different metrics might be collected. At a minimum, it is expected that the following metrics will be reported:

* "**Humidity**" - humidity level (float: 0-100)
* "**Light**" - light level in lx (float)
* "**Ambient**" - temperature in C (float)

The topic XXX

## Consuming data from the cloud

Data uploaded from the field is made available through EDC's (Everyware Device Cloud, a commercial solution built on top of Eclipse Kapua) "Message" and "Streams" API. 
Documentation of the API: 
* https://api-sandbox.everyware-cloud.com/docs/resource_Messages.html#path__messages_searchByTopic.html
* https://api-sandbox.everyware-cloud.com/docs/resource_Streams.html