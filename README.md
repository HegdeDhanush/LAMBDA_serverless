## Lambda-like Serverless Runner (Local)

Run small serverless functions locally with Docker or gVisor (runsc) isolation, measure execution metrics, and manage them through a simple UI.

### Highlights
- Backend: FastAPI (`api/`) exposes CRUD and execution APIs
- Runtime isolation: Docker default (`runc`) or gVisor (`runsc`) for sandboxing
- Languages: Python and Node.js function snippets
- Frontend: Streamlit app (`frontend/`) for deploying, running, and monitoring
- Metrics: SQLite (`metrics.db`) stores response time, CPU, memory, stdout/stderr

---

## Project Structure
```
serverless_lam/
├── api/
│  ├── main.py                 # FastAPI app (CRUD, execute, metrics)
│  ├── run_function_docker.py  # Container mgmt, prewarm, metrics capture
│  ├── Dockerfile.python       # Python code runner image
│  ├── Dockerfile.node         # Node.js code runner image
│  ├── requirements.txt        # Backend dependencies
│  ├── metrics.db              # SQLite metrics database (generated)
│  └── ...
├── frontend/
│  ├── app.py                  # Streamlit UI
│  └── requirements.txt        # Frontend dependencies
├── database/
│  └── db.py                   # Sample SQLite init for functions table
├── requirements.txt           # (root) optional/common deps
├── functions.db               # Optional sample DB file
└── README.md
```

---

## Prerequisites
- Docker Desktop
  - Windows: enable WSL2 backend; ensure `docker` works in PowerShell
  - To use gVisor: install `runsc` runtime and configure Docker (optional)
- Python 3.10+ (tested with 3.12)
- Node.js (only needed if you plan to run Node functions)

---

## Quick Start

### 1) Backend API (FastAPI)
From the `api/` folder:
```bash
cd api
python -m venv venv
./venv/Scripts/activate  # Windows PowerShell
pip install -r requirements.txt

# Build runtime images (first run takes a few minutes)
docker build -f Dockerfile.python -t code-runner-python .
docker build -f Dockerfile.node -t code-runner-node .

# Start API (defaults to http://localhost:8000)
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

On startup the API will:
- Check Docker availability
- Ensure images exist (build if missing)
- Pre-warm containers for python/node on both `runc` and `runsc` (if configured)
- Initialize or migrate `metrics` table in `metrics.db`

### 2) Frontend UI (Streamlit)
From the `frontend/` folder:
```bash
cd frontend
python -m venv venv
./venv/Scripts/activate  # Windows PowerShell
pip install -r requirements.txt
streamlit run app.py
```

Open the UI and point it to the API at `http://localhost:8000` (default inside the code).

---

## Using the Platform

### Deploy a Function
In the Streamlit UI → "Deploy Function":
- Enter name, route (informational), language (`python` or `node`), timeout, runtime (`runc` or `runsc`), and paste your code.
- For Python, your code should define a `handler(event)` function. Example:
```python
def handler(event):
    return {"message": "Hello from Python!", "input": event}
```

For Node.js, provide code that can be executed directly (e.g., prints to stdout) or implement a `handler` and print the result.

### Run a Function
- Use the "Run Function" page in the UI, select the function, click Run
- Result and stdout/stderr are returned by the API

### Metrics
- Per-function metrics: response time, error flag, stdout, stderr, memory (MB), CPU (%)
- Aggregated metrics: averages across runs by function/runtime

Data is stored in `api/metrics.db` (SQLite) and managed by the backend.

---

## API Overview

Base URL: `http://localhost:8000`

- POST `/functions/`
  - Body: `{ name, route, language, timeout, runtime, settings: { code } }`
  - Creates an in-memory function descriptor and returns `{ id }`

- GET `/functions/`
  - Returns array of functions

- GET `/functions/{id}`
- PUT `/functions/{id}`
- DELETE `/functions/{id}`

- POST `/functions/{id}/run`
  - Executes code inside a container with constraints and returns `{ output }`

- GET `/functions/{id}/metrics`
  - Returns latest recorded metrics for this function

- GET `/metrics/`
  - Returns aggregated metrics by function and runtime

- GET `/functions/{id}/compare`
  - Executes once on `runc` and once on `runsc` and returns a comparison

OpenAPI docs are available at `http://localhost:8000/docs` when the API is running.

---

## Runtimes and Isolation
- `runc`: standard Docker runtime (default)
- `runsc`: gVisor runtime. To enable, install gVisor and configure Docker to add a `runsc` runtime; then choose `runsc` in the UI or API. If `runsc` is not available, runs will fall back to `runc` or fail depending on Docker configuration.

Resource limits currently used for cold runs: `--memory=256m --cpu-quota=100000`. Pre-warmed containers are reused to reduce startup cost.

---

## Development Notes

### Editing Images
The runner images are defined in `api/Dockerfile.python` and `api/Dockerfile.node`. If you change them, rebuild:
```bash
cd api
docker build -f Dockerfile.python -t code-runner-python .
docker build -f Dockerfile.node -t code-runner-node .
```

### Local Databases
- `api/metrics.db` is created/updated on API startup.
- `functions.db` (root) and `database/db.py` are examples for a persistent functions table; the current app stores functions in-memory for simplicity.

---

## Troubleshooting
- Docker not detected on API startup
  - Ensure Docker Desktop is running; `docker info` should work in your shell
- Building images fails
  - Verify `api/Dockerfile.python` and `api/Dockerfile.node` exist; check network/proxy
- `runsc` errors
  - Install gVisor and configure Docker runtime named `runsc`, or switch to `runc`
- Streamlit cannot reach API
  - Start API first on port 8000; update `BASE_URL` in `frontend/app.py` if needed
- No metrics recorded
  - Ensure code exits normally or times out; check `api/metrics.db` with a SQLite browser

---

## Security Considerations
This project executes arbitrary code in containers. Even with `runsc`, do not expose this to untrusted networks without additional isolation controls, authentication, and resource governance.

---

## License
See `api/release-v1.5.1-x86_64/THIRD-PARTY` and `LICENSE` files within that directory for bundled third party licenses. Project-level licensing can be added here.

