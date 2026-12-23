# MoSEL-reps
# MoSEL: Monitoring of Structures with Embedded Learning
 
MoSEL is an AI-based trend prediction model for **NESHA** (Network Embedded System for Structural Health Analysis), a low-cost ESP32 structural health monitoring prototype. NESHA reacts when its Composite Strain Index (CSI) crosses a threshold. MoSEL looks at the last few readings and predicts the CSI a few readings ahead, so a Warning or Danger can be flagged before the threshold is crossed.
 
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR-USERNAME/YOUR-REPO/blob/main/notebooks/MoSEL.ipynb)
 
## Status
 
Software first. The hardware data does not exist yet, so MoSEL currently trains on **simulated** sensor runs. Simulated results only show that the pipeline works. They are not experimental results.
 
## What it does
 
- Simulates loading runs (ramp, steps, overload, two cycles) with sensor noise, drift and ultrasonic outliers, in the same format as the NESHA serial log.
- Builds sliding windows of the last 10 readings (load, distance, temperature, CSI) and predicts the CSI 5 readings ahead.
- Maps the predicted CSI to Safe / Warning / Danger / Failure with the NESHA thresholds (25, 40, 60).
- Compares three models on held-out runs: a naive baseline (CSI stays the same), a Random Forest, and a GRU in PyTorch.
- Reports MAE, condition accuracy, early-warning lead time, missed runs and false-alarm runs.
 
## Run it
 
1. Open `notebooks/MoSEL.ipynb` in Google Colab (use the badge above after you replace the placeholders).
2. Run all cells. Everything is shown in the notebook output and nothing is downloaded.
 
## Use real hardware data
 
1. Make the ESP32 print one CSV line per reading: `load,distance,temp,csi,condition`.
2. Log it on your PC with `python tools/nesha_trend_ml.py log` (set `PORT` in the script).
3. In the first code cell of the notebook, set `DATA_SOURCE = "csv"` and upload `nesha_log.csv`.
4. If your firmware scales readings before applying the CSI weights, edit the `csi_from` function in the same cell.
 
## Data format
 
`time,load,distance,temp,csi,condition`. A pause of more than 10 seconds between readings starts a new run.
 
## Repository layout
 
```
notebooks/MoSEL.ipynb          main notebook (simulator, models, results)
tools/nesha_trend_ml.py        serial logger for the ESP32 (run on your PC)
requirements.txt
```
 
## Roadmap
 
- [ ] Log real runs from the NESHA prototype and retrain
- [ ] Report results from real data only
- [ ] Move a compact model onto the ESP32 (embedded deployment)
- [ ] Send predictions to an IoT dashboard over Wi-Fi
 
## Related
 
NESHA hardware: ESP32 DevKit V4, load cell with HX711, HC-SR04 ultrasonic sensor, LM35 temperature sensor, four LEDs and a buzzer. CSI = 0.4 x load + 0.3 x distance + 0.3 x temperature.
 
