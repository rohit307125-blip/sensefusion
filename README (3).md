# SenseFusion: AI for Missing-Sensor Intelligence

SpectroV challenge **SNH-AI-04**. A working prototype that keeps reasoning when sensors fail. Instead of reporting "Sensor unavailable", it reconstructs the missing information from the remaining sensors, shows how uncertain it is, and never presents an inference as an observation.

## Demo scenario
A factory motor is watched by four sensors: **Camera, Microphone, Vibration, Temperature**.
The motor has four hidden states: Idle, Normal, Heavy load, Bearing fault.

## How to run
No installation needed. Open `index.html` in any modern browser.
Click **Run failure demo** to see sensors fail one by one and recover.

## How it meets the brief

| Required capability | Implementation |
|---|---|
| Detect missing or degraded modalities | Signal dropout is flagged as Lost. A rolling noise estimate (std of first differences) flags Noisy sensors when noise exceeds 2.5x the baseline. |
| Estimate reliability of remaining modalities | Per-sensor reliability score (baseline noise / current noise), smoothed over time. |
| Generate a temporary representation of missing information | Inverse-variance combination of: ridge regression from healthy sensors, historical mean, and last known value. |
| Quantify uncertainty | Each estimate carries a standard deviation. The UI shows a 95% range. Uncertainty grows the longer a sensor stays missing. |
| Continue operation without presenting inference as observation | Observed values are solid blue with an "Observed" badge. Inferred values are dashed orange with an "AI estimate, not a measurement" label. |
| Recalibrate when the sensor returns | The real reading is compared with the last estimate, the error is logged, and the sensor re-enters the model after a short warm-up. |

## Expected output checklist
- At least three modalities: 4 modalities
- Intentional sensor failure: Drop out, Add noise, Restore buttons and a scripted demo
- Adaptive reconstruction: regression adapts to whichever sensors are still healthy
- Uncertainty visualization: shaded 95% band, plus a value with a plus-minus range

## Fusion
A Bayesian classifier scores the four motor states using observed values and reconstructed values, weighted by their uncertainty. The UI also shows the answer using only real measurements, so the effect of reconstruction is visible.

## Notes
- Sensor data is simulated in the browser. To use real data, replace the simulated readings in the `step()` function with a live feed.
- Reveal hidden truth shows the real value so reconstruction accuracy can be checked. The page also reports how often the 95% range contained the truth.

## Tech
Plain HTML, CSS and JavaScript. No dependencies and no build step.
