# Actuators

Actuators are Terraduino's controlled outputs. The current implementation keeps hardware output, activation arbitration, reservoir transfer, and shared-power checks separate.

## Actuator Base

`TerraActuator` provides:

* Actuator identity/type
* Enable mode
* Resident activation handles
* Continuous power usage
* Parent rail attachment
* Parent reservoir attachment
* Optional user calibration
* Activation-state signal

Actuators resolve their output from active `TerraActivationHandle` requests. An activation handle must remain resident while the request is active.

## Concrete Classes

The current concrete actuator classes are:

* `TerraRelayActuator` - Binary on/off output
* `TerraRelayPumpActuator` - Binary resource-transfer output with source/destination reservoirs
* `TerraVariableActuator` - Proportional analog/PWM output

A variable pump class is reserved but not currently implemented.

## Semantic Actuator Types

Pump, valve, circulator, fan, and heater are actuator **types**, not separate object hierarchies.

The factory currently builds:

* Pump → `TerraRelayPumpActuator`
* Valve → `TerraRelayPumpActuator`
* Circulator → `TerraRelayPumpActuator`
* Fan → `TerraRelayActuator`
* Heater → `TerraRelayActuator`

This is deliberate. A valve or circulator that transfers a resource needs the same source/destination reservoir relationship as a pump.

## Transfer Actuators

`TerraRelayPumpActuator` adds:

* Source reservoir attachment
* Destination reservoir attachment
* Continuous flow-rate measurement
* Optional flow-rate sensor attachment
* Pump-by-time and pump-by-volume helpers
* Accumulated pump timing/volume tracking

The source/destination attachments are the connection between reservoirs. A separate route object is not required.

## Activation Attachments

`TerraActuatorAttachment` wraps the normal activation-handle lifecycle for higher-level objects and subobjects.

It can store a repeatable activation setup, rate multiplier, and update callback while keeping the underlying handle resident for as long as the request is enabled.

## Rails and Reservoirs

Before enabling, an actuator can be constrained by its attached power rail and reservoir state.

Transfer actuators also check source/destination reservoir conditions through their pump interface.

## Hardware Safety

An actuator object is not a power stage.

Use correctly rated relays, contactors, motor drivers, overload protection, fuses, isolation, dry-run protection, pressure protection, and other independent hardware appropriate to the load.
