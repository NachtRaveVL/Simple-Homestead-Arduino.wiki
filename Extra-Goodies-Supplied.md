# Extra Goodies Supplied

Terraduino includes a few support pieces beyond the controller classes themselves. These are mainly examples, development tests, data/string tools, and optional integration layers used while bringing up a system.

## Examples

The example set is intentionally kept small. Each sketch should demonstrate a distinct use case rather than maintaining several near-duplicate configurations.

### BasicHomestead

Small controller setup showing the normal lifecycle and a few representative Terra objects.

Start here when learning how objects, measurements, reservoirs, and controller registration fit together.

### DataWriter

Demonstrates Terraduino's persistence/data stream path and is useful when exporting library data instead of keeping everything built into Flash.

### RemoteSensor

Shows `TerraRemoteSensor`, externally supplied measurements, and stale/offline handling without tying the sensor object to one transport.

### ThermalStorage

Demonstrates a thermal reservoir and the control objects commonly attached around stored heat.

### WeatherStation

Networked sensor-station example.

The controller owns the weather sensor objects and publishes their measurements through the normal `TerraPublisher` path. WiFi and MQTT are the concrete example transport; the sensor model itself remains independent of MQTT.

### FullSystem

Broader integration example showing multiple reservoirs and connected actuators.

This is also the main debug/logging example. Build it with `TERRA_ENABLE_DEBUG_OUTPUT` when inspecting scheduler stages, actuator activity, and normal controller logging.

## Host Tests

The repository includes a native CMake harness for code that can be tested without an Arduino runtime:

```sh
./tests/run_tests.sh
```

or:

```sh
cmake -S tests -B build-host
cmake --build build-host
ctest --test-dir build-host --output-on-failure
```

The host harness is intentionally limited to standalone code that is meaningful to compile natively. It is not a replacement Arduino compatibility layer.

## Hardware Tests Still Matter

Host tests can catch portable logic and serialization problems, but they cannot validate real GPIO timing, ADC behavior, interrupts, storage hardware, networking stacks, RTCs, pumps, valves, or sensors.

Examples and hardware bring-up remain part of the validation process.

## Enum and String Tools

Terraduino uses the same compact string/enum approach as the sibling controller libraries.

String tables keep repeated text out of normal object code, and generated enum decode data is used for compact JSON/string import paths where supported.

`keywords.txt` is also supplied for Arduino syntax highlighting of the current public Terra types, helpers, and feature flags.

## Optional UI

Terraduino carries the shared tcMenu/display/input infrastructure used by the controller family.

GUI support can be removed with `TERRA_DISABLE_GUI`. The shared adapter layer is present, while Terra-specific screens and menus are still an area that can grow as the controller surface settles.

## Optional Networking

Networking is not required for normal local control.

Terraduino can optionally enable WiFi, ESP-AT WiFi, or Ethernet. MQTT support plugs into `TerraPublisher` for sensor-data output rather than changing the sensor classes themselves.

This keeps a local reservoir or thermal controller useful even when no network stack is compiled in.
