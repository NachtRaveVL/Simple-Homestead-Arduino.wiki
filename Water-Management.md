# Water Management

Water management is one of the main Terraduino domains.

The model separates water sources, storage, transfer routes, pumps, and rain capture so each part can be changed without rewriting the whole system.

## Water Sources

`TerraWaterSource` describes a usable source.

It stores:

* Source type
* Priority
* Configured availability
* Level
* Reserve level
* Maximum flow

Possible source types include rainwater, well, municipal, reclaimed, and other configured sources.

Lower numeric priority values are preferred by the water balancer.

## Water Storage

`TerraWaterStorage` adds finite capacity to the general resource model.

It tracks:

* Capacity in liters
* Stored level
* Protected reserve
* Free capacity
* Attachments

Storage types can distinguish a cistern from another tank or reservoir.

## Cisterns

`TerraCistern` is first-class water storage with fill-management behavior.

It adds:

* Fill-start threshold
* Fill-stop threshold
* Overflow safety threshold
* External overflow state
* Total inflow
* Total outflow
* Accumulated overflow

Fill hysteresis prevents the pump from chattering on and off around one level.

The protected reserve limits normal draw-off.

## Water Routes

`TerraWaterRoute` describes one controlled transfer path.

It stores:

* Source object key
* Destination object key
* Destination start threshold
* Destination stop threshold
* Minimum expected flow
* Maximum allowed flow
* Route state
* Attachments

The route can also validate measured flow when it has been commanded on.

This gives the system a place to detect "pump requested, but no useful flow" or a flow value above the configured limit.

## Rain Catchment

`TerraRainCatchment` converts rainfall over a configured catchment area into an estimated captured volume.

The model includes a collection-efficiency factor because not every drop that lands on a roof reaches storage.

The result separates:

* Captured volume
* First-flush discard
* Stored volume
* Overflow

## First Flush

`TerraFirstFlushController` tracks the initial volume that should be diverted from a rainfall event before water is sent to storage.

The discard volume is a plumbing and water-quality design choice. Terraduino only tracks the configured volume and diversion state.

## Water Balancer

`TerraWaterBalancer` can:

* Select the best usable source
* Select a cistern needing fill
* Select a cistern able to supply water
* Evaluate a configured route
* Limit a transfer to safe source/destination capacity

See [[Balancers & Scheduling]] for the decision layer.

## Water Safety

Terraduino can measure and route water.

It does not certify that water is potable.

Any drinking-water treatment, backflow prevention, pressure relief, pump protection, sanitation, or code-required safety equipment must remain independent of the controller.
