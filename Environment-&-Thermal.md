# Environment & Thermal

Terraduino keeps environmental measurements as sensors and thermal storage as reservoirs. There is no separate environment snapshot or thermal-loop object hierarchy in the current model.

# Environmental Sensing

Environmental values use the normal sensor classes.

Current convenience types cover:

* Air temperature
* Humidity
* Pressure
* Rainfall / rain rate
* Wind speed
* Wind direction
* Solar radiation

These sensors can be used independently, attached to control logic, or collected by the publisher.

## Weather Station

The `WeatherStation` example demonstrates Terraduino acting as a network sensor station.

The sketch creates normal sensor objects, enables WiFi and MQTT, and passes a connected `MQTTClient` to the existing `TerraPublisher`.

This keeps MQTT out of the sensor classes: sensors measure; the publisher publishes.

# Thermal Reservoirs

`TerraThermalReservoir` represents finite thermal storage.

It provides:

* Maximum temperature used as the reservoir's 100% level reference
* Temperature units
* Medium-temperature sensor attachment
* Filled/high/low/empty trigger attachments
* Reservoir state/signals

`TerraInfiniteThermalReservoir` represents an effectively inexhaustible thermal source or sink when a finite stored level is not meaningful.

## Conditioning

The scheduler can place a thermal reservoir into its `Condition` stage when it is not high/filled and has a relevant conditioning actuator.

Current conditioning relationships include:

* Heater attached to the reservoir
* Circulator whose source is the reservoir and whose destination is the same reservoir or not separately modeled

For more general closed-loop setpoint control, `TerraLinearEdgeBalancer` can drive increment/decrement actuator attachments from a temperature sensor.

## Safety Boundary

Software temperature limits are supervisory controls.

They do not replace pressure relief, independent over-temperature cutoffs, combustion controls, boiler safeties, freeze protection required by the physical system, or correctly rated switching hardware.
