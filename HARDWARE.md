# AD5940/AD5941 hardware reference

The source is Analog Devices AD5940/AD5941 datasheet Rev. G (February 2026). Page numbers below are printed datasheet pages. For register layouts and operating procedures, see [REFERENCE.md](REFERENCE.md) and the [register index](registers.tsv).

## Packages and pins (pp. 19–21, 142)

AD5940 uses the CB-56-3 WLCSP, 4.16 × 3.56 mm. AD5941 and AD5941W use the CP-48-4 LFCSP, 7 × 7 × 0.75 mm. Connect the exposed pad to GND per Figure 5. Ball and pin identifiers below follow package top views. PCB land pattern and mechanical tolerances are **not specified** in Rev. G. AD5940 and AD5941 operate from −40°C to +85°C, automotive AD5941W from −40°C to +105°C.

| Signal | AD5940 ball | AD5941 pin | Role |
|---|---|---|---|
| AVDD | A4, F2 | 41, 30 | Tie both analog supply pins together |
| AGND | C4, E3 | 42, 29 | Tie both analog grounds together |
| AGND_REF | D5 | 44 | Analog reference return |
| DVDD | F3 | 6 | Digital core supply, apply before enabling IOVDD |
| IOVDD | G2 | 26 | Digital interface supply |
| DGND | E4, E5, E6 | 13, 23, 25 | Digital ground |
| AVDD_REG | D8 | 5 | Analog regulator capacitor node. Capacitance **not specified** in pin table |
| DVDD_REG_1V8 | G3 | 14 | Digital regulator capacitor node, 470 nF |
| VREF_1V82 | A5 | 43 | ADC reference decoupling, 4.7 µF per pin table. Table 1 testing used 470 nF |
| VREF_2V5 | D7 | 4 | LP reference decoupling, 470 nF |
| VBIAS_CAP | D1 | 31 | 1.11 V ADC common-mode decoupling, 470 nF. Internal bias use |
| VBIAS0 | C7 | 8 | LP DAC bias output, 100 nF |
| VZERO0 | B7 | 9 | LP DAC zero output, 100 nF |
| CE0 | A7 | 47 | Counter electrode, LP potentiostat or HS matrix drive |
| RE0 | A8 | 48 | Reference electrode, LP potentiostat feedback or HS positive sense |
| SE0 | A6 | 45 | Working/sense electrode, LP or HS current path |
| DE0 | B6 | 46 | Alternate HS TIA input and feedback access |
| RCAL0 | C1 | 32 | External calibration resistance terminal A |
| RCAL1 | B1 | 33 | External calibration resistance terminal B |
| RC0_0 | C8 | 3 | LP TIA feedback |
| RC0_1 | B8 | 2 | LP TIA output |
| RC0_2 | C6 | 1 | LP TIA filter terminal, may float |
| AIN0 | D2 | 39 | ADC/matrix |
| AIN1 | B3 | 38 | ADC/matrix |
| AIN2 | A3 | 37 | ADC/matrix and optional LP common-mode path |
| AIN3/BUF_VREF1V8 | B5 | 36 | ADC/matrix or buffered 1.82 V output |
| AIN4/LPF0 | B4 | 40 | ADC or LP TIA output filter capacitor |
| AIN6 | C5 | — | AD5940 analog input |
| AFE1 | B2 | 34 | Auxiliary analog |
| AFE2 | C2 | 35 | Auxiliary analog |
| AFE3 | A2 | 27 | Auxiliary analog |
| AFE4 | A1 | 28 | Auxiliary analog |
| CS | F7 | 15 | Active-low SPI selection |
| SCLK | F8 | 16 | SPI clock input |
| MOSI | E7 | 17 | SPI input |
| MISO | E8 | 18 | SPI output |
| RESET | F1 | 22 | Active-low reset input |
| XTALI | G5 | 11 | Crystal input |
| XTALO | G6 | 12 | Crystal output |
| GPIO0 | F5 | 19 | Multiplexed digital I/O |
| GPIO1 | D6 | 20 | Multiplexed digital I/O |
| GPIO2 | E1 | 21 | Multiplexed digital I/O |
| GPIO3–7 | E2, G7, F6, F4, G4 | — | AD5940-only GPIOs in ascending order |
| DNC | C3, D3, D4, G1, G8 | 7, 10, 24 | Leave unconnected |

Order AD5940BCBZ-RL/RL7 in reels of 5000/1500, or AD5941BCPZ-RL7 and AD5941WBCPZ-RL7 in reels of 750. AD5941BCPZ packing quantity is **not specified**. Evaluation boards include EVAL-AD5940BIOZ, EVAL-AD5940ELCZ, and EVAL-AD5941ELCZ.

## Operating and stress limits (pp. 7, 13–18)

- Operating AVDD/DVDD 2.8–3.6 V, nominal 3.3 V, AVDD–DVDD difference ≤0.3 V. IOVDD 2.8–3.6 V or 1.62–1.98 V. At high IOVDD, GPIO input VIL ≤0.25×IOVDD and VIH ≥0.57×IOVDD, output VOL ≤0.35 V at 2 mA sink, VOH ≥IOVDD−0.4 V at 2 mA source. At 1.8 V I/O, input ratios 0.3/0.7 and output limits 0.45 V / IOVDD−0.5 V at 1 mA. GPIO input capacitance typ 10 pF. Pull-up 30–130 µA at VIN=0 V and DVDD=3.6 V, pull-down 30–100 µA at VIN=3.3 V. Digital input leakage typ 1 nA with pulls off, max magnitude 5 nA at high and 10 nA at low.
- DVDD POR power-on threshold min/typ/max 1.59/1.62/1.72 V. Power-down threshold 1.799/1.8/1.801 V, hysteresis typ 10 mV. Power-up timing parameter 110 ms between trip thresholds as qualified in Table 1. External RESET pulse ≥1 µs. After hibernate, ADC wake to conversion typ 80 µs, max 180 µs. Table 4 gives SPI wake typ 22 µs, while Table 1 lists AFE wake-up to SPI as typ 30 ms. The relationship between those two entries is **not specified**.
- Internal HFOSC 16/32 MHz, typ ±0.5%, max ±3%. Internal LFOSC typ 32.768 kHz, typ ±5%, max ±15%. Crystal option 16/32 MHz. XTALI thresholds are typically 1.1/1.7 V. XTALI/XTALO capacitance appears as typ 10 pF in digital input specs and typ 8 pF in oscillator specs. External interrupt minimum pulse 7 ns level-triggered or 1 ns edge-triggered.
- Absolute maximum AVDD, DVDD, and IOVDD span −0.3–3.9 V relative to their grounds. Analog input −0.3 V to AVDD+0.3 V. Digital input/output −0.3 V to DVDD+0.3 V as listed. AGND−DGND within ±0.3 V. Aggregate GPIO source/sink separately limited to 30 mA. Storage −65°C to +150°C. TJ max 150°C. MSL3, J-STD 020E. HBM/FICDM/MM 4 kV/750 V/100 V. Simulated θJA/θJC is 33.0702/0.0642°C/W for WLCSP and 32.03/2.85°C/W for LFCSP.
- SPI is capped at 12.5 MHz with SCLK < system clock (Table 4 and p. 104). Timing limits in ns are CS↓ to initial MISO setup ≤190, CS↓ to SCLK ≥5, SCLK high and low each ≥40, period ≥80, SCLK↓ to MISO ≤27, MOSI setup/hold about SCLK↑ each ≥5, last SCLK↓ to CS↑ ≥19, CS high between frames ≥80.

## Analog design bounds (pp. 7–13)

- ADC external pin and common mode 0.2–2.1 V. Pseudo-differential absolute limits relative to VBIAS_CAP at PGA gains 1/1.5/2/4/9 are 0.9/0.9/0.6/0.3/0.133 V. TIA channel current range 50 pA–3 mA with appropriate gain and headroom. Acquisition input capacitance typ 40 pF. Input leakage (−40°C to +85°C) at AINx up to ±1.5 nA, CE0/RE0/SE0/DE0 up to ±6 nA. Up to +105°C the respective limits are ±3.5 nA and ±8 nA. During ADC operation listed input current is typ ±2 nA, max ±8 nA. After channel switching allow at least 20/40/60 µs at analog filter 250/100/50 kHz, plus digital filter settling.
- At PGA 1.5, normal-mode ADC INL −4/+4 LSB (typ ±2), DNL −0.99/+2.5 LSB (typ ±0.9). PGA 9 INL −5.6/+4.7 LSB (typ ±2). Low-power offset −600/+600 µV (AIN3 −620/+880 µV), HP offset −1.1/+1.4 mV. Low-power full-scale error −1000/+800 µV (AIN3 −1000/+1000 µV), HP −2.2/+1.82 mV. Internal-channel full-scale error typ 0.2% FS, max 0.75% FS. Offset drift typ ±3 µV/°C, gain drift −3/+3 µV/°C. HP endpoint accuracy depends on user calibration. PGA mismatch min/typ/max for 1→1.5 and 1.5→2 is −0.2/+0.1/+0.3%. For 2→4 and 4→9 it is −0.65/+0.2/+0.65%.
- ADC dynamic test uses 20 kHz sine, 200 kSPS and gain 1.5 unless identified otherwise. SNR typ 80/76/70 dB for gain groups {1,1.5,2}/{4}/{9}. THD typ −84 dB, peak spur and adjacent-channel crosstalk typ −86 dB. Input noise density typ 800 nV/√Hz with chopping, 400 nV/√Hz without.
- LP TIA and potentiostat input common mode 0.3 V to AVDD−0.6 V, output 0.3 V to AVDD−0.4 V. CE0 source/sink ±750 µA normal or ±3 mA high current. TIA/LPPA bias current typ/max 80/200 and 20/150 pA. Offset typ/max 50/150 µV, typ drift 1 µV/°C. At unity gain, 0.1–10 Hz noise typ 1.6 µV p-p normal, 2 µV p-p half power. Clamp/short-to-ground typ 20/12 mA.
- HS TIA input common mode 0.3 V to AVDD−0.7 V, output 0.2 V to AVDD−0.4 V. Bias current typ 1 nA. Sink/source ±3 mA. Size RTIA to keep output <±0.9 V around bias at PGA=1 and inside the ADC differential range for the chosen PGA. Clamp/short-to-ground typ 17/12 mA. Excitation amplifier clamp/short typ 15/10 mA. For each overload clamp the allowable event is at most once per hour, under 5 s.
- LP RLOAD settings 0/10/30/50/100 Ω have measured min/typ/max 0.01/0.08/0.15, 9.8/11.7/13.5, 28/33.8/39, 48/55/63, and 88/110/130 Ω. LP RTIA initial accuracy −5/+20%, drift typ ±100 ppm/°C. In the 200 Ω selection at RLOAD=100 Ω the RTIA result is 100/120/140 Ω. HS SE0 RTIA tolerance magnitude typ 20%, drift ±200 ppm/°C. HS SE0 100 Ω RLOAD is 102/110/116 Ω with typ ±160 ppm/°C drift. On DE0 the 100/200 Ω RTIA settings measure 100/135/170 and 190/250/320 Ω. DE0 RLOAD 0/10/30 Ω measures 0.001–0.15, 5–11, and 26.5–37.6 Ω (32.6 Ω typ at 30 setting). For the 50 and 100 Ω settings accuracy is typ ±15%, max 40%. Use the register encoding tables for programmed selections.
- LP DAC outputs 0.2–2.4 V at 12 bits and 0.2–2.366 V at 6 bits. Keep ≥0.4 V headroom from AVDD, or ≥0.6 V when driving LP TIA or LP potentiostat. Output impedance typ 1.65 MΩ. Quarter-to-three-quarter-scale settling to ±2 LSB12 is typ 1.5 s at 100 nF and typ 500 µs unloaded. 12-/6-bit INL limits are −3.5/+3 and −3.5/+2 LSB. DNL limits are −0.99/+2.5 and ±0.5 LSB (monotonic). Single output offset ±7 mV max and typ ±5 µV/°C drift. VBIAS0 relative to VZERO0 offset −2/+2.6 mV and gain error typ/max ±0.2/±0.5%.
- HS excitation DAC nominal code range 0x200–0xE00. Common-mode 0.2 V to AVDD−0.6 V. At gain 2 positive full-scale endpoint 600/630/650 mV (min/typ/max), negative −660/−640/−620 mV. Typical midscale offset is ±25 mV. At gain 0.05 typ endpoints ±15.1 mV and typ midscale offset ±0.5 mV. Reconstruction filter 50/100/250 kHz, typ ±5% corner accuracy. External loading at SE0/DE0/AINx/RCALx ≤100 pF below 80 kHz, ≤80 pF above 80 kHz, subject also to the test topology limits below.
- 2.5 V LP and 1.82 V HP references are ±5 mV max at 25°C, with typ/max temperature-coefficient magnitudes 10/25 and 5/20 ppm/°C, respectively. 1.11 V ADC common-mode accuracy ±5 mV max, temperature coefficient bounded by ±20 ppm/°C. Typical DC/AC PSRR at 1 kHz for 2.5 V, 1.82 V, and 1.11 V is 70/48, 85/60, and 80/60 dB (‘50 mV p-p’ ripple test).
- Matrix on-resistance typ/max is 35/70 Ω for D/DR0, 40/80 Ω for T/TR1 (30/52 Ω for T5/T7), and 1/5 kΩ for P/N. At pin bias 0.3 V, leakage typ 370 pA off and 530 pA on (2 nA max on). Internal temperature readout resolution typ 0.3°C, accuracy typ ±2°C after single-point user calibration and measurement immediately after hibernate exit.

## Noise, impedance, and power (pp. 8–17, 24)

RMS ADC noise in µV, gain order [1, 1.5, 2, 4, 9]. Measurements use the internal 1.82 V reference.

| Update Hz | Sinc3/Sinc2 OSR | RMS noise µV | Settling without/with mains notch |
|---:|---|---|---|
| 200000 | 4 / off | 72.43/49.732/37.83/18.93/8.62 | 16.25/16.25 µs |
| 9090 | 4 / 22 | 29.29/19.59/10.4/6.687/4.42 | 236.25/236.25 µs |
| 900 | 5 / 178 | 24/17.11/12.832/6.416/1.018 | 2.245/37 ms |

For input range ±V, RMS effective bits = log2(2V / σ), p-p effective bits = log2(2V / (6.6σ)). σ is RMS input-referred noise in volts.

- High-bandwidth DFT test conditions use Z=1 kΩ (0.1%), 10 mV RMS sine, RTIA=5 kΩ, RCAL=200 Ω (1%, 5 ppm/°C), 8192 samples, Hann enabled. HSDACCON[8:1]=0x1B in LP, 0x07 in HP. Magnitude typ ±1% from 1 to <10 Hz, typ ±0.2% from 10 Hz to 20 kHz, −1.25/+1.25% with typ ±0.2% from 20–200 kHz. Phase min/typ/max −0.3/±0.1/+0.3°. Rated high-speed excitation range 0.015 Hz–200 kHz, amplifier bandwidth typ 3 MHz.
- Three-resistor star benchmarks are typ ±0.5% magnitude and ±0.5° phase with all arms 2.2 Ω, 0.1 Hz–200 kHz. Typ ±0.2% and ±0.2° with all arms 100 Ω, 100 Hz–200 kHz. In Fig. 17, R1 connects to D, R2 to P, R3 to the shared T/N node, and all three join at the star center. C1 and C2 shunt D and P to ground. The triples (R2+R3 limit, R1 limit, capacitance max) are (100 Ω, 100 Ω, 100 pF), (500 Ω, 100 Ω, 50 pF), and (1600 Ω, 800 Ω, 40 pF) at ≥1 kHz for the last triple.
- The four-wire isolated test uses a 1 kΩ DUT, 50 kHz, 0.6 V p-p, RTIA=1 kΩ, CTIA=32 pF, CISO1=15 nF, CISO2/3/4=470 nF, RLIMIT=1 kΩ, typ magnitude error 0.26%, phase error 1°. The LP loop test uses a 100 kΩ DUT, 100 Hz, 1.1 V p-p, RTIA=100 kΩ, CTIA=100 nF, CISO1=15 nF, CISO2=470 nF, RLIMIT=1 kΩ, typ error ±0.3%, standard deviation 450 Ω. Specified LP frequency interval 1–300 Hz under these test conditions.
- AVDD idle 0.56 mA typ / 0.74 mA max. Hibernate typ 8.5 µA with LP analog and LFOSC, 6.52 µA with limited LP bias blocks and LFOSC in the stated half-power configuration, 1.82 µA with wake timer alone. Continuous impedance engine typ 9.1 mA. Duty-cycled examples typ 106 µA (50 kHz, 2048 DFT points, 1 Hz output) or 65 µA (100 Hz LP excitation, 16 DFT points, 4 Hz output).
- Typical additional currents are ADC 1.5/3.45 mA at 16/32 MHz ADC clock, HSTIA 0.3/0.9 mA in LP/HP, HSDAC plus excitation instrumentation/buffer 2.2/4.5 mA, DFT 550 µA, LP reference 1.65 µA, LP DAC 2.3 µA excluding load, each LP amplifier 2/1 µA normal/half-power.
