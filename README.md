# n8n IDS AI Automation - Beginner Learning Kit

Runnable learning version of https://n8nidsguide-zpbuvckz.manus.space/
It teaches the whole flow WITHOUT training a real model, using a SIMULATED
model (simple rules) so you focus on n8n + model API + free LLM providers.

## Big picture (like you're 5)
Traffic in -> n8n asks the "guard dog" (Flask) "attack or normal?"
-> if attack, an AI writes a report (free LLM) -> you get an alert.

    Webhook -> Preprocess -> Flask model -> IF attack? --yes--> AI report -> Alert
                                                  \--no--> (nothing)

## Files
- docker-compose.yml        starts n8n + model together (with LLM env vars)
- model_api/app.py          Flask "guard dog nose" (simulated model + LLM endpoints)
- model_api/llm_providers.py multi-provider free LLM router (Groq, Cerebras, OpenRouter, etc.)
- model_api/requirements.txt / Dockerfile
- n8n/ids_workflow.json     import into n8n (7 pre-wired nodes)
- data/*.json               sample normal + attack traffic

## Step 0 - Install Docker Desktop
https://www.docker.com/products/docker-desktop/  (only thing you must install)

## Step 1 - Get a free AI API key
Pick a provider from freellm.net. Here are the easiest options:

### Option A: Groq (recommended, fastest)
1. Go to https://console.groq.com/keys
2. Sign up free (no credit card), copy your key (starts with `gsk_...`).
3. Set in terminal (Windows CMD):
   ```
   set GROQ_API_KEY=gsk_your_key_here
   ```

### Option B: Cerebras (GPT-OSS 120B free)
1. Go to https://cloud.cerebras.ai/
2. Sign up (phone verification), create API key.
3. ```
   set CEREBRAS_API_KEY=your_key_here
   set LLM_PROVIDER=cerebras
   set LLM_MODEL=gpt-oss-120b
   ```

### Option C: OpenRouter (access to many free models)
1. Go to https://openrouter.ai/keys
2. Sign up, create key.
3. ```
   set OPENROUTER_API_KEY=your_key_here
   set LLM_PROVIDER=openrouter
   set LLM_MODEL=openai/gpt-oss-120b:free
   ```

### Option D: Google AI Studio (Gemini Flash free)
1. Go to https://aistudio.google.com/apikey
2. Create API key.
3. ```
   set GOOGLE_API_KEY=your_key_here
   set LLM_PROVIDER=google
   set LLM_MODEL=gemini-2.5-flash
   ```

### Option E: Any OpenAI-compatible API
```
set LLM_BASE_URL=https://your-api.example.com/v1
set LLM_API_KEY=your_key_here
set LLM_PROVIDER=custom
set LLM_MODEL=your-model-name
```

All providers use the same OpenAI `/v1/chat/completions` format.
See all supported providers at: https://freellm.net/providers

## Step 2 - Start everything (terminal inside this folder)
```
docker compose up -d --build
```
Check: http://localhost:5000/health (ok) and http://localhost:5678 (n8n)

## Step 3 - Verify your LLM setup
```
curl http://localhost:5000/providers
```
This shows which providers are configured (API key found in environment).
You can test report generation directly:
```
curl -X POST -H "Content-Type: application/json" -d "{\"confidence\":0.8,\"label\":\"ATTACK\"}" http://localhost:5000/report
```

## Step 4 - Import workflow
In n8n (http://localhost:5678): "..." menu -> Import from File -> n8n/ids_workflow.json
The workflow now calls the Flask `/report` endpoint (no API key needed inside n8n!).

## Step 5 - Activate & get URL
Save -> toggle Active (top right). Open node "1. Webhook" -> copy Production URL
(http://localhost:5678/webhook/ids-detect).

## Step 6 - Send test traffic
```
curl -X POST -H "Content-Type: application/json" -d @data/sample_attack.json  http://localhost:5678/webhook/ids-detect
curl -X POST -H "Content-Type: application/json" -d @data/sample_normal.json  http://localhost:5678/webhook/ids-detect
```

## Step 7 - See results
n8n -> Executions -> open latest -> click node "6. Format Alert" to read the AI report.

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/health` | GET | Service health check |
| `/predict` | POST | IDS model inference (attack/normal) |
| `/providers` | GET | List all LLM providers + config status |
| `/report` | POST | Generate AI incident report |

### `/report` request body
```json
{
  "confidence": 0.85,
  "label": "ATTACK",
  "provider": "groq",
  "model": "gpt-oss-20b"
}
```
`provider` and `model` are optional — defaults come from environment variables.

### `/providers` response
```json
{
  "default_provider": "groq",
  "default_model": null,
  "providers": {
    "groq": {
      "name": "Groq",
      "configured": true,
      "models": ["llama-3.1-8b-instant", "llama-3.3-70b-versatile", "gpt-oss-20b", "gpt-oss-120b"]
    },
    "cerebras": { "name": "Cerebras", "configured": false, "models": ["gpt-oss-120b", "llama-3.1-8b"] }
  }
}
```

## Model URL note
Both containers share one docker network, so n8n calls the model by name:
`http://model_api:5000/predict` and `http://model_api:5000/report`

If you run Flask on your host (not Docker), use:
`http://host.docker.internal:5000/predict`

## Later: use the REAL model
Train in the Colab notebook from the guide, save `kdd99_ids_model.h5` +
`kdd99_preprocessor.pkl` into `model_api/`, add `tensorflow`/`pandas`/`scikit-learn`/
`numpy`/`joblib` to requirements.txt, and replace `simulated_predict` in app.py
with the real `load_model` + `model.predict` code. LLM enrichment stays the same.

## Stop
```
docker compose down
