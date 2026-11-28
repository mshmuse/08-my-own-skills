# Colab Freefield Setup

## Kab ye skill use karo

- Jab Freefield (open-source Higgsfield rebuild) ko **free Google Colab GPU** par chalana ho — local machine par nahi (yahan GPU nahi hai) aur Modal par nahi (Modal GPU deploy payment method mangta hai, `~/workspace/freefield/DEPLOY-BLOCKED.md` dekho).
- Ye procedure **21 Nov 2026 ko Colab par 100% verify** hua hai: setup, smoke test aur ek asli GPU app (`upscale`) sab PASS. Poora record `~/MEMORY.md` mein "Colab Freefield setup 100% COMPLETE" entry mein hai.
- Colab session **ephemeral** hai — session khatam hone par sab kuch mit jata hai. Setup dobara isi skill se karna parega, notebook se (notebook Google Drive mein save hai).

## Environment (verified 21 Nov 2026)

- **GPU:** free Colab T4 — Tesla T4, **15,360 MiB VRAM**, CUDA 13.0. `nvidia-smi` + `torch.cuda.is_available()` se verify karo.
- **Node:** freefield ko **Node >= 22.6** chahiye. Colab mein pehle se **Node v22.23.4** tha — install ki zaroorat nahi pari. Lekin assume mat karo: pehle `node --version` se check karo, phir zaroorat ho to Node 22 install karo.
- **Python:** 3.13.16 (Colab default).
- **torch:** **2.14.1+cu130** Colab mein pehle se tha — dobara install mat karo agar `torch.cuda.is_available()` True de.
- **Disk:** setup ke baad ~106 GB free.
- **Session limits:** Colab session ~12h max + idle timeout — lambi job se pehle ye zehen mein rakho.

## Setup — step by step

### 1. Freefield clone + validate

```bash
git clone https://github.com/neuregex/freefield
cd freefield
npm ci
npm run validate
```

- Validate ka result hona chahiye: **120 apps, 0 errors**. Is se kam par aage mat barho.

### 2. GPU torch — cu126 index se, kabhi `tools/ci_comfyui.sh` se nahi

- Agar GPU torch pehle se maujood hai (Colab mein tha), to is step ko chhor do.
- Agar install karna pare to **cu126 pip index** se CUDA torch install karo.
- **`tools/ci_comfyui.sh` KABHI mat chalao** — wo CPU torch install karta hai, GPU torch ko kharab kar dega.

### 3. ComfyUI + custom nodes + proxy

- **ComfyUI 0.42.0**, commit `e3bee7f`.
- **2 custom nodes:** ComfyUI-LTXVideo, ComfyUI-CrossViewWarp.
- **comfy-api-proxy 0.1.6**.
- Backend setup `tools/local_backend.py` se hota hai (serve stack neeche dekho).

### 4. Token — `setup_token.py` plain FAIL hota hai Colab par

```bash
python tools/setup_token.py --env-only
```

- Plain `setup_token.py` Colab par fail hota hai: `No module named modal` (Modal package Colab mein nahi hai).
- **`--env-only` flag lazmi hai** — ye sirf `.env` likhta hai, Modal import kiye baghair.

### 5. Serve stack — DETACHED start karo (nohup mat use karo)

- Stack: **ComfyUI :8188 → proxy :8189 → gateway :8000**.
- **`nohup` se serve mat chalao** — Colab cell interrupt hone par nohup process mar jata hai.
- Detached start ke liye Python se `subprocess.Popen(start_new_session=True)` use karo — ye cell interrupt se bach jata hai.
- Gateway health check karo: `{"ok": true}` aana chahiye (port 8000).

### 6. Smoke test — env override LAZMI hai

```bash
COMFY_BASE_URL=http://127.0.0.1:8000 npm run app -- smoke --out /tmp/freefield-smoke-out
```

- **`.env` mein COMFY_BASE_URL ek placeholder Modal URL hai** (`https://YOUR-WORKSPACE--freefield-serve.modal.run`). Plain `npm run app` usi placeholder ko parhega aur "fetch failed" dega — kyunke `tools/local_backend.py serve` local URL sirf server subprocess ko deta hai, `.env` mein nahi likhta.
- Fix: shell mein `COMFY_BASE_URL=http://127.0.0.1:8000` set karke CLI chalao (Node ka `--env-file` pehle se set env var ko override nahi karta, is liye shell wali value jeetti hai).
- **`.env` mein COMFY_BASE_URL ko local URL se KABHI overwrite mat karo** — wahan Modal URL aayega, sirf successful `modal deploy` ke baad.
- Verified result (Colab): smoke test **0.6s mein PASS**, output PNG verify hua. Detail: `~/workspace/freefield/SMOKE-TEST-VERIFIED.md`.

### 7. CLI usage — `--image` flag NAHI hai

```bash
COMFY_BASE_URL=http://127.0.0.1:8000 npm run app -- upscale --file image=<path> --set scale=2
```

- File input ke liye **`--file image=<path>`** use karo, `--image` nahi — aisa flag maujood hi nahi hai.
- Options `--set key=value` se dete hain.

## Real-app test — `upscale` (verified)

- **Pack:** 5.13 GB, **not gated** (koi HF token nahi chahiye).
- **Result:** 256→512 upscale **21s** mein, **~4 GB VRAM** use hua, output verify hua.
- Kisi naye app se pehle us ka pack size aur VRAM map check karo (freefield repo mein VRAM map maujood hai) — T4 sirf halki apps chalata hai.

## VRAM limits — T4 par kya nahi chalega

- **T4 = 15 GB VRAM.** Sirf chhoti apps fit hoti hain (jaise `upscale`, ~4 GB).
- **`recast` (character replacement) T4 par NAHI chalega:**
  - Peak VRAM **18.6 GB** (denoise phase mein).
  - SCAIL-2 model file akeli **16.6 GB** hai — VRAM se bhi bari.
  - Ise **24 GB+ card** chahiye: L4 ya A10G.
- **`video-scail` pack (28.62 GB) Colab par download mat karo** — bekaar hai, recast phir bhi nahi chalega.
- **Gated packs** (image-flux3, video-ltx25, video-wan-effects) ko Hugging Face account + accepted license + read token chahiye — bina token ke download fail hoga.
- Kaggle ka free T4 bhi 16 GB hai — recast wahan bhi fit nahi hota.

## Dobara setup (session khatam hone ke baad)

1. Drive mein save notebook kholo (notebook ka naam: `Untitled0.ipynb`).
2. Runtime → GPU (T4) connect karo.
3. Is skill ke steps 1–6 dobara chalao — clone se lekar smoke test tak.
4. Model packs dobara download honge (disk wipe ho chuka hota hai) — sirf wo pack lo jo us session mein chahiye.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.
- Freefield ke baare mein mazeed detail `~/workspace/higgsfield/06-freefield.md` mein hai; Modal deploy guide `~/workspace/higgsfield/08-modal-deploy-guide.md` mein hai (lekin deploy payment method ke baghair BLOCKED hai).
