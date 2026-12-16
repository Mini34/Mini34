# Hi, I'm Mina Soliman

[**minasoliman.ca**](https://minasoliman.ca/) · [Projects](https://minasoliman.ca/projects.html) · [3D workbench](https://minasoliman.ca/workbench.html)

I'm an Electrical Engineering student at the University of Toronto. I built a
[Pico 2 W bench instrument](https://minasoliman.ca/pico.html) to measure power and
RC transients. With UT Wind, I [simulated converter startup](https://minasoliman.ca/ut-wind.html)
to check when to connect the load.

I'm preparing for Summer 2027 internships and co-ops in electrical/computer
engineering, embedded systems, controls, software, and technology.

## Hardware on my bench

[**Pico 2 W instrument**](https://github.com/Mini34/pico-2w-power-transient-analyzer) · [Calibration and measurements](https://minasoliman.ca/pico.html)

I measured RC time constants of 1.076–1.079 s on the physical prototype. I checked voltage against five reference points and current against a separate shunt measurement.

## Featured engineering projects

I use repeatable simulations and automated tests to check each project below.

### [Power Quality Lab](https://github.com/Mini34/power-quality-lab)

A tested AC-signal analysis toolkit that calculates RMS voltage and current, active and
apparent power, power factor, and frequency before classifying voltage sag, swell,
no-load, and low-power-factor conditions.

[Interactive demonstration](https://minasoliman.ca/workbench.html#bench-quality)

**Evidence:** electrical calculations · signal processing · Python · automated tests

### [Microgrid Controller Simulation](https://github.com/Mini34/microgrid-controller-sim)

A deterministic controller for solar, battery, grid, and load power flows. It models
state-of-charge limits, charging constraints, a hard grid-import limit, peak shaving,
grid outages, exports, explicit load shedding, and power-balance checks.

[Interactive demonstration](https://minasoliman.ca/workbench.html#bench-microgrid)

**Evidence:** power systems · controls logic · energy constraints · simulation

### [CAN Bus Anomaly Lab](https://github.com/Mini34/can-bus-anomaly-lab)

A defensive CAN-network simulator and intrusion detector that identifies unknown
message IDs, implausible message rates, invalid payload ranges, rolling-counter
violations, and timestamp regressions without connecting to a live vehicle network.

[Interactive demonstration](https://minasoliman.ca/workbench.html#bench-can)

**Evidence:** computer engineering · embedded networks · cybersecurity · testing

## Additional work

- [Trailhead Customer Support API](https://github.com/Mini34/trailhead-claude-support-api) — tested FastAPI service with deterministic business rules, retrieval, structured escalation, and CI · [Interactive demonstration](https://minasoliman.ca/workbench.html#bench-trailhead)
- [Digital Citizen Reflection](https://mini34.github.io/digital-citizen-reflection/) — a four-step activity on responsible technology use

## Current technical focus

- Electrical measurements, power systems, instrumentation, and controls
- Python, C/C++ fundamentals, data structures, and testable software design
- Embedded communication protocols and secure-by-design engineering
- Git, GitHub Actions, technical documentation, and reproducible results

## What I value

I document assumptions, separate simulations from physical results, test important
behaviour, and make projects straightforward for another person to run and review.
