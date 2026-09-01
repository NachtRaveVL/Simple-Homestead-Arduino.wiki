# Controller Overview

Terraduino provides the common controller and run-loop services around the homestead object model.

The controller intentionally follows the same broad layout as Hydruino and Helioduino: registered objects, shared attachments, factory construction, scheduler/logger/publisher subsystems, and JSON/binary persistence.

## Registered Object Families

The current top-level objects are:

* `TerraActuator`
* `TerraSensor`
* `TerraReservoir`
* `TerraRail`

`TerraIdentity` combines the object family, domain type, position index, display key string, and hashed key used by the registry.

Triggers, balancers, activations, and attachments are subobjects. They use the same object identities and shared-pointer lookup path instead of maintaining parallel registries.

## Controller Responsibilities

`Terraduino` provides:

* Object registration and identity lookup
* `TerraFactory` convenience construction
* Calibration storage
* Shared pin/muxer/expander handling
* Main control/data/misc run loops
* `TerraScheduler`
* `TerraLogger`
* `TerraPublisher`
* JSON/binary persistence
* Optional network, GPS, storage, and tcMenu support

The scheduler, logger, and publisher are public subsystem instances:

```cpp
terraController.scheduler;
terraController.logger;
terraController.publisher;
```

## Lifecycle

A normal sketch does this:

1. Construct `Terraduino`.
2. Call `init()`.
3. Create/register objects and connect their attachments.
4. Call `launch()`.
5. Call `update()` from `loop()`.

```cpp
Terraduino terraController;

void setup()
{
    terraController.init(Terra_SystemMode_Automatic,
                         Terra_MeasurementMode_Metric);

    auto tank = terraController.addWaterReservoir(2000.0f);
    auto level = terraController.addRemoteSensor(Terra_SensorType_Level,
                                                  Terra_UnitsType_LiqVolume_Liters);
    tank->getWaterVolumeSensorAttachment().setObject(level);

    terraController.launch();
}

void loop()
{
    terraController.update();
}
```

The controller may be suspended and launched again without rebuilding the object graph.

## Scheduler

`TerraScheduler` automatically creates tracking processes for reservoirs with relevant linked transfer or conditioning actuators.

Its reservoir stages are `Assess`, `Fill`, `Condition`, `Distribute`, and `Settle`. It is not a generic interval/daily callback scheduler.

See [[Balancers & Scheduling]].

## Persistence

Controller state can be loaded/saved through EEPROM, SD card, WiFiStorage, or caller-provided JSON/binary streams where supported.

Object records are reconstructed by the factory and attachment identities are resolved through the normal object registry.

## Networking

Networking is optional.

`TerraRemoteSensor` does not own a transport. Application code can feed it from MQTT, ESP-NOW, LoRa, RS-485, CAN, serial, or another source.

The built-in publisher can publish polling-frame sensor data to MQTT when `TERRA_ENABLE_MQTT` is enabled and a connected `MQTTClient` is supplied.

## UI

The shared tcMenu plumbing is present so Terra can follow the same controller-family UI layout.

Terraduino-specific screens and menus remain incomplete; normal controller operation does not depend on the GUI.

## Tests

The current native CMake checkpoint intentionally exercises the standalone hardening/core-logic layer. Arduino-facing controller tests remain in the repository for broader development coverage without pretending the full Arduino dependency stack is a native host library.
