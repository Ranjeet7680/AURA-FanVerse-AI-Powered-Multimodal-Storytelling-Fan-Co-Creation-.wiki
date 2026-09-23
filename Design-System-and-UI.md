# 🎨 AURA FanVerse: Official Design System & UI Specifications

---

## 🌟 Brand Emblem (SVG Vector Specification)

```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 120 120" fill="none">
  <defs>
    <linearGradient id="auraGlow" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#06B6D4"/>
      <stop offset="50%" stop-color="#A855F7"/>
      <stop offset="100%" stop-color="#EC4899"/>
    </linearGradient>
    <filter id="neonBlur" x="-20%" y="-20%" width="140%" height="140%">
      <feGaussianBlur stdDeviation="3" result="blur"/>
      <feComposite in="SourceGraphic" in2="blur" operator="over"/>
    </filter>
  </defs>
  <rect width="120" height="120" rx="32" fill="#130E24"/>
  <circle cx="60" cy="60" r="44" stroke="url(#auraGlow)" stroke-width="2" opacity="0.4"/>
  <path d="M60 22 L86 78 L72 78 L60 52 L48 78 L34 78 Z" fill="url(#auraGlow)" filter="url(#neonBlur)"/>
  <circle cx="60" cy="40" r="5" fill="#FFFFFF"/>
  <path d="M42 66 L78 66" stroke="#FFFFFF" stroke-width="2" stroke-linecap="round"/>
</svg>
```

---

## 🎨 Color Palette & Tokens

| Token Name | Hex Code | Purpose |
|---|---|---|
| `surface` / `background` | `#151026` | Primary deep obsidian viewport backdrop |
| `surface-container` | `#211c33` | Elevated component card container |
| `surface-container-high` | `#2c273e` | Hover states & interactive button cards |
| `primary` | `#ddb7ff` | Neon lilac highlights & hero headers |
| `primary-container` | `#b76dff` | Main CTA gradients & active states |
| `secondary` | `#ffb0cd` | Electric coral accents & badge highlights |
| `secondary-container` | `#aa0266` | Critical alert pills & live match indicator |
| `tertiary` | `#4cd7f6` | Cyan glow, telemetry HUD & verified badges |
| `on-surface-variant` | `#cfc2d6` | Secondary body text & muted metrics |

---

## 🔤 Typography

* **Headlines & Display:** `Plus Jakarta Sans` (Weights: 600, 700, 800)
* **Body & Telemetry:** `Inter` (Weights: 400, 600)
* **Icons:** `Material Symbols Outlined` (Fill, Weight & Grade enabled)

---

## 📱 Integrated App Screens

1. **Landing & Discover (`mobile_blank`)**: Genesis canon protocol showcase with horizontal story card carousels.
2. **Welcome Loading & Multiverse Sync (`mobile_blank`)**: Shard loading animation (84% $\rightarrow$ 100%) with neural weight synthesis indicators.
3. **Lorekeeper Sign-In (`mobile_blank`)**: Multi-node OAuth (Discord, Google, Apple ID, Web3 Fan Token Wallet) + Neural Face ID quick pass.
4. **Neural Link OTP Verification (`mobile_stack`)**: 6-digit futuristic glowing digit slots with tactile numeric keypad.
5. **Main Multiverse Dashboard (`mobile_tab`)**: Live co-creation rooms, community canon voting polls, and multimodal audio/art streams.
6. **Fan Dossier & Athlete Profile (`mobile_tab`)**: Neon cyber banner, spark balances, canon coherence arcs, and faction applications.
7. **Interactive System & Animation Diagram (`mobile_modal`)**: Real-time 60 FPS interactive SVG circuit and WebGL radar canvas modal triggered via the header console button (`Diagram ⚡`) or `/animation_diagram.html`.

---

## ⚡ 60 FPS Animation & Motion Design Tokens

| Motion Token | Timing / Duration | Curve / Easing | Applied Component |
|---|---|---|---|
| `--ease-fluid-out` | `280ms` | `cubic-bezier(0.22, 1, 0.36, 1)` | Page view transitions & modal entry/exit |
| `--motion-marquee` | `28s` | `linear infinite` | Live tournament marquee ribbon (`marqueeRoll`) |
| `--motion-radar` | `4.0s` | `linear infinite` | 360° tactical pitch radar beam sweep (`radarSpin`) |
| `--motion-badge-float`| `4.5s` | `ease-in-out infinite` | 3D levitating hologram badges & cards (`floatSlow`) |
| `--motion-pulse-glow` | `3.0s` | `ease-in-out infinite` | Circuit node specular neon pulses (`pulseGlow`) |
| `--motion-flow-dash` | `1.4s` | `linear infinite` | Telemetry pipeline circuit dashed conduits (`dashMove`) |
| `--motion-equalizer` | `0.4s – 1.1s` | `ease-in-out infinite alternate` | 5-bar dancing audio spectrum frequency equalizer |

---

## 📐 Motion & Telemetry Choreography Flow

<p align="center">
  <img src="aura_animation_diagram.svg" alt="AURA FanVerse Motion Choreography & System Flow" width="100%" />
</p>

```mermaid
graph LR
    subgraph UIHeader["⚡ 3D Header Console"]
        H1["Tactical Logo & Live Pulse"]
        H2["Fluid Nav Strip (Overflow Auto)"]
        H3["Diagram ⚡ Launcher"]
        H4["6-Lang Dropdown + SFX Mute"]
    end

    subgraph MotionModal["🖥️ 60 FPS Animation Modal"]
        M1["SVG Dash Conduits (1.4s cycle)"]
        M2["HTML5 Particle Canvas (40 Packets)"]
        M3["3D Dubai Stadium Radar & Pitch"]
        M4["6-Language Synapse Ring"]
    end

    subgraph WebAudioEngine["🔊 Procedural Web Audio FX"]
        A1["Click Sine Pulse (520Hz -> 880Hz)"]
        A2["Portal Sweep Triangle (220Hz -> 880Hz)"]
        A3["Success Chime (523Hz -> 659Hz)"]
    end

    H3 -->|"Click / Portal Sweep"| MotionModal
    H4 -->|"Click / Language Switch"| WebAudioEngine
```

