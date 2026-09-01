# Rails

Power rails model shared electrical capacity so actuator decisions do not have to treat every load as electrically independent.

## Rail Base

`TerraRail` is a registered object with:

* Rail identity/type
* Power units
* Linked actuator tracking
* Capacity-change signal
* `canActivate()` / `getCapacity()` interface

Actuators attach to their parent rail through the normal attachment mechanism.

## Simple Rail

`TerraSimpleRail` limits how many linked actuators may be active at once.

It tracks:

* Current active count
* Configured maximum active count

This is useful when several similarly sized loads share one supply and a simple concurrency limit is sufficient.

## Regulated Rail

`TerraRegulatedRail` models a measured power budget.

It adds:

* Maximum power
* Power-usage sensor attachment
* Limit-trigger attachment

The rail can reject new actuator activation when its measured/estimated capacity is too heavily used or its limit trigger is active.

## Linkages

Rail capacity follows the actuators linked to the rail. Activation signals update the rail's current usage/count and can fire the capacity signal when available capacity changes.

## Hardware Protection

A rail object is not a breaker, fuse, BMS, current limiter, or overload protector.

Use hardware protection sized for the actual supply, wiring, battery, motor, heater, and environmental conditions.
