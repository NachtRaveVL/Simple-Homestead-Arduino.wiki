# Objects & Data

Terraduino represents homestead infrastructure as objects with stable keys, names, state, and optional relationships.

## Object Base

`TerraObject` stores:

* Object type
* Stable numeric key
* Display name
* Enabled state
* Fault state
* Fault message

The base class also provides the common `update()` entry point used by the controller.

## Attachments

Attachments record relationships between objects.

Examples include:

* Cistern level sensor
* Water-route pump or valve
* Rainfall sensor
* First-flush diverter
* Thermal-loop circulator
* Thermal-store temperature sensor

The saved object data carries attachment records so those relationships can be reconstructed after configuration loading.

## System Data

`TerraSystemData` contains the controller-level setup and a save sequence value.

The setup includes items such as:

* System name
* Measurement mode
* Control mode
* Time-zone setting
* Logger level
* Publisher interval

System data can be exported as JSON or a compact binary record.

## Object Data

The current serialized object records include:

* `TerraObjectData`
* `TerraSensorData`
* `TerraActuatorData`
* `TerraResourceData`
* `TerraWaterStorageData`
* `TerraCisternData`
* `TerraWaterSourceData`
* `TerraWaterRouteData`
* `TerraRainCatchmentData`
* `TerraThermalStoreData`
* `TerraThermalLoopData`
* `TerraPowerRailData`
* `TerraEnvironmentData`

The runtime object does the work. The data record stores what is needed to rebuild it.

## Sensor and Actuator Configuration

Sensor data can retain:

* Sensor type
* Reported type for remote sensors
* Units
* Update interval
* Stale timeout
* Pin setup
* Driver calibration
* Sensor calibration

Actuator data can retain:

* Actuator type
* Enable mode
* Maximum continuous runtime
* Pin setup
* Output scale

## Factory Reconstruction

`TerraFactory` can construct supported runtime objects from the saved object records.

This is important because persistence is only useful if the controller can turn the saved data back into the correct object type.

## JSON and Binary

Human-readable JSON is useful for inspection and editing.

The system binary format is smaller and includes version/check information for compact local persistence.

Neither format requires networking.

## Naming and Renaming

Saved fields use physical meanings such as `capacityLiters`, `temperatureC`, and `fillStartPercent` rather than baking the project name into every data key.

That keeps the persistent format focused on the system being represented.

## Practical Rule

Save the configuration needed to rebuild the object after restart.

Do not save temporary control-loop state unless restoring that exact state is intentional and safe.
