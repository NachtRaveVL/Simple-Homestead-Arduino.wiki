# Balancers & Scheduling

Balancers and the scheduler solve different problems.

**A balancer controls a measured value around a setpoint.**

**The scheduler coordinates reservoir processing from the registered object graph.**

# Balancers

`TerraBalancer` is a subobject that owns:

* Sensor attachment
* Target setpoint
* Target range
* Measurement units
* Increment actuator attachments
* Decrement actuator attachments
* Current balancing state
* Enabled state

The balancer disables its actuator requests when disabled or when its sensor data is too old for the allowed polling-frame window.

## Linear Edge Balancer

`TerraLinearEdgeBalancer` is the current concrete balancer.

It can apply a hard edge or a linear ramp as the measured value moves away from the target range. This works for binary outputs and variable outputs through the same actuator-attachment interface.

Typical uses include temperature conditioning, ventilation, or another process where one set of actuators drives a value upward and another drives it downward.

# Scheduler

`TerraScheduler` is the controller's automatic reservoir scheduler. It is not a generic interval/daily user callback queue.

The scheduler scans registered reservoirs and creates a `TerraTracking` process when a reservoir has relevant linked actuators.

## Tracking Stages

Each tracking process moves through:

* `Init`
* `Assess`
* `Fill`
* `Condition`
* `Distribute`
* `Settle`

`Init` is bookkeeping; the normal process cycle begins at `Assess`.

### Assess

Checks whether the reservoir needs fill, has inbound transfer capability, can be conditioned, or has an outbound destination that needs resource.

### Fill

Represents an inbound-transfer period. The stage ends when the reservoir reaches high/filled state or no valid inbound transfer remains.

### Condition

Used for thermal reservoirs with linked heater/circulator conditioning capability. The stage ends when the reservoir reaches high/filled state or no valid conditioning actuator remains.

### Distribute

Maintains outbound transfer requests while the source is not low/empty and a destination still needs fill.

### Settle

Clears the active stage requests briefly, then returns to `Assess`.

## Actuator Requests

Tracking stages maintain `TerraActuatorAttachment` requests. The attachment keeps its activation handle resident, so the scheduler is using the same actuator mechanism as the rest of the library rather than bypassing it.

## Logging and Time

Stage transitions are reported through `TerraLogger`, including begin/end messages and timing information.

The scheduler also maintains daily twilight state, date-change notifications, and its report interval.
