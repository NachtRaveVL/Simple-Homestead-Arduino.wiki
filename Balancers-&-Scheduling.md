# Balancers & Scheduling

Terraduino uses balancers for resource decisions and a scheduler for time-based work.

Those are different jobs.

**A balancer answers whether a transfer or circulation action should run.**

**The scheduler decides when a configured task should be evaluated or executed.**

# Water Balancer

`TerraWaterBalancer` works with water sources, routes, and cisterns.

It can choose a usable source based on priority while rejecting a source that is unavailable, faulted, disabled, or at its protected reserve.

It can also choose:

* A cistern that needs fill
* A cistern that can supply water
* A safe transfer amount between two cisterns

## Route Evaluation

A route decision considers both ends of the transfer.

Typical reasons not to run include:

* Source unavailable
* Source at reserve
* Destination already above its stop level
* Destination unable to accept more water
* Route fault

The destination start and stop levels provide hysteresis so a pump does not chatter around one threshold.

## Flow Validation

A water route can compare measured flow with configured minimum and maximum values.

This is useful for detecting a commanded pump with no flow or an unexpectedly high flow condition.

The physical system still needs independent pump and pressure protection.

# Thermal Balancer

`TerraThermalBalancer` evaluates a `TerraThermalLoop`.

The loop starts when the source is sufficiently hotter than the store and stops at the lower differential.

It also respects the configured maximum storage temperature.

# Scheduler

`TerraScheduler` provides two basic task styles:

* Interval tasks
* Daily tasks

An interval task runs after a configured number of milliseconds.

A daily task runs at a configured minute of day and records the last day on which it ran.

## Typical Scheduled Work

Examples include:

* Periodic weather logging
* Daily resource reports
* Pump exercise
* Cistern inspection reminders
* Nightly or morning state changes
* Thermal checks
* Maintenance callbacks

The scheduler itself does not decide whether a pump is safe to run. It should call logic that still evaluates current resource and fault conditions.

## Keeping Time and Control Separate

A scheduled time is permission to check or start a process.

It should not override a low cistern, failed sensor, unsafe temperature, or another interlock just because the clock says the task is due.
