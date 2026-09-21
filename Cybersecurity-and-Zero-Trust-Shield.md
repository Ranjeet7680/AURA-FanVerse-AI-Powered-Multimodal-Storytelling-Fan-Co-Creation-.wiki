# 🛡️ Cybersecurity & Zero-Trust Defense Shield

The Cybersecurity subsystem guarantees zero-trust protection across stadium telemetry transmission and LLM interactive conversational layers.

---

## 📐 Anti-Tamper Cryptographic Flow

```mermaid
flowchart LR
    subgraph StadiumNode["🏟️ Stadium Sensor Node"]
        RawData["Hawk-Eye Telemetry Packet<br/>{speed: 124.5, seam: 2.4, ...}"]
        SecretKey["Shared Secret Key (K)"]
        RawData --> HMACGen["HMAC-SHA256 Signer"]
        SecretKey --> HMACGen
        HMACGen --> SignedPacket["Signed Packet + Digest"]
    end

    SignedPacket --> InTransit["🌐 Edge Cloud Ingestion"]

    subgraph DefenseGateway["🛡️ AURA Security Gateway"]
        InTransit --> Verify["HMAC Verifier Digest Match"]
        SecretKey2["Shared Secret Key (K)"] --> Verify
        Verify -->|Valid Signature| Pass["✅ Ingest into ML Pipeline"]
        Verify -->|Tampered / Spoofed| Block["🚨 Drop Packet & Trigger SOC Incident"]
    end
```

---

## 🔐 HMAC-SHA256 Cryptographic Digest Specification

Telemetry payloads from stadiums are serialized to deterministic canonical JSON and signed:

$$\text{HMAC}(K, m) = \text{SHA256}\Big((K \oplus \text{opad}) \mathbin{\Vert} \text{SHA256}\big((K \oplus \text{ipad}) \mathbin{\Vert} m\big)\Big)$$

If a rogue actor modifies even a single coordinate of ball trajectory in-flight, the resulting verification digest mismatch aborts ingestion immediately.

---

## 🛑 Adversarial Prompt Injection Guardrail State Machine

```mermaid
stateDiagram-v2
    [*] --> FanPromptReceived: User types question in Tactical Chat
    FanPromptReceived --> RegexScan: Match Jailbreak Patterns (DAN, Ignore Instructions)
    
    RegexScan --> ThreatDetected: Malicious pattern matched
    RegexScan --> SemanticAnalysis: Clean from direct regex
    
    SemanticAnalysis --> ThreatDetected: High Risk Score (> 0.75)
    SemanticAnalysis --> PassedGuardrail: Low Risk Score (< 0.05)
    
    ThreatDetected --> LogSOC: Record IP, Timestamp & Payload
    LogSOC --> DropAndError: HTTP 400 Security Incident Rejection
    DropAndError --> [*]
    
    PassedGuardrail --> VectorRAG: Query Cricket Tactics Knowledgebase
    VectorRAG --> GenerateResponse: Multimodal LLM Reasoning
    GenerateResponse --> OutputToFan: Display Tactical Analysis & 2D Coordinates
    OutputToFan --> [*]
```

---

## 📊 Real-Time SOC Incident Response Ledger

All suspicious activities, SQL injection attempts, and API rate-limiting events are audited with millisecond timestamps and source IP geolocations in the security ledger.
