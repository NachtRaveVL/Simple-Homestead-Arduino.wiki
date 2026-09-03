# Objects & Data

Terraduino uses identities, shared pointers, attachments, and serialized data to keep object relationships stable across runtime and persistence.

## Identity

`TerraIdentity` identifies one registered object using:

* Object family (`Actuator`, `Sensor`, `Reservoir`, or `Rail`)
* Domain type (`Terra_ActuatorType`, `Terra_SensorType`, etc.)
* Position index
* Key string
* Hashed numeric key

The position-based identity is what allows multiple objects of the same domain type without inventing application-specific names as a second lookup system.

## TerraObject

`TerraObject` supplies the common registered-object behavior:

* Stable `TerraIdentity`
* Revision/modified tracking
* Shared-pointer lookup
* Object linkage tracking
* `update()` and low-memory hooks
* `newSaveData()` persistence entry point

Object-family behavior such as actuator enablement, sensor measurement, reservoir state, or rail capacity lives in the corresponding derived class rather than the base object.

## Attachments

Attachments are the normal relationship mechanism.

Important attachment types include:

* `TerraAttachment` - General object link
* `TerraActuatorAttachment` - Resident activation request around an actuator
* `TerraSensorAttachment` - Sensor measurement link/cache
* `TerraTriggerAttachment` - Trigger state link

`TerraDLinkObject` stores an identity/key and resolves it through the active controller. This is what allows saved relationships to be restored without serializing pointers.

Examples:

* Water reservoir → volume sensor
* Thermal reservoir → temperature sensor
* Reservoir → filled/high/low/empty triggers
* Pump/valve/circulator → source and destination reservoirs
* Actuator → parent rail
* Regulated rail → power sensor and limit trigger

## Data Records

The current serialized records include:

* `TerraSystemData`
* `TerraCalibrationData`
* `TerraObjectData`
* `TerraSensorData`
* `TerraActuatorData`
* `TerraPumpActuatorData`
* `TerraReservoirData`
* `TerraWaterReservoirData`
* `TerraThermalReservoirData`
* `TerraInfiniteWaterReservoirData`
* `TerraInfiniteThermalReservoirData`
* `TerraRailData`
* `TerraSimpleRailData`
* `TerraRegulatedRailData`
* Trigger and measurement subdata

The runtime object does the work. Its data record stores the configuration required to reconstruct it.

## JSON and Binary

`TerraData` supports JSON and binary serialization. Controller helpers provide EEPROM, SD, WiFiStorage, and custom-stream persistence paths where enabled.

Binary data carries its data ID, structure size, version, and revision. JSON uses the same backing data classes in human-readable form.

## Factory Reconstruction

`newObjectFromData()` and the object-family reconstruction functions create the matching runtime object from serialized data.

Factory convenience builders also allocate the next open identity position and register the object immediately.

## Calibration

`TerraCalibrationData` stores the simple linear transform used by sensors and actuators. The controller calibration store is keyed by the owning object's identity.

Calibration belongs to the measurement/output object; it is not a separate hardware-driver abstraction.

## Practical Rule

Use the existing identity/attachment path for relationships. Do not add a second name registry, raw-pointer relationship system, or parallel reconstruction path when an attachment already models the connection.
