# Triggers

Triggers turn measurements into condition states.

They are useful for questions such as:

* Is the cistern level low?
* Is pressure too high?
* Is the outside temperature below freezing?
* Is flow outside the expected range?
* Is a measured value inside an acceptable band?

## Threshold Trigger

`TerraThresholdTrigger` compares one measurement with a configured threshold.

The comparison mode can represent greater-than, less-than, and the other supported threshold relationships.

## Hysteresis

The trigger includes a hysteresis value.

This keeps a measurement hovering around the threshold from rapidly switching the logical state on and off.

For pumps, valves, and heaters, that reduces unnecessary cycling.

## Range Trigger

`TerraRangeTrigger` uses a low and high boundary.

It is useful when the meaningful condition is a band rather than one edge.

## Invalid Measurements

A trigger should only act on a valid measurement.

An invalid or stale sensor value should not quietly become a confident control decision.

## Triggers Versus Balancers

A trigger answers a state question.

A [[Balancers & Scheduling|balancer]] makes a control decision using several pieces of state.

For example, "cistern below 30%" is a trigger-style question.

"Should the well pump fill this cistern right now, given source reserve, destination level, and route state?" is a water-balancer question.
