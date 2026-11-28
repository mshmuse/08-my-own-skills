# Anime Production Pipeline

## Kab ye skill use karo

- Jab user ki script se **poora anime / lambi video end-to-end** banani ho: script → premium prompts → shot list → parts → assembly → delivery.
- Ye skill **doosri skills ki jagah nahi** leti — un ke saath chalti hai:
  - Clip-level method (Master Formula, consistency, frame checks, sound) ke liye **`ai-video-master`** dekho.
  - Parts ka ledger, canon lock, bina check-in ke parts banana, aur time estimates ke liye **`multi_part_video_projects`** dekho.
- Ye skill wo cheezein deti hai jo un dono mein nahi hain: **premium-rewrite method** (script ko 9-element premium prompts mein badalna), **chaining prompt language**, **classic-moment marking**, **0.3s afade joins**, aur **HEVC delivery encode spec**.
- Method **"Zero Magic, 100% Willpower"** project (Kaito vs Vaelen) par verify hua hai — `~/workspace/ai-video-skills/projects/powerless-hero/PREMIUM-REWRITE.md` aur `REDO2-PART1/2/3-NOTES.md` dekho. Parts 1–3 (180.480s) sab checks PASS karke ban chuke hain.

## Step 1 — Script ko premium prompts mein rewrite karo

User ki script ko seedha clip prompts mein mat badlo. Pehle **premium rewrite** karo — user ke diye hue achhe example prompts se detailing seekh kar har beat ko poora prompt likho.

### Premium Prompt Formula — 9 cheezein, isi order mein

1. **STYLE** — e.g. `Shonen anime style, high-budget sakuga animation, clean crisp character faces`
2. **SETTING** — jagah ki tafseel (pathar, runes, banners, mausam, hawa, dhool)
3. **CHARACTER** — fixed character-block word-for-word + drift locks
4. **ACTION** — ek khaas physical action + secondary motion (baal, kapda, dhool, sparks)
5. **FACIAL DETAIL** — aankhein, jabda, paseena, muskurahat
6. **CAMERA** — ek named move (crane, tracking, push-in, orbit, dolly, fast pan)
7. **LIGHTING** — khaas roshni (golden dawn, cold blue moonlight, firelight)
8. **MOOD + SOUND** — mood + khaas sound (orchestral swell, battle drums, quiet piano)
9. **QUALITY + NEGATIVE** — `high detail, bold outlines, cinematic` + negatives

- Ye 9-element formula `ai-video-master` ke 8-slot Master Formula se alag hai: is mein **SETTING aur FACIAL DETAIL alag slots** hain — yehi detailing premium prompts ko premium banati hai.
- Ek clip mein **ek hi action aur ek hi camera move** — zyada likhne se model confuse hota hai.

### Character-blocks — FIXED, har prompt mein word-for-word

- Har character ke liye ek fixed block banao aur har prompt mein **word-for-word copy** karo — kabhi reword mat karo.
- Negative mein hamesha likho: `extra hands, extra limbs, deformed hands` + character-specific drift locks (jaise Kaito ke liye `no red trim, no red sash, no magic on hero`).
- **LESSON (clip 20 + clip 27):** har prompt mein har character ka **poora block** likho — "the mage" jaisa vague reference generic character bana deta hai. Multi-character shot mein dono ke blocks likho.

### Classic moments mark karo

- Fight/story ke sab se ahem beats ko **CLASSIC MOMENT** mark karo (jaise THE PUNCH, unscratched moment, bullet launch) — in clips par extra tawajjo do, kyunke yehi moments video ko yaadgar banate hain.

## Step 2 — Shot list aur part plan

- Script ko scenes mein baanto, phir har scene ko **10s beats** (clips) mein.
- Part plan banao: **6 clips per part** (ek message mein max 6 clips bante hain), har part scenes ke hisaab se.
- Har clip ko type do:
  - **TEXT** — naya scene ya naya moment, text-to-video se.
  - **CHAINED** — pichle clip se jaari, us ke aakhri frame se image-to-video.
- Chained clip ka prompt is tarah shuru karo: **`Continuing from this frame in [setting]:`** — phir poora prompt. Ye language chain ko seamless rakhti hai.

## Step 3 — Parts banao, checks ke saath

- Har clip ko **3s, 7s aur 9s (aakhri 2 sec)** par check karo + haathon ki ginti karo (final frame mein). Sirf beech wale frames par bharosa mat karo.
- **Chain check:** clip N+1 ko dekho — kya wo clip N ke aakhri frame se hi shuru hota hai? Har chain ko notes mein PASS/FAIL likho.
- Minor drift (jaise uniform ka rang roshni ki wajah se badalna) accept kar sakte ho — **notes mein likho** ke kya accept kiya aur kyun. Bari galti (ghalat character, 3rd hand) par clip redo ya trim karo.
- Har part ke notes alag file mein rakho: frame-check table + chain checks + assembly verify. Example: `REDO2-PART1-NOTES.md`.
- **Working parts par koi title card mat lagao** — title/ending cards sirf final assembly mein aate hain.
- **Parts deliver mat karo, part reports mat do** — sirf final video deliver karni hai.

## Step 4 — Assembly — concat + 0.3s afade joins

- Clips ko **ffmpeg concat filter** se joro.
- **Har join par 0.3s audio fade in/out (afade)** lagao — is se joins par audio ka jhatka nahi lagta aur video ek hi flow lagti hai.
- Joined part ko verify karo: har junction ke dono taraf ek frame check karo (jaise junction 10.5s, 30.5s, 50.5s par), duration ffprobe se confirm karo.
- Sound ka mood sun kar verify nahi hota yahan — har clip mein AAC stream maujood hai ye check karo, aur mood ko "unverified" likho, "verified" mat kaho.

## Step 5 — Delivery — HEVC encode

- **Pixel problem ki asal wajah compression thi, model nahi:** H.264 1100k bitrate bohot kam tha — pixels kharab isi liye thay.
- Delivery encode: **HEVC (libx265), video ~1200k, audio AAC 128k, preset medium, faststart, target ~48MB** — wahi size, H.264 se kaafi saaf pixels.
- **H.264 fallback tayyar rakho** — agar HEVC user ke phone par na khule to H.264 copy bhejo.
- Verify: ffprobe (duration + codec) + audio decode-check + title/junction/ending frames.
- **HEVC delivery ka verified precedent:** Ice Mage v3 (2:00, HEVC 2-pass, hvc1 tag, 43MB) deliver hui thi — frames 5s/60s/119s clean thay, audio decode clean tha.
- **Sachai user ko pehle se batani hai:** video tool max **1280x720** deta hai — asli 4K mumkin nahi. "4K" ka waada kabhi mat karo.
- File size ka working ceiling **~50MB** hai chat delivery ke liye (82MB wali file user ke phone par nahi khuli thi, 44MB wali khul gayi thi).

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.
