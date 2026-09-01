# Reservoirs

Reservoirs are one of Terraduino's four registered top-level object families. They model finite or effectively infinite water and thermal resources, with transfer and conditioning relationships expressed through normal actuator attachments rather than separate source/route object hierarchies.

## Water Reservoirs

`TerraWaterReservoir` represents finite water storage.

It provides:

* Maximum volume
* Volume units
* Water-volume sensor attachment
* Water-temperature sensor attachment
* Filled trigger
* High trigger
* Low trigger
* Empty trigger
* Filled/high/low/empty signals

`getLevel()` converts the attached volume measurement into a percentage of maximum volume.

The four trigger roles are intentionally separate. `Filled`/`Empty` can represent hard endpoints while `High`/`Low` can represent normal operating thresholds.


## Thermal Reservoirs

`TerraThermalReservoir` represents finite thermal storage.

It provides:

* Maximum temperature used as the reservoir level reference
* Temperature units
* Medium-temperature sensor attachment
* Filled trigger
* High trigger
* Low trigger
* Empty trigger
* Filled/high/low/empty signals

`TerraInfiniteThermalReservoir` provides the corresponding effectively infinite thermal source/sink model. Thermal reservoirs use the same reservoir state and scheduling machinery as water reservoirs rather than a parallel thermal-store hierarchy.

## Infinite Sources and Sinks

`TerraInfiniteWaterReservoir` models a water endpoint that does not need a meaningful percentage level.

With `alwaysFilled = true`, it can represent an effectively inexhaustible source such as a water main or supply line.

With `alwaysFilled = false`, it can represent an external drain/sink where the controller does not need to model downstream storage.

## Transfers

Water movement is represented by `TerraRelayPumpActuator` source/destination attachments.

Pump, valve, and circulator actuator types use this same transfer-capable class. The connection itself therefore lives on the actuator:

```text
Source Reservoir -> Pump / Valve / Circulator -> Destination Reservoir
```

A flow sensor may be attached to the transfer actuator when measured flow is available.

## Scheduler Flow

`TerraScheduler` builds tracking processes for reservoirs that have relevant linked transfer/conditioning actuators.

The normal stages are:

1. `Assess` - Inspect reservoir state and linked actuator demand.
2. `Fill` - Wait for/maintain an inbound transfer when the reservoir is low or empty.
3. `Condition` - Run thermal conditioning when applicable.
4. `Distribute` - Supply another reservoir that is low/empty or already in its fill stage.
5. `Settle` - Release actuator requests briefly before reassessing.

The scheduler derives this from object linkages and source/destination attachments rather than from a separate route registry.

## Sump / Drainage Use

A sump does not need a separate reservoir or actuator class.

A practical setup can use:

* `TerraWaterReservoir` for the pit
* Level sensor and high/low or filled/empty triggers
* `addSumpPumpRelay()` / `TerraRelayPumpActuator`
* An `alwaysFilled = false` infinite water reservoir as the discharge sink when a destination object is useful

`addSumpPumpRelay()` currently uses the normal pump actuator implementation. Application/scheduler logic determines the start/stop behavior from reservoir state.

## Rainwater

Rainfall is currently a sensor-domain measurement; there is no dedicated rain-catchment top-level object in the current model.

A rainwater installation can combine rainfall sensing, one or more water reservoirs, pumps/valves, and trigger thresholds. First-flush plumbing can be controlled with those existing mechanisms where the application needs it, but there is no dedicated first-flush top-level object in the current model.

## Reservoir Safety

Terraduino can supervise storage, transfer, and conditioning; it does not replace physical system safety.

For water systems, use independent overflow paths, backflow protection, pressure relief, pump protection, sanitation/treatment controls, and code-required hardware. For thermal systems, retain independent pressure relief, over-temperature cutoffs, and other equipment safeties.
