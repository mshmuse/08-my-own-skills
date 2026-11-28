# Modal Freefield Deploy

Freefield ko Modal par deploy karne ka procedure (20 Nov 2026). **Deploy BLOCKED hai — is skill ko parhne se pehle blocker samajh lo.**

## BLOCKER — sab se pehle

**Modal bina payment method ke koi GPU function deploy nahi karne deta — chahe account mein $1 free credit ho.** Deploy validation ~5 second mein fail hoti hai:

- L40S: `Error: Please add a payment method to use L40S GPU functions.`
- A10G, L4, T4 — chaaron par wahi error.

**Kabhi working deploy ka waada mat karo jab tak card na ho.** Koi payment method add nahi karni — user ke paas paisa nahi hai. Full record: `~/workspace/freefield/DEPLOY-BLOCKED.md`.

## Kya tayyar hai (card aane par deploy foran hoga)

- **Image build SUCCEEDED** aur Modal mein cached hai (ComfyUI 0.42.0 pinned commit + custom nodes + comfy-api-proxy 0.1.6) — dobara deploy par ~4 min ka build skip hoga.
- **Secrets** workspace `muse-freefield-482913` mein: `freefield` (gateway token) aur `huggingface` (HF_TOKEN jaanboojh kar EMPTY — public models anonymously download hote hain, gated fail gracefully).
- **Volume** `freefield-models` bana hua hai (empty).
- App shell `freefield` state `stopped` mein hai (failed L40S deploy ka bacha hua) — usable nahi.
- **Cost ab tak: $0** — image builds free hain, failed deploys GPU time nahi khate, $1 untouched hai.
- `.env`: `FREEFIELD_MODAL_PROFILE=muse-freefield-482913` pinned. `COMFY_BASE_URL` abhi bhi placeholder hai — **ise tab tak mat badlo jab tak successful deploy se asal Modal URL na mile.**

## Modal CLI setup (verify hua)

- CLI 1.6.4 — venv `~/workspace/venvs/modal/`.
- **python-socks fix:** `modal token set --verify` "Could not connect to the Modal server" de raha tha, kyunke Modal ka gRPC proxy support optional `python-socks` package maangta hai. Fix: `pip install 'modal[api-proxy-support]'` (python-socks 3.2.2 + aiohttp-socks). Us ke baad `modal profile list` / `modal app list` chale.
- **Token:** `~/.modal.toml` (chmod 600), profile `muse-freefield-482913` active. Token ka koi read-only scope nahi — full workspace access hai; kabhi chat/file mein mat likho. Token ID/secret sirf ek baar dikhte hain (dashboard: Settings → API Tokens).
- Verify: `modal profile list` mein workspace dikhe; `modal app list` exit 0 de.

## Deploy command

```bash
cd ~/workspace/freefield
modal deploy infra/modal_app.py
```

Deploy ke baad jo serve URL mile, use `.env` mein `COMFY_BASE_URL` par set karo, phir smoke test chalao.

## Secondary blocker (Modal se alag)

Pehla test app (`character`) `image-flux3` pack (17.76 GB) maangta hai, jo gated repo `black-forest-labs/flux-3-image-klein-comfy` mein hai (`needs_hf_token: true`). GPU backend milne ke baad bhi in models ke liye **Hugging Face account + accepted license + read token** chahiye — koi HF account abhi nahi hai.

## Kya unblock karega

1. Modal account par payment method (doosre $29 credits bhi unlock honge) → `modal deploy` foran succeed hona chahiye (image cached).
2. Ya doosra free-GPU raasta (Kaggle/Colab) — har ek ka apna Freefield setup hai, Modal path nahi. Detail: `free-gpu-hunt` skill.

## Guides

- Deploy guide: `~/workspace/higgsfield/08-modal-deploy-guide.md`
- Blocked record + logs: `~/workspace/freefield/DEPLOY-BLOCKED.md`, `deploy.log`, `deploy-a10g.log`
