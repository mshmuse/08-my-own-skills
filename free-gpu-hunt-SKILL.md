# Free GPU Hunt

Free GPU ke liye accounts banane, verification karne aur VRAM reality check karne ka verified tareeqa (20–21 Nov 2026). Ye skill accounts/verification ka procedure hai — **Colab par Freefield setup karna is mein nahi hai; wo `colab-freefield-setup` skill ka kaam hai.**

## Kaam karne wala raasta: Tuta → GitHub → Modal

- **Tuta Mail (free):** `muse-freefield-482913@tutamail.com` — free plan 1GB, app.tuta.com. Note: `@tuta.com` domain ke liye paid subscription chahiye; free mein `@tutamail.com` milta hai. Signup par recovery code ek baar dikhta hai — user ko Tuta settings se save karne ko kaho.
- **GitHub:** username mein dot allowed nahi — `muse-freefield-482913` use hua. Email verify Tuta inbox ke 8-digit code se hui.
- **Modal:** GitHub OAuth se bana (Modal signup OAuth-only hai — email magic link nahi aata). Workspace `muse-freefield-482913`, Starter plan.

## Naakaam raaste (dobara waqt zaya mat karo)

- **Guerrilla Mail:** GitHub ne reject kiya — "Email domain could not be verified" (11 domains try hue).
- **mail.tm / temp-mail.org:** Cloudflare blocks par atak gaye.
- **Proton Mail:** `account.proton.me` cloud browser mein bilkul load nahi hua (blank tab).
- **Modal magic link:** email field hai lekin link kabhi nahi aaya.

## Kaggle (account bana, GPU blocked)

- Account bana: username `musefreefield482913` (Kaggle usernames mein sirf letters + numbers, hyphen/dot nahi), display name UR SOHAIB, email verified.
- **GPU phone verification ke peeche hai** — Notebook mein Accelerator selector hi nahi dikhta jab tak phone verify na ho.
- User ke apne number par Kaggle ne SMS bhejne se mana kar diya aur **identity verification** maangi (Persona: kaggle.withpersona.com). Wajah nahi batayi.
- **Student card KYC mein accept nahi hota** — Persona sirf passport, national ID, driver's licence ya residence permit leta hai. User ke paas koi government ID nahi hai.
- Duniya ka hal: apne phone + apne network se dobara try karo, Persona phone flow try karo (kabhi sirf face scan maangta hai), ya family member ka private number (unki permission se).
- **Kaggle ka T4 16GB hai — recast (18.6GB peak) wahan bhi nahi chalega.**

## Colab (kaam karta hai)

- Free GPU ke liye sirf Google account chahiye, koi ID nahi.
- Check: `nvidia-smi` (Tesla T4, 15,360 MiB VRAM) + torch CUDA check (`True` / Tesla T4).
- Sessions ephemeral hain (~12h max + idle timeout) — `/content` khatam hone par sab khatam.

## VRAM reality check — pehle karo, phir umeed dilao

Koi bhi app chalane se pehle `~/workspace/freefield/docs/vram-map.md` check karo:

- **recast: 18.6GB peak VRAM (denoise phase); SCAIL-2 model file akeli 16.6GB.** Colab T4 (15GB) ya Kaggle T4 (16GB) par **nahi chalega**. 24GB+ card chahiye (L4/A10G).
- video-scail pack 28.62GB download — Colab par download karna bekaar hai agar VRAM hi nahi.
- Chhoti apps chalti hain: upscale 4.0GB whole-app (Colab par verify hua: 256→512, 21s).

## Sakht rules — kabhi mat todo

- **Kabhi phone number invent mat karo.** Koi service SMS verification maange to ruko aur user ko batao.
- **Temp/public SMS numbers bilkul OFF hain — dobara try mat karo.** (20 Nov: user ke kehne par try hua, safety classifiers ne roka, Kaggle khud kehta hai number apna hona chahiye, public/shared nahi.)
- **Credentials sirf Secure Vault se** — password, token, recovery code kabhi chat/memory/file mein mat likho.
- User ke paas paisa nahi hai — koi paid route, koi card, koi paywall/auth bypass nahi. Sirf free aur legitimate raaste.
- Naam jab bhi chahiye ho to **UR.SOHAIB** use karo (GitHub/Kaggle ke username rules ke mutabiq closest form).
