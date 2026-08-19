# Actuators

Actuators are the outputs Terraduino uses to move water, route flow, circulate heat, or operate other homestead equipment.

## Actuator Base

`TerraActuator` stores:

* Actuator type
* Current activation
* Output driver
* Optional write callback
* Enable mode
* Enabled and fault state

The output is normalized so the higher-level logic does not have to know the exact GPIO or PWM representation.

## Output Requests

Several requested output values can be combined according to the actuator's enable mode.

This gives the controller one place to resolve overlapping requests instead of allowing several subsystems to fight over the same output.

## Pump

`TerraPump` adds a maximum continuous runtime.

If the pump runs longer than the configured limit, the actuator can stop and fault rather than running indefinitely.

This is useful protection for a failed level sensor, stuck route decision, or unexpected flow condition.

It does not replace a real dry-run protector or motor overload device where one is required.

The same `TerraPump` class can be used for cistern filling, transfer pumps, circulation support, or sump and drainage pumping. A sump pump does not require a separate actuator type. The surrounding sensor and trigger logic determines that the pump should start on a rising water condition and stop after the level falls to the configured low point.

For sump service, the maximum runtime fault can help catch a stuck level condition or a pump that cannot lower the pit as expected. It should be treated as supervisory protection, not as the only flood or motor protection.

## Valve

`TerraValve` provides simple open and close helpers.

The physical valve may still need a relay, motor driver, latching circuit, or another interface appropriate to the hardware.

## Diverter

`TerraDiverter` provides primary and secondary route commands.

A rainwater first-flush diverter is one natural use.

## Heater and Circulator

`TerraHeater` is a general controlled heat output.

`TerraCirculator` is a pump specialized for thermal circulation.

## Variable Actuator

`TerraVariableActuator` represents equipment that accepts a proportional command instead of only on/off control.

## Drivers

The actuator can use a `TerraOutputDriver` or an application callback.

Pin-backed output configuration and output scale can be included in serialized actuator data.

## Hardware Safety

A controller output is not a power stage.

Use correctly rated relays, contactors, motor controllers, fuses, pressure protection, electrical isolation, and other hardware appropriate to the actual pump, valve, heater, or load.
