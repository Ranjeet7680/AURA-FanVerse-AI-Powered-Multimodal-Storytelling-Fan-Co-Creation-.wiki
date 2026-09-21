# 📊 Analytics, Graphs & Telemetry Pipelines

AURA FanVerse delivers interactive graphical visualizers modeling live win probability, tactical team efficiency, and shot execution geometry.

---

## 📐 Win Probability Deep Neural Architecture

```mermaid
graph LR
    subgraph FeatureInputs["Input Feature Vector (X)"]
        F1["Current Score / Wickets"]
        F2["Balls Remaining"]
        F3["Required Run Rate"]
        F4["Historical Venue Pitch Par Score"]
        F5["Current Bowler vs Batter Head-to-Head"]
    end

    subgraph DeepLayers["Multi-Layer Perceptron (MLP) + LSTM"]
        L1["Dense Layer (128 Neurons, ReLU)"]
        L2["LSTM Temporal Over Memory (64 Hidden Units)"]
        L3["Dropout (0.2 Regularization)"]
        L4["Softmax Output Layer"]
    end

    subgraph Prediction["Real-Time Live Probabilities"]
        P1["Team A Win Probability (%)"]
        P2["Team B Win Probability (%)"]
        P3["Expected Boundary Risk Index"]
    end

    F1 & F2 & F3 & F4 & F5 --> L1
    L1 --> L2 --> L3 --> L4
    L4 --> P1 & P2 & P3
```

---

## 🧭 Dynamic 2D Cricket Oval Coordinate Engine

```mermaid
flowchart TD
    subgraph InputParameters["Live Match State"]
        Bowler["Bowler Action: Right-Arm Off-Spin"]
        Batter["Batter Weakness: Lap Sweep in Air"]
        Over["Match Phase: Death Overs (18.4)"]
    end

    InputParameters --> CoordinateEngine["Polar-to-Cartesian Field Coordinate Calculator"]
    
    CoordinateEngine --> CircleBoundary["Inner 30-Yard Ring Enforcement (Max 4/5 Outside)"]
    CoordinateEngine --> AngleCalc["Boundary Edge Angle Optimization (72m Boundary)"]
    
    AngleCalc --> VisualizerNode["Interactive 2D Pitch Oval Renderer"]
    VisualizerNode --> Fielder1["Fielder 1: Deep Backward Square Leg (Highlight Trap)"]
    VisualizerNode --> Fielder2["Fielder 2: Long-On"]
    VisualizerNode --> Fielder3["Fielder 3: Slip Cordon"]
    VisualizerNode --> FielderOther["Remaining 8 Infielders"]
```

---

## 📈 Visualizer Chart Specifications

1. **Win Probability Swing Curve**: Area chart with dual gradient fills tracking live match swing delta across overs 10 to 16.
2. **Tactical Balance Radar**: Polar chart evaluating 6 core performance dimensions (Powerplay Strike, Dot Ball %, Boundary Frequency, Spin Control, Death Economy, Catch Conversion).
3. **Wagon Wheel & Pitch Scatter**: Visualizing shot direction angles and control percentages to illustrate batter hot-zones.
