# Extra Goodies Supplied

The Terraduino repository contains examples, source validators, enum tools, UI scaffolding, and host tests in addition to the core source.

## Examples

The current `develop` branch includes practical examples for the main domains.

### `examples/BasicHomestead`

A small introduction to the controller and common object setup.

### `examples/CisternManagement`

Shows source selection, fill hysteresis, protected reserve, route evaluation, and pump control for a cistern.

### `examples/RainwaterCollection`

Shows rain capture, first flush, storage, and overflow accounting.

### Sump Pump Pattern

A sump or drainage controller can be assembled from the existing sensor, trigger, and actuator pieces even when no dedicated sump object is required. A typical setup uses a level sensor or float switches, separate start and stop thresholds, a `TerraPump`, and an optional independent high-water alarm input.

The control pattern is:

1. Start pumping when the sump reaches the configured high level.
2. Keep the pump running while the level falls through the hysteresis band.
3. Stop at the configured low level.
4. Fault or alarm if maximum runtime, pump feedback, flow, or a separate high-water condition indicates that the pit is not being cleared normally.

The real installation should retain independent flood and electrical protection rather than depending only on the controller.

### `examples/ThermalStorage`

Shows differential thermal circulation and storage limits.

### `examples/WeatherStation`

Shows local environmental measurements.

### `examples/RemoteSensor`

Shows transport-neutral remote measurement handling and staleness.

### `examples/FullSystem`

Combines several Terraduino subsystems into a broader controller example.

### `examples/DataWriter`

Provides the current data-writing/export example for persistence and external-data workflows.

### `examples/LocalDashboard`

A transitional local-dashboard example tied to the still-unfinished Terraduino-specific UI layer.

### `examples/UISetup`

Provides the current UI setup scaffold.

The `develop` tree may also contain working or transitional UI examples while the project-specific tcMenu screens are being built.

## Host Tests

Core software tests can run on a development machine:

```sh
cmake -S tests -B build-host
cmake --build build-host
ctest --test-dir build-host --output-on-failure
python3 tests/validate_source.py
```

These tests are useful for water logic, thermal balancing, persistence, factory reconstruction, strings, enum decoding, and other hardware-independent behavior.

## Hardware Tests Still Matter

A host test cannot prove:

* Pump priming
* Sump drawdown rate and float-switch placement
* Real flow
* Valve direction
* Leak behavior
* Pressure transients
* Tank level calibration
* Electrical noise
* Relay or contactor behavior
* Freeze protection
* Real thermal response

Use host tests for logic and real hardware for the parts that depend on plumbing, weather, heat, and electricity.

## Enum and String Tools

The project includes the generated minimum enum trie and the export/check tooling used to keep string decoding synchronized with the enum vocabulary.

## Optional UI

The common tcMenu adapter layer is present.

Terraduino-specific menus and screens remain TODO work.

## Optional Networking

Networking is only required for features that actually use a remote transport.

The base controller remains local and offline-capable.
