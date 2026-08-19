# Controller Overview

Terraduino provides a common controller around homestead resource and environmental systems.

The architecture is built from small objects with clear jobs rather than one large automation routine.

## Core Control Flow

A typical control path looks like this:

1. A sensor produces a measurement.
2. A trigger or balancer evaluates the condition.
3. A route, resource, or thermal loop decides whether the requested operation is valid.
4. An actuator receives the output request.
5. The controller continues updating objects, schedules, logs, and published data.

A water-transfer path adds another layer:

1. A source reports availability and reserve state.
2. A destination storage object reports level and free capacity.
3. A water route defines the transfer relationship.
4. The water balancer decides whether the route should run.
5. A pump or valve performs the physical transfer.
6. Flow and level measurements confirm what happened.

## Controller Responsibilities

The `Terraduino` controller owns the system-wide services used by the objects.

These include:

* Object registration and lookup
* Main update processing
* System setup
* Measurement mode
* Scheduler
* Logger
* Publisher
* Module registry
* JSON and binary system persistence
* Factory reconstruction
* Optional networking and UI support

## Resource Model

The main domain objects include:

* `TerraResource`
* `TerraWaterSource`
* `TerraWaterStorage`
* `TerraCistern`
* `TerraWaterRoute`
* `TerraRainCatchment`
* `TerraEnvironment`
* `TerraThermalStore`
* `TerraThermalLoop`

Sensors and actuators connect the model to real hardware.

## Configuration and Startup

A normal lifecycle is:

1. Construct `Terraduino`.
2. Call `init()` with the desired `TerraSystemSetup`.
3. Register objects and configure relationships.
4. Call `launch()`.
5. Call `update()` from the main loop.

The controller can be suspended without discarding its configured state.

## Persistence

Controller-level setup can be exported and imported as JSON or a compact versioned binary record.

Object data has matching serialized structures so the factory can rebuild supported sensors, actuators, resources, water objects, thermal objects, environment objects, and rails.

## Networking Is Optional

Normal controller operation is local.

Remote sensors can be fed by MQTT, ESP-NOW, LoRa, RS-485, CAN, serial radio, or another transport without making any one transport part of the sensor abstraction.

The main controller only needs the reading, units, timestamp, and validity.

## UI

The shared tcMenu adapter layer is present.

Terraduino-specific screens and menus are still TODO work. The structure is there so the UI can follow the same layout as Hydruino and Helioduino when that layer is implemented.

## Host Tests

The repository includes host-side tests for the resource, water, thermal, scheduling, persistence, string, and reconstruction logic.

## Source Map

The main source groups are:

* `TerraResource.*` - normalized resource state
* `TerraWater.*` - sources, routes, storage, cisterns, rain catchment, and first flush
* `TerraEnvironment.*` - weather snapshots and derived conditions
* `TerraThermal.*` - thermal stores and circulation loops
* `TerraBalancers.*` - water and thermal decisions
* `TerraSensors.*` / `TerraActuators.*` - physical I/O model
* `TerraScheduler.*` - interval and daily task scheduling
* `TerraData.*` / `TerraDatas.*` - persistent configuration
* `TerraFactory.*` - reconstruction from object data
* `TerraLogger.*` / `TerraPublisher.*` - events and measurements
