# Deploying HemaVision

Two services:

| Service | Host | Root directory | Setting it needs |
| --- | --- | --- | --- |
| FastAPI backend | Render or Railway | `backend/` | `ALLOWED_ORIGINS` = your frontend URL |
| Next.js frontend | Vercel | `frontend/` | `BACKEND_URL` = your backend URL, no trailing slash |

Deploy the backend first, copy its URL into Vercel as `BACKEND_URL`, then put the Vercel URL into the backend's `ALLOWED_ORIGINS`.

Both hosts give you HTTPS, which phone browsers need before they let the page use the camera.

The backend needs no torch. Its models are small files in `backend/hemavision/artifacts/` (an ONNX segmenter and an extra-trees Hb model), run with `onnxruntime` and `numpy`.

## 1. Backend

### Hugging Face Spaces (free, no card)

The backend runs as a Docker Space from `backend/Dockerfile`. Free CPU Spaces sleep after a while without visits, so the first scan after a break is slow.

1. Make a Hugging Face account and create a new Space: SDK **Docker**, hardware **CPU basic (free)**, for example named `hemavision-api`.
2. In this GitHub repo, under **Settings → Secrets and variables → Actions**, add the secret `HF_TOKEN` (a Hugging Face access token with write access) and the variable `HF_SPACE` (for example `your-hf-username/hemavision-api`).
3. Run the **Sync backend to Hugging Face Space** workflow from the Actions tab. It copies `backend/` and `deploy/huggingface/README.md` into the Space, which then builds.
4. In the Space's **Settings → Variables**, set `ALLOWED_ORIGINS` to your Vercel URL.
5. The backend URL is `https://<username>-hemavision-api.hf.space`. Put it into Vercel as `BACKEND_URL`.

### Render

1. On <https://render.com>, choose **New → Blueprint** and pick this repository. Render reads `render.yaml`.
2. After the first deploy, set `ALLOWED_ORIGINS` to your Vercel URL, for example `https://hemavision.vercel.app,http://localhost:3000`.

The free plan sleeps after a period without traffic, and the first request after that can take close to a minute. The frontend gives up on a backend request after 30 seconds, so open `/health` once to wake it before a demo.

### Railway

1. On <https://railway.com>, choose **New Project → Deploy from GitHub repo** and pick this repository.
2. In the service's **Settings**, set **Root Directory** to `backend`. Railway reads `backend/railway.toml` and `backend/nixpacks.toml`.
3. In **Variables**, set `ALLOWED_ORIGINS` to your Vercel URL.
4. In **Networking**, generate a public domain and copy it.

Railway sets `PORT` itself.

### Check it

```
GET https://<backend>/health   → {"ok": true}
GET https://<backend>/model    → validation report and WHO cutoffs
```

## 2. Frontend on Vercel

1. On <https://vercel.com>, choose **Add New → Project** and import this repository.
2. Set **Root Directory** to `frontend`. Vercel detects Next.js and reads `frontend/vercel.json`.
3. Add the environment variable `BACKEND_URL` = `https://<backend>` for Production, Preview and Development.
4. Deploy, then copy the Vercel URL back into the backend's `ALLOWED_ORIGINS`.

## Checklist

- [ ] `https://<backend>/health` returns `{"ok": true}`.
- [ ] The Vercel URL loads `/`, `/scan` and `/accuracy`.
- [ ] `/accuracy` shows numbers (it reads them live from `GET /model`).
- [ ] On a phone, `/scan` asks for the camera and the live hints change as you move.
- [ ] A scan returns likely, can't tell or no sign, with no 5xx in the network tab.

## What changed from the older deploy setup

The older `hemavision-ai` branch used `HEMAVISION_*` variables for JWT login, a demo user, rate limits and an sqlite user store. The current backend has no login or user store, so those variables are gone. Its only setting is `ALLOWED_ORIGINS`.
