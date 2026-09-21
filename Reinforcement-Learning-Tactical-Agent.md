# 🤖 Reinforcement Learning Tactical Agent

The Reinforcement Learning Tactical Agent optimizes dynamic cricket fielding configurations using an episodic Markov Decision Process (MDP) and Bellman Q-Learning.

---

## 📐 RL Bellman Optimization Loop

```mermaid
flowchart LR
    subgraph Environment["🏏 Cricket Field MDP Environment"]
        State["State (s):<br/>• Batter Tendency (Off/Leg/360)<br/>• Bowler Type (Pace/Spin)<br/>• Innings Phase (PP/Mid/Death)<br/>• Match Pressure (Run Rate)"]
    end

    subgraph Agent["🤖 Q-Learning Tactical Agent"]
        Policy["Q-Table / ε-Greedy Policy<br/>Q(s, a)"]
        Bellman["Bellman Equation Update:<br/>Q(s,a) ← Q(s,a) + α[r + γ max Q(s',a') - Q(s,a)]"]
    end

    subgraph ActionSpace["🎯 5 Strategic Field Coordinates"]
        A0["1. Slip Cordon"]
        A1["2. Deep Boundary Lock"]
        A2["3. Inner Ring Squeeze"]
        A3["4. Targeted Leg-Trap"]
        A4["5. Off-Side Wall"]
    end

    State --> Policy
    Policy --> ActionSpace
    ActionSpace -->|"Step & Evaluate Outcome"| Environment
    Environment -->|"Reward: +10 Wicket | +5 Dot | -6 Four | -12 Six"| Bellman
    Bellman --> Policy
```

---

## 🎲 MDP Mathematical Formulation

### 1. State Space $\mathcal{S}$
The state vector $s \in \mathcal{S}$ is composed of 4 discrete variables:
1. **Batter Style** ($b \in \{0, 1, 2\}$): Off-side dominant, Leg-side dominant, 360° all-round.
2. **Bowler Style** ($p \in \{0, 1, 2\}$): Right-Arm Pace, Off-spin, Leg-spin.
3. **Innings Phase** ($m \in \{0, 1, 2\}$): Powerplay (overs 1–6), Middle overs (7–15), Death overs (16–20).
4. **Pressure Index** ($q \in \{0, 1\}$): Low required run rate vs High required run rate.

Total State Space Cardinality: $|\mathcal{S}| = 3 \times 3 \times 3 \times 2 = 54\text{ states}$.

### 2. Action Space $\mathcal{A}$
The agent selects from 5 spatial coordination policies:
* $a_0$: **Ultra-Aggressive Slip Cordon** (3 slips + gully for early breakthroughs).
* $a_1$: **Deep Boundary Lock** (Deep square, deep cover, long-on, long-off).
* $a_2$: **Inner Ring Squeeze** (Tight 30-yard ring to induce false lofted shots).
* $a_3$: **Targeted Leg-Trap** (Deep backward square, short mid-wicket, fine leg).
* $a_4$: **Off-Side Cover Wall** (Deep cover, deep point, extra cover, third man).

---

## 📈 Bellman Value Iteration

The agent updates its action-value function $Q(s, a)$ upon observing transition tuple $(s, a, r, s')$:

$$Q(s, a) \leftarrow Q(s, a) + \alpha \left[ r + \gamma \max_{a' \in \mathcal{A}} Q(s', a') - Q(s, a) \right]$$

* **Learning Rate ($\alpha$)**: $0.15$
* **Discount Factor ($\gamma$)**: $0.90$
* **Exploration Rate ($\epsilon$)**: Decays from $0.25$ down to $0.05$ as episodes progress.
