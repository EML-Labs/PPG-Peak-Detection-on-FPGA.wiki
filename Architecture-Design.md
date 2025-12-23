# Architecture Overview

## System Architecture

The PPG Peak Detection system is implemented as a **modular, pipelined architecture** where each stage performs a specific signal processing operation. The design follows the principles of **separation of concerns** and **reusability**, making it easy to understand, test, and modify individual components.

## High-Level Signal Flow

```mermaid
graph LR
    A[MAX30102 Sensor] -->|I2C| B[Raw PPG Signal<br/>16-bit @ 100 Hz]
    B --> C[Type-4 Bandpass<br/>0.5-4 Hz]
    C --> D[Absolute Value]
    D --> E[Moving Average<br/>N=30]
    E --> F[Type-1 Lowpass<br/>2 Hz]
    F --> G[Peak Detector]
    G --> H[Peak Output]
    
    style A fill:#e1f5ff
    style B fill:#ffe1e1
    style C fill:#fff4e1
    style D fill:#e1ffe1
    style E fill:#f4e1ff
    style F fill:#ffe1f4
    style G fill:#e1fff4
    style H fill:#ffe1e1
```

## Pipeline Stages

### Stage 1: Raw PPG Input
- **Source**: MAX30102 optical sensor
- **Interface**: I2C communication at 400 kHz
- **Data Format**: 16-bit signed integer (Q1.15)
- **Sample Rate**: 100 Hz (10 ms period)
- **Dynamic Range**: ±32768 (full-scale)

### Stage 2: Type-4 Bandpass Filter (0.5-4 Hz)
- **Purpose**: Extract the cardiac frequency band
- **Type**: 4th-order IIR Butterworth bandpass
- **Passband**: 0.5 Hz to 4 Hz
- **Implementation**: Direct Form I structure
- **Latency**: 4 clock cycles (pipeline depth)
- **Function**: Removes DC offset, baseline wander, and high-frequency noise

### Stage 3: Absolute Value Converter
- **Purpose**: Rectify the signal for peak enhancement
- **Operation**: Maps negative values to positive
- **Latency**: 1 clock cycle
- **Implementation**: Sign-bit checking with two's complement negation


### Stage 4: Moving Average Filter (N=30)
- **Purpose**: Smooth signal and integrate energy
- **Window Size**: 30 samples (300 ms at 100 Hz)
- **Implementation**: Recursive running sum with circular buffer
- **Latency**: 30 clock cycles (window fill time)
- **Function**: Reduces noise while preserving peak structure

### Stage 5: Type-1 Lowpass Filter (2 Hz)
- **Purpose**: Final smoothing and noise reduction
- **Type**: 1st-order IIR lowpass
- **Cutoff Frequency**: 2 Hz
- **Implementation**: Direct Form I structure
- **Latency**: 1 clock cycle
- **Function**: Removes residual high-frequency components

### Stage 6: Peak Detector
- **Purpose**: Identify local maxima (heartbeats)
- **Method**: Comparative peak detection with timing validation
- **Threshold**: Adaptive based on signal level
- **Refractory Period**: 50 samples (500 ms at 100 Hz)
- **Latency**: 2 clock cycles (comparison delay)


## Design Principles

### 1. Modularity
Each processing stage is implemented as an **independent VHDL entity** with:
- Well-defined interfaces (clock, reset, valid signals)
- Self-contained functionality
- No dependencies on other stages
- Reusable across different projects

### 2. Pipeline Architecture
The system uses a **synchronous pipeline** where:
- Each stage operates on one sample per clock cycle
- Valid signals propagate through the pipeline
- Data flows in a single direction
- No feedback loops (except within filters)

### 3. Fixed-Point Arithmetic
All computations use **fixed-point representation**:
- Input/Output: Q1.15 format (1 sign bit, 15 fractional bits)
- Filter coefficients: Q2.30 or Q1.15 depending on precision needs
- Internal accumulators: Extended precision to prevent overflow

### 4. Valid Signal Handshaking
Each stage includes **valid signal propagation**:
```vhdl
valid_in  : in  STD_LOGIC;   -- Input data is valid
valid_out : out STD_LOGIC;   -- Output data is valid
```

## Data Width Evolution

Signal bit-width changes through the pipeline to maintain precision:

| Stage | Input Width | Output Width | Intermediate Width | Reason |
|-------|-------------|--------------|-------------------|--------|
| Bandpass | 16-bit | 16-bit | 56-bit accumulator | Handle multiplication growth |
| Absolute | 16-bit | 16-bit | N/A | Simple negation |
| Moving Avg | 16-bit | 16-bit | 32-bit running sum | Accumulate 30 samples |
| Lowpass | 16-bit | 16-bit | 40-bit accumulator | Handle multiplication |
| Peak Det | 16-bit | 1-bit (flag) | N/A | Binary peak/no-peak |

## Timing and Latency

### Pipeline Latency Breakdown

| Stage | Latency (cycles) | Latency (ms @ 100 Hz) |
|-------|-----------------|----------------------|
| Bandpass Filter | 4 | 0.04 |
| Absolute Value | 1 | 0.01 |
| Moving Average | 30 | 0.30 |
| Lowpass Filter | 1 | 0.01 |
| Peak Detector | 2 | 0.02 |
| **Total** | **38** | **0.38 ms** |

**Note**: The moving average dominates latency due to its 30-sample window fill time. This is acceptable for real-time heart rate monitoring.

### Throughput
- **Steady-State**: 1 sample per clock cycle
- **Sample Rate**: 100 Hz (one sample every 10 ms)
- **Clock Frequency**: Typically 50-100 MHz on Basys3
- **Utilization**: Very low (pipeline mostly idle between samples)

## Resource Utilization

Typical FPGA resource usage on Xilinx Artix-7 (Basys3):

| Resource | Usage | Percentage |
|----------|-------|------------|
| Slice LUTs | 623 | 2.99% |
| Slice Registers | 456 | 0.93% |
| DSP48 Slices | 16 | 17.78% |
| Block RAM | 0 | 0% |

**Notes**:
- DSP blocks can be inferred by synthesizer or implemented in fabric
- No block RAM needed (small delay lines fit in distributed RAM)
- Low utilization leaves room for additional features

## Interface Specifications

### Top-Level Pipeline Interface

```vhdl
entity pipeline is
    Port (
        -- Clock and Reset
        clk       : in  STD_LOGIC;           -- System clock
        rst       : in  STD_LOGIC;           -- Asynchronous reset
        
        -- Input Interface
        valid_in  : in  STD_LOGIC;           -- Input valid flag
        signal_in : in  signed(15 downto 0); -- Q1.15 input sample
        
        -- Output Interface
        valid_out : out STD_LOGIC;           -- Output valid flag
        peak_detected : out STD_LOGIC        -- Peak detection flag
    );
end pipeline;
```

### Component Interface Standard

All components follow this standard interface:

```vhdl
entity component_name is
    Port (
        -- Clock and Reset
        clk       : in  STD_LOGIC;
        rst       : in  STD_LOGIC;
        
        -- Data Interface
        valid_in  : in  STD_LOGIC;
        x_in      : in  signed(15 downto 0);
        valid_out : out STD_LOGIC;
        y_out     : out signed(15 downto 0)
    );
end component_name;
```

## Signal Characteristics Through Pipeline

### Frequency Response

```
Input Signal:
├─ DC Component: Large (ambient light, tissue absorption)
├─ 0-0.5 Hz: Baseline wander (respiration, motion)
├─ 0.5-4 Hz: ★ Cardiac pulsation (target band)
└─ >4 Hz: High-frequency noise, motion artifacts

After Bandpass (0.5-4 Hz):
├─ DC removed
├─ Baseline wander removed
├─ 0.5-4 Hz: ★ Preserved cardiac signal
└─ >4 Hz: Attenuated noise

After Absolute Value:
├─ Signal rectified (all positive)
├─ Peak amplitudes enhanced
└─ Frequency content doubled (second harmonic)

After Moving Average:
├─ Smoothed envelope
├─ Integrated energy
└─ High-frequency noise reduced

After Lowpass (2 Hz):
├─ Clean, smooth peaks
└─ Minimal noise

Peak Detection Output:
└─ Binary pulses at heartbeat locations
```

## Design Trade-offs

### Latency vs. Accuracy
- **Moving Average Window Size**: Larger window → more smoothing but higher latency
- **Filter Order**: Higher order → better frequency selectivity but more delay
- **Choice**: Balanced 30-sample window and 4th-order filter for acceptable latency

### Resource vs. Performance
- **Fixed-Point vs. Floating-Point**: Fixed-point → lower resources but careful scaling needed
- **DSP Blocks vs. Fabric**: DSP blocks → faster but limited quantity
- **Choice**: Fixed-point with Q1.15 format, DSP inference left to synthesizer

### Complexity vs. Robustness
- **Adaptive Thresholding**: Complex algorithms → better noise handling but harder to implement
- **Simple Peak Detection**: Comparative method → easy to implement but requires clean signal
- **Choice**: Multi-stage filtering ensures clean signal for simple peak detector

## Clock and Reset Strategy

### Clock Domain
- **Single Clock Domain**: Entire pipeline runs on one clock
- **Frequency**: Typically 50-100 MHz (much faster than 100 Hz sampling)
- **Advantage**: No clock domain crossing issues

### Reset Strategy
- **Asynchronous Reset**: Reset signal is asynchronous to clock
- **Synchronous Release**: Reset is synchronized internally
- **Behavior**: All registers cleared, pipeline flushed

```vhdl
process(clk, rst)
begin
    if rst = '1' then
        -- Asynchronous reset
        -- Clear all state
    elsif rising_edge(clk) then
        -- Synchronous operation
    end if;
end process;
```

## Scalability and Extensions

The modular architecture allows easy extensions:

### Additional Channels
- Duplicate pipeline for RED/IR channels (SpO₂ calculation)
- Share resources between channels with time-division multiplexing

### Enhanced Algorithms
- Replace peak detector with more sophisticated algorithms
- Add adaptive filtering stages
- Integrate machine learning classification

### System Integration
- Add UART/SPI interface for host communication
- Include display controller for local visualization
- Add memory buffers for data logging

## Summary

The PPG Peak Detection system demonstrates:
- ✅ **Efficient pipeline architecture** with low latency
- ✅ **Modular design** enabling component reuse and testing
- ✅ **Fixed-point arithmetic** optimized for FPGA resources
- ✅ **Multi-stage filtering** for robust peak detection
- ✅ **Scalable design** ready for extensions and enhancements

## Next Steps

- **[Component Implementation Guides](Component-Type4-Bandpass-Filter.md)**: Detailed explanation of each stage
- **[Pipeline Integration](Pipeline-Integration.md)**: How components are connected
- **[Fixed-Point Arithmetic](Fixed-Point-Arithmetic.md)**: Numerical representation details
