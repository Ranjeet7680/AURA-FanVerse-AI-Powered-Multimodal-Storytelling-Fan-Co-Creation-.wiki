# 🧠 Deep Learning & Computer Vision Pipeline

The Deep Learning and Vision subsystem is responsible for real-time video stream ingestion, ball flight tracking, biomechanical action recognition, and automated vertical 9:16 cropping.

---

## 📐 End-to-End Vision & Saliency Pipeline

```mermaid
flowchart TD
    Video169["🎥 Raw 16:9 4K Broadcast Stream"] --> FrameSplit["Frame Splitter & Motion Saliency Grid"]
    FrameSplit --> PoseDetect["YOLO-Pose / BlazePose Athlete Landmark Tracker"]
    FrameSplit --> BallDetect["Deep Ball Trajectory & Seam Tracker"]
    
    PoseDetect --> SpatialFusion["Spatial Bounding Box Interpolator"]
    BallDetect --> SpatialFusion
    
    SpatialFusion --> SaliencyCenter["Dynamic Camera Focal Center Calculation"]
    SaliencyCenter --> CropEngine["9:16 Vertical Cropping & Horizon Stabilizer"]
    CropEngine --> TelemetryHUD["HUD Graphics Overlay (Exit Speed, Angle, Distance)"]
    TelemetryHUD --> PublishedReel["📱 9:16 Social Reel Published (<45s Latency)"]
```

---

## 🔬 Physics-Informed Neural Network (PINN) Trajectory Engine

The `DeepTrajectoryEngine` computes ball physics across the 22-yard pitch strip by combining physical differential equations with neural parameter regression:

$$\frac{d^2\vec{r}}{dt^2} = \vec{g} - \frac{1}{2m} \rho C_d A \|\vec{v}\|\vec{v} + \vec{F}_{\text{Magnus}}$$

Where:
* $\vec{g}$: Gravitational acceleration ($9.81\text{ m/s}^2$).
* $\rho$: Ambient stadium air density adjusted for Dubai humidity ($1.18\text{ kg/m}^3$).
* $C_d$: Aerodynamic drag coefficient computed by the neural network ($0.0031$).
* $\vec{F}_{\text{Magnus}}$: Spin turn and seam wobble force vectors.

---

## 🎯 Softmax Action Recognition Classifier

The action classifier categorizes keyframes in sub-15ms into discrete sporting moments:

```
[Feature Vector: Speed, Angle, Field Distance]
                      │
                      ▼
            [Linear Layer 64 → 32]
                      │
                      ▼
               [Softmax Layer]
                      │
       ┌──────────────┼──────────────┐
       ▼              ▼              ▼
BOUNDARY_FOUR   WICKET_CAUGHT   DEFENSIVE_DOT
    (88.4%)         (7.2%)          (4.4%)
```

---

## 🌐 Multilingual Neural Speech Generation Pipeline

```mermaid
sequenceDiagram
    participant Telemetry as 📊 Match Telemetry
    participant LLM as 🧠 Multimodal LLM Scriptwriter
    participant LangSelect as 🌐 Language Dispatcher
    participant NeuralTTS as 🗣️ Neural Voice Synthesizer
    participant AudioStream as 🔊 Web Audio Streamer

    Telemetry->>LLM: Ingest exit velocity (128.4 km/h), player (Smriti Mandhana)
    LLM->>LLM: Compose high-energy 20-second dramatic script
    LLM->>LangSelect: Forward base script
    
    par English Synthesis
        LangSelect->>NeuralTTS: Synthesize English (en-US / en-IN)
    and Hindi Synthesis
        LangSelect->>NeuralTTS: Synthesize Hindi (hi-IN)
    and Telugu Synthesis
        LangSelect->>NeuralTTS: Synthesize Telugu (te-IN)
    and Tamil Synthesis
        LangSelect->>NeuralTTS: Synthesize Tamil (ta-IN)
    and Spanish Synthesis
        LangSelect->>NeuralTTS: Synthesize Español (es-ES)
    and Arabic Synthesis
        LangSelect->>NeuralTTS: Synthesize العربية (ar-SA)
    end
    
    NeuralTTS-->>AudioStream: Synchronize with 9:16 Video Millisecond Timestamps
```

---

## 🏃 3D Biomechanical Skeletal Animation & Bowler Run-Up Rig

```mermaid
flowchart TD
    subgraph SkeletonRig["🦴 3D BIOMECHANICAL SKELETAL HIERARCHY"]
        Hips["Root Pelvis (Hips Pivot: x=0, y=1.05m)"]
        Spine["Spine & Thorax Column (Rotational Flexion ±12°)"]
        ShoulderGirdle["Clavicle & Shoulder Girdle"]
        BowlingArm["Bowling Arm (Rotational Circumduction 360°)"]
        ElbowWrist["Elbow (15° Extension Rule) & Seam Release Wrist"]
        LegStride["Femur, Tibia & Ankle Stride Delivery Ring"]
    end

    subgraph RunUpKinematics["🏃 RUN-UP VELOCITY ACCUMULATION"]
        Approach["Approach Stride: 7-Step Exponential Run-Up Acceleration (v = 0 → 6.2 m/s)"]
        BackfootImpact["Back-Foot Impact: Kinetic Chain Energy Transfer"]
        FrontFootStrike["Front-Foot Plant: Ground Reaction Force Vector (F_GRF = 4.8x Body Weight)"]
        HighArmRelease["High-Arm Release Point: 2.15m - 2.45m Above Pitch Plane"]
    end

    subgraph ThreeAnimation["🎮 THREE.JS WEBGL BONE MATRIX UPDATES"]
        QuaternionRotation["Bone.quaternion.slerp(targetQuat, delta * speed)"]
        PositionDelta["Group.position.z += runUpSpeed * delta"]
        ShadowUpdate["Dynamic Shadow Casting PCFSoftShadowMap at 60 FPS"]
    end

    SkeletonRig --> RunUpKinematics
    RunUpKinematics --> ThreeAnimation
```

