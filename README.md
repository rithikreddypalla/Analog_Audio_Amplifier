
# Analog Audio Amplifier

A complete analog audio amplifier project, including simulation, breadboard implementation, and performance analysis. The design features pre-amp, gain, filter, and power amplifier stages, with both theoretical and practical validation.

## Project Overview

This project implements a multi-stage analog audio amplifier, simulated in LTSpice and built on a breadboard. The amplifier is designed for high gain, low distortion, and robust performance, with careful analysis of each stage and the overall system.

## Circuit Stages

- **Pre-Amplifier**: Boosts low-level input signals for further amplification.
- **Gain Stage**: Provides the main voltage amplification.
- **Filter Stage**: Removes unwanted frequency components.
- **Power Amplifier**: Drives the load (speaker) with sufficient power.

## Key Calculations & Observations

- Theoretical current through resistors:  
	$IR_1 + 0.7 + 0.7 + IR_2 = V_{cc} - V_{ss}$  
	For $V_{cc} - V_{ss} = 10V$, $IR = 4.3mA$, resistance ≈ 1kΩ.
- Slight voltage drop observed after power amp stage due to loading effect, matching simulation results.

## Simulation & Practical Results

### Power Amplifier

- **Simulated Gain**:  
	$\text{Gain} = \frac{V_{out}}{V_{in}} = \frac{8.765}{9.020} = 0.971$
- **Breadboard Output**:  
	Input: 8.5Vpp → Output: 8.4Vpp (small voltage drop due to load)

### Overall Amplifier Performance

- **Pre-amp Gain**:  
	$\frac{0.2815}{0.020} = 14.08$
- **Gain Stage Gain**:  
	$\frac{8.867}{0.2815} = 31.50$
- **Filter Stage Gain**:  
	$\frac{8.859}{8.867} = 0.999$
- **Power Amp Gain**:  
	$\frac{8.829}{8.859} = 0.996$
- **Total Circuit Gain**:  
	$\frac{8.829}{0.02} = 441.5$
- **Final Breadboard Gain**:  
	Input: 20mV → Output: 8.4Vpp (gain ≈ 420)

### Frequency Response & Distortion

- **Bode Plot**: Shows overall frequency response of the amplifier.
- **Slew Rate**: 371 kV/s (measured as max rate of output voltage change).
- **Total Harmonic Distortion (THD)**: 5.08% (from FFT analysis).

## Additional Features

- **Mic Circuit**: Designed for better clarity in final audio.
- **Voltage Regulation**: Uses ±12V for filter stage, ±5V (LM7905, LM7805) for pre-amp, gain, and power stages.

## Audio Demo

- [Listen to the amplifier output](https://photos.app.goo.gl/ZfjmpxQzxZpTDDAy8)

## Conclusion

The analog audio amplifier was successfully implemented and tested, with results closely matching theoretical and simulated models. The project demonstrates the design, simulation, and practical realization of a high-gain, low-distortion audio amplifier.

## Files

- `filter.asc`, `gain.asc`, `power_amp.asc`, `preamp.asc`, `merge-finale.asc`: Schematic files
- `bill_of_materials.txt`: List of all components
- `UA741.301`: Op-amp model
- `presentation.mp4`, `Report.pdf`: Project documentation

## License

MIT
