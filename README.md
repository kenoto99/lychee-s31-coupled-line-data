# Isolated-port (S31) sweeps of a coupled-line microstrip sensor loaded with lychee fruit

Raw data for the article "Non-destructive discrimination of storage time in lychee
(Litchi chinensis Sonn.) using the isolated-port response of a coupled-line microstrip sensor".

## Contents

| Folder | Content |
|---|---|
| `Day00_2026-04-30/` | 1000 sweeps, ten NP.1 lychee fruit, first session |
| `Day07_2026-05-07/` | 334 sweeps, incomplete session |
| `Day14_2026-05-14/` | 1000 sweeps, ten fruit, last session |
| `unloaded_sensor_2026-12/` | Sensor without fruit: magnitude and phase of S11, S21, S31, S41, and one two-port Touchstone file |
| `ads_circuit_simulation/` | Circuit simulation of the coupled section (ADS, dielectric loss not included): S11, S21, S31, S41 in dB |

## Instrument and settings

Keysight E5063A vector network analyzer, 100 MHz to 1 GHz, 201 points (4.5 MHz step),
IF bandwidth 70 kHz. Port 1 of the analyzer was connected to Port 1 of the sensor and Port 2 of
the analyzer to the isolated port (Port 3) of the sensor, so the instrument trace S21 is the
sensor response S31. The two remaining sensor ports were terminated in 50 ohm loads.

## File format of the fruit sweeps

Each `.CSV` file is one sweep exported by the analyzer: three header lines, then one line per
frequency point with frequency in Hz, magnitude in dB and a third column that is always zero.

## File numbering

Each fruit was swept 100 times in succession. In the Day 0 and Day 14 folders, files 001 to 100
belong to fruit 1, 101 to 200 to fruit 2, and so on up to 901 to 1000 for fruit 10.
In the Day 7 folder, files 001 to 300 are the complete records of fruit 1 to 3. The remaining
files are partial records, as described in the article. Why the session stopped was not recorded.

## Notes

No physicochemical reference (soluble solids, firmness, moisture or mass loss) was measured.
The unloaded sensor was measured in December 2026, seven months after the fruit sessions.
The date stamp inside the instrument files follows the instrument clock.

## Contact

Kritphon Phanrattanachai, Phetchabun Rajabhat University, kritphon.ai@pcru.ac.th
