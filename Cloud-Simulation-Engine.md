[[images/cloud_simulation_logo_tagline-640.png]]
<br>
<br>

1. <a href="#overview">Overview</a>
2. <a href="#execution">Execution</a>
3. <a href="#ApDex Score">ApDex Score</a>
4. <a href="#Data Collection">Data Collection</a>

<a name="overview" />

## Overview

Private clouds (aka on-premise, virtualization clusters offering public cloud-like functionality) are an increasingly important part of the enterprise IT infrastructure. These clouds have to be reliable, performant and agile. They are meant to satisfy user Service Level Agreements (SLAs) like public clouds but without the benefit of a large-scale redundant infrastructure. Given this status quo, SLA verification for private clouds through their entire lifecycle (from pre-production validation to maintaining in-production tenant services in the presence of failures, patches, hardware upgrades etc.) becomes very important in ensuring adequate corporate ROI.

The Cloud Simulation Engine Suite offered via VaaS performs this validation of private cloud by simulating "real world" cloud operations. While tenant workload is being executed, various faults and admin operations (e.g. Update, BCDR etc.) are injected in parallel. During the entire execution, data (logs, diagnostics etc.) is being collected and analyzed to ensure Cloud SLA is being met at every stage.

<a name="execution" />

## Execution Steps

<a name="apdex score" />

## ApDex Score

Test passes currently use pass/fail percentages to determine overall SLA and therefore the ‘health’ of the product.  This doesn’t always reflect the actual end user perception of the service.
Apdex calculates a score between 0 and 1 as a measure of performance an end user perceives.  The duration and result of HTTP requests is captured over time then used in the following formula:

Apdex = 
[[images/apdex_formula450.png]]

* T = the ‘tolerable’ threshold is the time that the user may perceive a slowdown, but still accepts the request.
* F = the ‘failure’ threshold at which the performance is not acceptable, or the request has failed.
<br>

We will experiment to find the right values, but in general F is about 3-4 times T.  A good starting values may be 2 seconds and 8 seconds respectively and we will experiment with those values to determine what final Apdex scores mean in our runs. In general, the closer to 1 is better; so >.95 is considered excellent, and >.85 is good.  As we get experience using Apdex we’ll move away from using % passed SLA's and use Apdex.

See more details on Apdex at [http://apdex.org](http://apdex.org)

<a name="Data Collection" />

## Data Collection

The existing FiddlerCapture assembly will be updated to capture session data and periodically calculate and output Apdex scores via Event Tracing for Windows events (ETW). The following settings will be stored in config:

* Apdex.CalculationInterval (timespan) - Duration between outputting scores (default 5 minutes)
* Apdex.Tolerable (timespan) (default 2 seconds)
* Apdex.Failure (timespan) (default 8 seconds)

The following changes will be made to the IFiddlerRPBasedReport interface and usage:

* A new implementation of the interface will be added (RpApdexReport)
* Any implementations will be called concurrently to minimize the time spent inside traced HTTP calls.
* A ‘Start’ method will be added.  The Apdex implementation will use this to start a background thread to output scores at a consistent interval.

The ETW traces will be written to ‘Microsoft-AzureStack-VaaS-Apdex’.  The following events will be logged:

* Test run start
   * Apdex related configuration (above)
* Each collection interval will log two events, one with a summary of results, one with details per resource provider:
   * Resource provider
   * Start Time
   * End Time
   * Request pass count
   * Request tolerate count
   * Request fail count
   * Total requests
   * Apdex score

The output file created and read by the VaaS portal is ‘apdex.csv’ and is stored in the root of the test log folder.


