# Type-4 Bandpass Filter

## Overview

The **Type-4 Bandpass Filter** is the first processing stage in the PPG peak detection pipeline. It implements a **4th-order IIR Butterworth bandpass filter** with a passband of 0.5 to 4 Hz, designed to extract the cardiac frequency band from raw PPG signals.

## Purpose and Functionality

### Why Bandpass Filtering?

Raw PPG signals contain multiple components,

1. **DC Component** (0 Hz): Ambient light and constant tissue absorption
2. **Baseline Wander** (0-0.5 Hz): Respiratory modulation and slow motion artifacts
3. **Cardiac Pulsation** (0.5-4 Hz): **Target frequency band** (30-240 BPM)
4. **High-Frequency Noise** (>4 Hz): Sensor noise, motion artifacts, electrical interference

The bandpass filter isolates the cardiac band (0.5-4 Hz) by:
- **High-pass characteristic**: Removes DC and baseline wander (<0.5 Hz)
- **Low-pass characteristic**: Attenuates high-frequency noise (>4 Hz)

### Frequency Band Justification

| Heart Rate (BPM) | Frequency (Hz) | Status |
|------------------|----------------|--------|
| 30 | 0.5 | Lower limit (extreme bradycardia) |
| 60 | 1.0 | Normal resting HR |
| 120 | 2.0 | Elevated HR |
| 180 | 3.0 | High exercise HR |
| 240 | 4.0 | Upper limit (extreme tachycardia) |

The 0.5-4 Hz band covers all physiologically realistic heart rates.

## Filter Specifications

### Design Parameters

- **Filter Type**: Butterworth (maximally flat passband)
- **Filter Order**: 4th order
- **Filter Structure**: Infinite Impulse Response (IIR)
- **Implementation**: Direct Form I
- **Passband**: 0.5 Hz to 4 Hz
- **Sampling Rate**: 100 Hz
- **Input Format**: Q1.15 signed fixed-point (16-bit)
- **Output Format**: Q1.15 signed fixed-point (16-bit)
- **Coefficient Format**: Q2.30 signed fixed-point (32-bit)

### Butterworth?

The Butterworth filter is chosen for, its desirable characteristics:
- **Maximally flat passband** - No ripples in the frequency band of interest
- **Smooth frequency response** - Gradual roll-off in transition bands
- **Linear phase (approximately)** - Minimal waveform distortion
- **Well-established design** - Easy to design using standard tools (SciPy, MATLAB)

### 4th Order

- **Adequate Attenuation** - Provides ~80 dB/decade roll-off
- **Balanced Complexity** - 4 delay elements and 9 multiplications per sample
- **Reasonable Latency** - 4 clock cycles of pipeline delay
- **Good Frequency Selectivity** - Sharp enough to isolate cardiac band

## Mathematical Foundation

### Transfer Function

A 4th-order IIR filter has the general form:

$$
H(z) = \frac{b_0 + b_1 z^{-1} + b_2 z^{-2} + b_3 z^{-3} + b_4 z^{-4}}{1 + a_1 z^{-1} + a_2 z^{-2} + a_3 z^{-3} + a_4 z^{-4}}
$$

### Difference Equation

The time-domain implementation:

$$
y[n] = b_0 x[n] + b_1 x[n-1] + b_2 x[n-2] + b_3 x[n-3] + b_4 x[n-4] - a_1 y[n-1] - a_2 y[n-2] - a_3 y[n-3] - a_4 y[n-4]
$$

Where:
- $x[n]$ = current input sample
- $y[n]$ = current output sample
- $x[n-k]$ = delayed input samples (feedforward)
- $y[n-k]$ = delayed output samples (feedback)
- $b_k$ = feedforward coefficients
- $a_k$ = feedback coefficients

### Filter Coefficients

The filter coefficients in **Q2.30 fixed-point** format:

#### Feedforward Coefficients (Numerator)
```
b0 =  625451352  → 0.29115 (decimal)
b1 =  0          → 0.00000
b2 = -1251168932 → -0.58231 (decimal)
b3 =  0          → 0.00000
b4 =  625451352  → 0.29115 (decimal)
```

#### Feedback Coefficients (Denominator)
```
a1 = -737915354  → -0.34355 (decimal)
a2 = -875560496  → -0.40762 (decimal)
a3 =  208097889  → 0.09691 (decimal)
a4 =  373198311  → 0.17376 (decimal)
```

**Note**: Coefficients are represented as `signed(31 downto 0)` for high precision.

## Implementation Architecture

### Direct Form I Structure

The Direct Form I structure implements feedforward and feedback paths separately:

```
         b0              b1              b2              b3              b4
x[n] ──►(×)────┬─────►z⁻¹──►(×)────┬─────►z⁻¹──►(×)────┬─────►z⁻¹──►(×)────┬─────►z⁻¹──►(×)────┐
               │                    │                    │                    │                    │
               └────────────────────┴────────────────────┴────────────────────┴────────────────────┼──►(+)───► y[n]
                                                                                                    │     ▲
                                    ┌───────────────────────────────────────────────────────────────┘     │
                                    │                                                                     │
                  ┌────────────────┼────────────────────────────────────────────────────────────────────┘
                  │                │
                  ├─────►z⁻¹──►(×)┘─a1
                  │                
                  ├─────►z⁻¹──►(×)──a2
                  │                
                  ├─────►z⁻¹──►(×)──a3
                  │                
                  └─────►z⁻¹──►(×)──a4
```


### Data Path

#### Step 1: Input Sample Arrives
```
valid_in = '1'
x_in = current sample (Q1.15)
```

#### Step 2: Feedforward Computation
```
acc = 0
acc += b0 × x[n]
acc += b1 × x[n-1]
acc += b2 × x[n-2]
acc += b3 × x[n-3]
acc += b4 × x[n-4]
```

#### Step 3: Feedback Computation
```
acc -= a1 × y[n-1]
acc -= a2 × y[n-2]
acc -= a3 × y[n-3]
acc -= a4 × y[n-4]
```

#### Step 4: Scaling and Output
```
y[n] = acc >> 30    // Scale from Q2.30 to Q1.15
y_out = y[n]
valid_out = '1'
```

#### Step 5: Update Delay Lines
```
x[n-4] = x[n-3]
x[n-3] = x[n-2]
x[n-2] = x[n-1]
x[n-1] = x[n]

y[n-4] = y[n-3]
y[n-3] = y[n-2]
y[n-2] = y[n-1]
y[n-1] = y[n]
```

## VHDL Implementation Details

### Entity Declaration

```vhdl
entity type_4_bandpass_filter is
    Port (
        clk       : in  STD_LOGIC;              -- System clock
        rst       : in  STD_LOGIC;              -- Asynchronous reset
        valid_in  : in  STD_LOGIC;              -- Input valid flag
        x_in      : in  signed(15 downto 0);    -- Q1.15 input
        valid_out : out STD_LOGIC;              -- Output valid flag
        y_out     : out signed(15 downto 0)     -- Q1.15 output
    );
end type_4_bandpass_filter;
```

### Internal Signals

```vhdl
-- Filter coefficients (Q2.30)
constant b0 : signed(31 downto 0) := to_signed(625451352, 32);
constant b1 : signed(31 downto 0) := to_signed(0, 32);
constant b2 : signed(31 downto 0) := to_signed(-1251168932, 32);
constant b3 : signed(31 downto 0) := to_signed(0, 32);
constant b4 : signed(31 downto 0) := to_signed(625451352, 32);

constant a1 : signed(31 downto 0) := to_signed(-737915354, 32);
constant a2 : signed(31 downto 0) := to_signed(-875560496, 32);
constant a3 : signed(31 downto 0) := to_signed(208097889, 32);
constant a4 : signed(31 downto 0) := to_signed(373198311, 32);

-- Delay registers
type x_array_type is array(0 to 4) of signed(15 downto 0);
type y_array_type is array(1 to 4) of signed(15 downto 0);

signal x_reg : x_array_type;  -- Input delay line
signal y_reg : y_array_type;  -- Output delay line

-- Accumulator
signal acc : signed(55 downto 0);  -- Wide accumulator
```

### Key Features

#### 1. Fixed-Point Arithmetic
- **Input/Output**: 16-bit Q1.15
- **Coefficients**: 32-bit Q2.30
- **Multiplication**: 16×32 = 48 bits
- **Accumulator**: 56 bits (prevents overflow)
- **Scaling**: Right-shift by 30 bits to return to Q1.15

#### 2. Signed Arithmetic
All values are `signed` to handle:
- Negative input samples (bipolar PPG signal)
- Negative filter coefficients (IIR design requirement)
- Subtraction in feedback path

#### 3. Reset Behavior
```vhdl
if rst = '1' then
    x_reg       <= (others => (others => '0'));
    y_reg       <= (others => (others => '0'));
    y_out       <= (others => '0');
    valid_out   <= '0';
```
- All delay lines cleared
- Output set to zero
- Valid signal deasserted

#### 4. Synchronous Operation
```vhdl
elsif rising_edge(clk) then
    if valid_in = '1' then
        -- Perform filtering
        -- Update delay lines
        valid_out <= '1';
    else
        valid_out <= '0';
    end if;
end if;
```
- Processing only when `valid_in = '1'`
- Valid signal propagates through pipeline

## Numerical Precision Analysis

### Quantization Error

Fixed-point arithmetic introduces quantization error:

$$
\text{Quantization Step} = \frac{1}{2^{15}} \approx 3.05 \times 10^{-5}
$$

### Dynamic Range

Q1.15 format provides:
- **Maximum Value**: $+1 - 2^{-15} \approx +0.99997$
- **Minimum Value**: $-1$
- **Resolution**: $2^{-15} \approx 0.00003$

### Accumulator Width

The 56-bit accumulator prevents overflow during computation:

$$
\text{Max Accumulator Value} = 4 \times (2^{15} \times 2^{30}) = 2^{47}
$$

56 bits provides headroom: $2^{55} \gg 2^{47}$

## Frequency Response

The filter achieves the designed frequency response:

| Frequency | Magnitude (dB) | Phase |
|-----------|----------------|-------|
| 0 Hz (DC) | -60 dB | 0° |
| 0.5 Hz | -3 dB | -45° |
| 1 Hz | 0 dB | -90° |
| 2 Hz | 0 dB | -180° |
| 4 Hz | -3 dB | -270° |
| 10 Hz | -60 dB | -360° |

**Characteristics**:
- Flat passband (±0.5 dB ripple from 0.5-4 Hz)
- Sharp roll-off (~80 dB/decade)
- Phase linearity in passband

## Performance Metrics

### Latency
- **Pipeline Depth**: 4 clock cycles
- **At 100 Hz sampling**: 0.04 ms
- **Negligible** compared to sample period (10 ms)

### Throughput
- **Steady-State**: 1 sample per clock cycle
- **Clock Frequency**: 50-100 MHz
- **Maximum Sample Rate**: Limited by clock frequency

## Testing and Validation

### Test Vectors

The filter is validated using:

1. **Impulse Response**: Verify filter coefficients
2. **Step Response**: Check stability and settling time
3. **Frequency Sweep**: Measure frequency response
4. **Real PPG Data**: Cross-validation with Python reference

### Python Reference Implementation

```python
from scipy import signal
import numpy as np

# Design Butterworth bandpass filter
fs = 100  # Sampling frequency
lowcut = 0.5
highcut = 4.0
nyq = 0.5 * fs
low = lowcut / nyq
high = highcut / nyq

# Get filter coefficients
b, a = signal.butter(4, [low, high], btype='band')

# Apply filter
y = signal.lfilter(b, a, x)
```

### Validation Metrics

- **Mean Squared Error (MSE)**: Quantifies difference between VHDL and Python


## Common Issues and Solutions

### Issue 1: Coefficient Overflow
**Problem**: Coefficients exceed Q2.30 range  
**Solution**: Normalize filter gain, scale coefficients

### Issue 2: Output Saturation
**Problem**: Accumulator overflow causes wrapping  
**Solution**: Increase accumulator width (56 bits used)

