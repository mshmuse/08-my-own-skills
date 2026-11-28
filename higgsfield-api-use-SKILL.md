# Higgsfield API Use

Higgsfield API ko `custom.higgsfield` connector se use karo — image/video generation, Genjutsu motion-transfer aur object-swap. Connector 20 Nov 2026 ko bana aur structurally verify hua.

## HONEST CAVEAT — pehle parho

**Connector bana hua aur structurally verified hai, lekin pehli real API call abhi UNTESTED hai** — us ke liye user ki API key + USD balance chahiye. User ne kaha hai us ke paas paisa nahi hai aur wo API nahi khareedega — **payment ke liye dabao mat.** Jab tak key connect na ho, koi real generation ka daawa mat karo.

## Connection

- Connector: `custom.higgsfield` — `~/workspace/custom-connectors/custom.higgsfield/` (CONNECTOR.md + connector.yaml + helper `bin/hf_generate.py`).
- Base URL: `https://api.higgsfield.ai`
- **Auth header: `Authorization: Key <key-id>:<secret>` — `Key ` prefix LAZMI hai.** Bina prefix ke value 401 deti hai.
- Key ID + secret user Higgsfield Console (console.higgsfield.ai) mein banata hai aur Secure Vault page par enter karta hai. Credential kabhi chat mein mat mango, kabhi file mein mat likho.
- Official Python SDK `higgsfield-client` 0.2.0 `~/workspace/venvs/higgsfield/` mein installed hai — sirf model paths aur argument shapes ke reference ke liye; API calls ke liye helper use karo (wo registered credential ka surrogate carry karta hai).

## Async lifecycle

1. **Submit:** `hf_generate.py submit <model-path> '<args-json>'` → `{status: "queued", request_id, status_url, cancel_url}`. Helper har submit par fresh Idempotency-Key bhejta hai.
2. **Poll:** `hf_generate.py status <request-id>` ya `wait <request-id> --timeout 600`. States: queued, in_progress, completed, failed, nsfw, canceled — aakhri 4 terminal hain.
3. **Download:** `hf_generate.py generate <model-path> '<args-json>' --out <dir> --timeout 900` — submit + wait + download ek run mein. Outputs status response mein `video` / `images` / `audio` ke neeche hote hain. **Outputs kam az kam 7 din rehte hain — foran download karo.**
4. **Cancel:** sirf queued request cancel hoti hai (202; shuru ho gayi to 400). **Delete:** finished request delete hoti hai (chalti hui par 409).

## Genjutsu (character replacement se related)

- Motion transfer: `POST /higgsfield/genjutsu/motion-transfer/v1.0` — source video (kam az kam 4s) + reference image chahiye, donon publicly accessible URLs par.
- **Object-swap** character replacement ka seedha raasta hai; **restyle** bhi hai.
- **File upload flow:** `POST /files/generate-upload-url` → bytes upload_url par PUT karo → public_url use karo.

## Pricing (Nov 2026 — hamesha live verify karo)

API website subscription se **ALAG** hai — dedicated USD balance se bill hota hai, website credits se nahi.

| Model | Price/sec |
|---|---|
| Seedance 2.5 | $0.1177 |
| Kling 4.0 | $0.1257 |
| Kling 4.0 Flash | $0.063 |
| Wan 3.0 | $0.0375 |
| Soul 2.0 images | $0.0032/image |

10s Seedance 2.5 clip ≈ $1.18; 10s Wan 3.0 ≈ $0.38.

## Rules

- Model path aur argument shape docs.higgsfield.ai se lo; console.higgsfield.ai authoritative catalog hai.
- Kabhi paywall/auth bypass mat karo — sirf user ki apni key se legitimate access.
- 401/403 par pehle request check karo (credential attach hua? host registered? placement theek?) — phir hi reconnect ki baat karo.
- Request ID hamesha save karo — polling, cancel, delete aur support ke liye stable identifier hai.
- Detail: `~/workspace/higgsfield/02-api.md` aur connector ki CONNECTOR.md.
