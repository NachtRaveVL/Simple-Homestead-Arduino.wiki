# Rails

Power rails give Terraduino a place to model shared electrical infrastructure.

The current rail object is intentionally simple.

## Power Rail

`TerraPowerRail` stores:

* Rail type
* Nominal voltage
* Latest measured voltage
* Enabled state
* Optional enable callback

Rail types can distinguish the common supply being represented while still allowing a custom rail.

## Why Model a Rail

Homestead controllers often have equipment sharing one supply:

* Pumps
* Valves
* Heaters
* Circulators
* Remote-node power
* Battery-backed loads

Representing the supply gives the system a place to track and control that shared infrastructure instead of treating every actuator as electrically independent.

## Rail Enable

A power rail can be enabled or disabled as a logical resource.

The optional callback can connect that state to an external relay, DC distribution controller, or other suitable interface.

## Voltage Monitoring

The rail can also store a measured voltage.

A voltage sensor can be used by application logic to decide whether the supply is healthy enough for a requested operation.

## Hardware Protection Still Comes First

A rail object is not a breaker, fuse, battery-management system, or over-current protector.

Use proper hardware protection for the actual voltage, current, wiring, battery, and environment.
