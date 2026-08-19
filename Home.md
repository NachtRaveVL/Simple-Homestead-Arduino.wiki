# Terraduino Wiki

Terraduino is a configurable automation controller for homestead resource and environmental systems built around Arduino-compatible microcontrollers. The current version is **Simple-Homestead-Arduino v0.7.0.0**.

The project is aimed at small properties, workshops, gardens, outbuildings, and off-grid or self-sufficiency systems where water, heat, weather, and shared resources need to be monitored or controlled.

A useful way to think about the system is:

**Sensors → Measurements → Triggers / Balancers → Actuators**

At the same time:

**Sources → Routes → Storage → Resource State**

Weather and environmental measurements can influence those resource decisions.

## Main Pages

* [[Controller Overview]] - System architecture, lifecycle, offline operation, and source layout
* [[Objects & Data]] - Object identity, attachments, persistence, factory reconstruction, and calibration
* [[Actuators]] - Pumps, valves, diverters, heaters, circulators, variable outputs, and runtime safety
* [[Sensors]] - Local, callback, pin-backed, environmental, and remote sensors
* [[Water Management]] - Sources, storage, cisterns, routes, rain catchment, and first flush
* [[Environment & Thermal]] - Weather snapshots, dew point, freezing conditions, thermal stores, and circulation loops
* [[Rails]] - Shared electrical-resource tracking
* [[Triggers]] - Threshold and range conditions with hysteresis
* [[Balancers & Scheduling]] - Water-transfer decisions, thermal circulation, and scheduled tasks
* [[Measurements & Publishing]] - Units, logging, publishing, and remote-data freshness
* [[Extra Goodies Supplied]] - Examples, host tests, optional UI, and support tools

## A Useful Mental Model

Terraduino does not treat a homestead as one giant smart-home system.

A cistern is water storage. A well is a source. A route describes where water can move. A pump or valve performs the movement. A level sensor reports what is happening. A water balancer decides whether a transfer makes sense.

The same separation applies to stored heat and weather.

That keeps the project focused on physical resources and infrastructure instead of becoming a general lights, cameras, and consumer-automation framework.

## Offline First

The controller is designed to run locally.

Water routing, cistern logic, thermal circulation, scheduling, logging, and local measurements do not require an Internet connection. Networking can be added when remote sensors, MQTT, remote control, or another external service is actually useful.

## Safety Boundary

Terraduino can coordinate pumps, valves, heaters, and resource limits.

It does not replace pressure relief, pump protection, combustion safety, mains protection, potable-water treatment validation, or any other independent safety system required by the real installation.
