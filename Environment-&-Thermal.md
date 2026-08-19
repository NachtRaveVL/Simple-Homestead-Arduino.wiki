# Environment & Thermal

Terraduino uses local environmental measurements both for monitoring and for resource decisions such as freeze protection, rain capture, and thermal circulation.

# Environment

`TerraEnvironment` stores the latest weather snapshot.

## Weather Snapshot

The current snapshot can contain:

* Air temperature
* Relative humidity
* Barometric pressure
* Rainfall
* Rainfall rate
* Wind speed
* Wind direction
* Solar radiation
* Timestamp
* Per-field validity

The validity mask matters because a weather station may not have every sensor fitted.

## Derived Conditions

The environment object can calculate dew point when temperature and humidity are available.

It can also report whether the measured air temperature is at or below a configured freezing threshold.

These are useful building blocks for drain-down, freeze protection, condensation awareness, and other homestead rules.

## Environment Versus Individual Sensors

A weather station can use individual Terraduino sensor objects and then copy the latest valid values into `TerraEnvironment`.

The environment object is the shared snapshot. The sensor remains the hardware-facing measurement source.

# Thermal

Thermal management is kept separate from solar-energy collection hardware.

Terraduino is concerned with stored and distributed heat on the property.

## Thermal Store

`TerraThermalStore` tracks:

* Current temperature
* Minimum target
* Maximum target
* Absolute maximum safety limit
* Resource state
* Attachments

A store may represent a hot-water tank, thermal mass, buffer tank, or another temperature-based storage system.

## Thermal Loop

`TerraThermalLoop` models differential circulation between a heat source and storage.

It has:

* Circulation-on temperature difference
* Circulation-off temperature difference
* Maximum storage temperature
* Running state

The separate on and off differences provide hysteresis.

## Thermal Balancer

`TerraThermalBalancer` evaluates the loop using source and storage temperatures.

It can start circulation when useful heat is available and stop when the differential becomes too small or the store reaches its configured limit.

## Safety Boundary

Software temperature limits are useful automation controls.

They do not replace pressure relief, over-temperature cutoffs, combustion controls, boiler safeties, or other hardware protection required by the real thermal system.
