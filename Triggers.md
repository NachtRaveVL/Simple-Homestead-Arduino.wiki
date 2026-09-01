# Triggers

Triggers convert an attached sensor measurement into a stable logical state.

Triggers are subobjects, not registered top-level objects. They use `TerraSensorAttachment` and therefore follow the normal identity/attachment path.

## Measurement Value Trigger

`TerraMeasurementValueTrigger` compares one sensor measurement against a tolerance.

It can trigger below or above the configured value depending on `triggerBelow`.

Typical uses include:

* Low reservoir threshold
* High reservoir threshold
* Freeze threshold
* Power limit
* Pressure threshold

## Measurement Range Trigger

`TerraMeasurementRangeTrigger` uses a low and high boundary.

It can trigger outside or inside the configured range, making it useful for acceptable operating bands.

## De-trigger Behavior

The trigger base provides two anti-chatter controls:

* De-trigger tolerance
* De-trigger delay

This lets the trigger require a meaningful move away from the threshold, and optionally a stable period, before returning to its inactive state.

## Reservoir Trigger Roles

Water and thermal reservoirs expose four separate trigger attachments:

* Filled
* High
* Low
* Empty

These are roles, not four trigger subclasses. Any compatible measurement trigger can be attached to the appropriate role.

Keeping the roles separate allows hard endpoint conditions and normal operating thresholds to coexist.

## Rail Limit Trigger

`TerraRegulatedRail` has a limit-trigger attachment used to prevent additional activation when the shared electrical resource is saturated.

## Triggers Versus Balancers

A trigger answers a state question: "has this measurement crossed a condition?"

A [[Balancers & Scheduling|balancer]] continuously determines which direction and intensity should be applied around a setpoint.
