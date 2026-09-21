# 🚀 API Reference & Cloud Deployment

AURA FanVerse is packaged as containerized microservices built for elastic auto-scaling during peak ICC World Cup broadcast traffic.

---

## 📐 Cloud Infrastructure Topology

```mermaid
flowchart TD
    subgraph EdgeIngest["Edge CDN & Ingestion Nodes"]
        Cloudflare["Cloudflare Edge Workers (DDoS & TLS 1.3 Termination)"]
        VideoCDN["HLS / DASH Video Chunking CDN"]
    end

    subgraph KubernetesCluster["Scalable Container Pods (GCP / AWS)"]
        FastAPI_Pod1["FastAPI Core Pod 1"]
        FastAPI_Pod2["FastAPI Core Pod 2"]
        AIML_Worker["PyTorch & Deep Learning GPU Pod (T4 / A10G)"]
        RL_Worker["Q-Learning Tactical Inference Worker"]
        RedisCache["Redis In-Memory State & PubSub (<5ms)"]
    end

    subgraph StorageLayer["Data & Persistence Layer"]
        Postgres["PostgreSQL (Athlete Profiles & Fan Passports)"]
        VectorDB["Qdrant / ChromaDB (Cricket Tactical Embeddings)"]
        ObjectStore["S3 / GCS (Rendered 9:16 Highlight MP4s)"]
    end

    Cloudflare --> FastAPI_Pod1 & FastAPI_Pod2
    FastAPI_Pod1 & FastAPI_Pod2 <--> RedisCache
    FastAPI_Pod1 & FastAPI_Pod2 --> AIML_Worker & RL_Worker
    FastAPI_Pod1 --> Postgres & VectorDB & ObjectStore
    ObjectStore --> VideoCDN
```

---

## ⚡ Core REST & WebSocket Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/aiml/trajectory` | `POST` | Physical ball flight trajectory and action classification prediction. |
| `/api/rl/train` | `POST` | Executes $N$ episodes of Q-learning policy updates on the cricket MDP. |
| `/api/rl/policy` | `GET` | Retrieves optimal fielding formation for batter/bowler/phase state. |
| `/api/security/verify-telemetry` | `POST` | Validates HMAC-SHA256 digital signature on Hawk-Eye packets. |
| `/api/security/soc` | `GET` | Returns live Security Operations Center threat ledger and statistics. |
| `/api/tactical/chat` | `POST` | Conversational tactical reasoning guarded by adversarial prompt firewall. |

---

## 💻 Local Setup & Execution

```bash
# 1. Backend Service
cd server
python main.py

# 2. Frontend Application
cd prototype
npm install
npm run dev
```
