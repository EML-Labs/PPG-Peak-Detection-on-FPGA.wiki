```mermaid
flowchart TD
    %% Subgraph: Acquisition
    subgraph Acquisition
        A1[I²C Master MAX30102]
        A2[PPG Sample Buffer]
        A1 --> A2
    end

    %% Subgraph: Preprocessing
    subgraph Preprocessing
        P1[Preprocessing Filter<br/>- Noise removal<br/>- Baseline correction<br/>- Smoothing]
    end

    %% Subgraph: Feature Extraction
    subgraph FeatureExtraction
        F1[Peak Detector<br/>- Detect PPG peaks]
        F2[PPI Calculator<br/>- Calculate Inter-Beat Intervals]
        F1 --> F2
    end

    %% Subgraph: Computation & Output
    subgraph ComputationOutput
        C1[HRV Metrics<br/>- SDNN, RMSSD, pNN50, etc.]
        C2[Output Interface<br/>- Display / UART / BLE]
        C1 --> C2
    end

    %% Data Flow Connections
    A2 --> Preprocessing --> FeatureExtraction --> ComputationOutput
```