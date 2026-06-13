# 🛒 Flipkart Product Review Chatbot — LLMOps Project

A production-grade **Retrieval-Augmented Generation (RAG)** chatbot that answers product-related queries using real Flipkart customer reviews. Built end-to-end with LLMOps best practices: containerized with Docker, orchestrated with Kubernetes (Minikube), and monitored with Prometheus + Grafana — all deployed on a Google Cloud VM.

---

## 🧠 How It Works

1. **Data Ingestion** — Flipkart product review CSV is converted into LangChain `Document` objects and stored in AstraDB (cloud vector store) using HuggingFace embeddings.
2. **RAG Chain** — On each user query, relevant reviews are retrieved and passed to Groq's LLaMA model to generate a context-aware response.
3. **Conversational Memory** — `RunnableWithMessageHistory` maintains per-session chat history for multi-turn conversations.
4. **Monitoring** — Prometheus scrapes the `/metrics` endpoint exposed by `prometheus_client`, and Grafana visualizes request counts and app health.

---

## 🗂️ Project Structure

```
├── app.py                          # Flask app entry point
├── Dockerfile                      # Container build instructions
├── flask-deployment.yaml           # Kubernetes Deployment + LoadBalancer Service
├── setup.py                        # Package setup
├── requirements.txt
├── data/
│   └── flipkart_product_review.csv # Raw review dataset
├── flipkart/
│   ├── config.py                   # Env-based configuration
│   ├── data_converter.py           # CSV → LangChain Documents
│   ├── data_ingestion.py           # AstraDB vector store ingestion
│   └── rag_chain.py                # History-aware RAG chain builder
├── prometheus/
│   ├── prometheus-configmap.yaml
│   └── prometheus-deployment.yaml
├── grafana/
│   └── grafana-deployment.yaml
├── templates/
│   └── index.html                  # Chat UI (Bootstrap + jQuery)
├── static/
│   └── style.css
└── utils/
    ├── logger.py
    └── custom_exception.py
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **LLM** | Groq — `llama-3.1-8b-instant` |
| **Embeddings** | HuggingFace — `BAAI/bge-base-en-v1.5` |
| **Vector Store** | AstraDB (cloud-hosted Cassandra) |
| **RAG Framework** | LangChain (history-aware retriever + stuff chain) |
| **Backend** | Flask + `prometheus_client` |
| **Frontend** | HTML, Bootstrap, jQuery |
| **Containerization** | Docker (`python:3.10-slim`) |
| **Orchestration** | Kubernetes via Minikube |
| **Cloud** | Google Cloud VM (Ubuntu 24.04 LTS, E2 Standard, 16GB RAM) |
| **Monitoring** | Prometheus + Grafana |

---

## ⚙️ Local Setup

### 1. Clone the Repository
```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
```

### 2. Create and Activate Virtual Environment
```bash
python -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate
```

### 3. Install Dependencies
```bash
pip install -e .
```

### 4. Configure Environment Variables

Create a `.env` file in the project root:
```env
GROQ_API_KEY=your_groq_api_key
ASTRA_DB_APPLICATION_TOKEN=your_astradb_token
ASTRA_DB_API_ENDPOINT=your_astradb_endpoint
ASTRA_DB_KEYSPACE=default_keyspace
HF_TOKEN=your_huggingface_token
HUGGINGFACEHUB_API_TOKEN=your_huggingface_token
```

### 5. Ingest Data into AstraDB (first-time only)

In `app.py`, change:
```python
vector_store = DataIngestor().ingest(load_existing=True)
```
to:
```python
vector_store = DataIngestor().ingest(load_existing=False)
```
Run the app once, then revert to `load_existing=True`.

### 6. Run the App
```bash
python app.py
```
Open `http://localhost:5000` in your browser.

---

## 🐳 Docker

### Build
```bash
docker build -t flask-app:latest .
```

### Run
```bash
docker run -p 5000:5000 --env-file .env flask-app:latest
```

---

## ☸️ Kubernetes Deployment (Minikube on GCP VM)

### Prerequisites
- Docker installed and running
- Minikube installed and started (`minikube start`)
- `kubectl` installed

### Steps

```bash
# Point Docker to Minikube's internal registry
eval $(minikube docker-env)

# Build the image inside Minikube
docker build -t flask-app:latest .

# Create Kubernetes secrets
kubectl create secret generic llmops-secrets \
  --from-literal=GROQ_API_KEY="..." \
  --from-literal=ASTRA_DB_APPLICATION_TOKEN="..." \
  --from-literal=ASTRA_DB_KEYSPACE="default_keyspace" \
  --from-literal=ASTRA_DB_API_ENDPOINT="..." \
  --from-literal=HF_TOKEN="..." \
  --from-literal=HUGGINGFACEHUB_API_TOKEN="..."

# Apply deployment
kubectl apply -f flask-deployment.yaml

# Verify pods
kubectl get pods

# Forward the service port
kubectl port-forward svc/flask-service 5000:80 --address 0.0.0.0
```

Access the app at `http://<VM-External-IP>:5000`.

---

## 📊 Monitoring — Prometheus + Grafana

### Deploy to Minikube

```bash
kubectl create namespace monitoring

kubectl apply -f prometheus/prometheus-configmap.yaml
kubectl apply -f prometheus/prometheus-deployment.yaml
kubectl apply -f grafana/grafana-deployment.yaml

# Access Prometheus (port 9090)
kubectl port-forward --address 0.0.0.0 svc/prometheus-service -n monitoring 9090:9090

# Access Grafana (port 3000)
kubectl port-forward --address 0.0.0.0 svc/grafana-service -n monitoring 3000:3000
```

### Configure Grafana
1. Open `http://<VM-IP>:3000` — login with `admin / admin`
2. Go to **Settings → Data Sources → Add Data Source**
3. Choose **Prometheus**
4. Set URL: `http://prometheus-service.monitoring.svc.cluster.local:9090`
5. Click **Save & Test**

The app exposes an `http_requests_total` counter at `/metrics` which Prometheus scrapes every 15 seconds.

---

## 🔑 Environment Variables Reference

| Variable | Description |
|---|---|
| `GROQ_API_KEY` | Groq API key for LLaMA inference |
| `ASTRA_DB_APPLICATION_TOKEN` | AstraDB authentication token |
| `ASTRA_DB_API_ENDPOINT` | AstraDB API endpoint URL |
| `ASTRA_DB_KEYSPACE` | AstraDB keyspace (default: `default_keyspace`) |
| `HUGGINGFACEHUB_API_TOKEN` | HuggingFace token for embedding model |

---

## 📌 Key Features

- ✅ Conversational RAG with multi-turn chat memory
- ✅ Real Flipkart review data as knowledge base
- ✅ Cloud vector store (AstraDB) for scalable retrieval
- ✅ Prometheus metrics exposed at `/metrics`
- ✅ Kubernetes-native deployment with secret management
- ✅ Custom logger and exception handler
- ✅ Responsive chat UI

---

## 📄 License

This project is for educational purposes.
