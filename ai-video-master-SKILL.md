# AI Video Master

## Har AI video task par ye method lagao

- AI video se mutaliq kisi bhi request par pehle `~/workspace/ai-video-skills/` library kholo aur usi se kaam karo.

- Master Formula, Clip-Consistency System, Faceless Shorts Workflow v2, Sound Layering Method aur Quality Rubric ko default method banao. Ye methods `10-master-skills.md` mein hain.

- Har kaam se pehle limits saaf rakho. Muse ke native clips taqreeban 10 second ke hote hain, ek message mein max 6 clips bante hain, sound sirf synthesized hoti hai, audio input nahi hota aur lip-sync control nahi hai. Poori list `LIMITS.md` aur `09-muse-capabilities.md` mein hai.

- User ko Roman Urdu mein jawab do aur English technical terms waisi hi rakho jaisi library mein hain.

- Koi bhi daawa test kiye baghair mat karo. Jo cheez verify nahi hui usay untested likho.

## Prompt banao

- Har video prompt Master Formula ke order mein likho. STYLE pehle, phir SUBJECT, ACTION, CAMERA, LIGHTING, MOOD, SOUND aur aakhir mein QUALITY.

- Kamzor ek-line prompt mile to Prompt Amplifier lagao. Missing slots user se poochho ya sensible default lo aur user ko batao ke tum ne kya assume kiya.

- Ek clip mein ek hi action aur ek hi camera move likho. Zyada actions likhne se model confuse hota hai.

- Har prompt ke saath negative prompt bhi likho. Jo nahi chahiye wo likhna utna hi zaroori hai jitna jo chahiye.

- Character wale prompts mein haathon ki ginti saaf likho — e.g. "one hand holding magnifier, other hand on hip, exactly two hands" — aur negative mein `extra hands, extra limbs, deformed hands` bhi likho. (17 Nov 2026 ka lesson: lomri detective clip ke aakhri scene mein 3rd hand ban gaya tha, user ne pakda.)

- SOUND slot sirf native-audio tools mein rakho, jaise Muse-native aur Veo. Silent tools mein is slot ko chhor do aur music baad mein lagao.

- Tayyar prompts ke liye `08-prompt-library.md` aur Formula se rebuilt premium prompts ke liye `11-premium-prompts.md` dekho.

## Consistency rakho

- Har project ki shuruaat mein style-lock sheet banao. Fixed style phrase, 3 colors ki palette, lighting phrase aur camera default likho. Sheet `10-master-skills.md` section 2 mein hai.

- Character ke liye ek fixed character-block likho aur har prompt mein usay word-for-word copy karo. Block ko kabhi reword mat karo.

- Text-to-video se pehle image-first workflow use karo. Pehle Muse se reference image banao, phir usi image se har clip image-to-video mode mein banao.

- Muse-native mein pehli generation ka `snapshot_id` agle clips mein reference karo taake visual context carry ho.

- Jahan tool seed deta hai wahan ek hi seed reuse karo aur usay project notes mein likh lo.

- Har clip se pehle continuity checklist tick karo. Outfit, baal, background, lighting, palette, camera direction aur time of day sab match hone chahiye.

## Assemble karo aur quality check karo

- Clips jorne, audio merge karne, text overlay aur subtitles ke liye ffmpeg use karo. Tested commands `09-muse-capabilities.md` mein hain aur test results `tests/TEST-RESULTS.md` mein hain.

- Sound 3 layers mein mix karo. Voice bed sab se upar, music bed voice ka 20 se 25 percent, aur SFX accents sirf visual beats par. Commands aur mood table `10-master-skills.md` section 4 mein hain.

- Har video ko export se pehle Quality Rubric par score karo. 10 points hain aur pass 8 ya zyada hai. 8 se kam par failing points ki fix list do.

- Frame check 3s, 7s AUR 9s (aakhri 2 sec) par karo — sirf beech wale frames par bharosa mat karo, kyunke 3rd hand artifact sirf aakhri scene mein nikla tha.

- Video mein text AI se generate mat karwao. Text hamesha editor ya ffmpeg se lagao, warna gibberish banega.

- Export settings platform ke hisaab se rakho. Shorts ke liye 9:16, 1080x1920, 30fps. Settings `07-workflows.md` ki cheat sheet mein hain.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Kling](https://klingai.com/) for lambi clips, action scenes aur built-in lip-sync. Prompt aur style-lock sheet browser task mein le jao aur clip ki length aur lip-sync result verify karo.

- [Google Flow](https://labs.google/fx/tools/flow) for Veo 3.1 se realistic clips aur native audio. Prompt browser task mein le jao aur audio aur realism verify karo.

- [Runway](https://runwayml.com/) for product shots aur style control. Reference image aur prompt browser task mein le jao aur control result verify karo.

- [Suno](https://suno.com/) for background music aur SFX-style tracks. Mood aur tempo browser task mein le jao aur download aur commercial rights verify karo.

## Alternatives for better results

- Pehle Muse se 10 second ka test clip banao aur style check karo, phir paid tool par final clip banao. Is se credits bachte hain.

- Jab character consistency mushkil ho to chehre se door wide shots lo ya clip chhota karo. Drift kam nazar aata hai.

- Stock footage ko AI clips ke saath mix karo. Faceless Shorts mein ye waqt bachata hai aur result professional lagta hai.

## Higgsfield / Freefield se seekhe methods (20 Nov 2026)

Higgsfield ke models copy nahi ho sakte, lekin unke methods Muse ki skills mein aa gaye hain. Detail `~/workspace/higgsfield/` library mein hai (files 04, 06, 07, 08).

### Camera vocabulary — Cinema Studio se

CAMERA slot mein ab sirf "camera pan" mat likho — move ka naam + lens + speed teeno likho:

- **Moves (Higgsfield ki list se):** orbit/arc 360°, crane shot, dolly zoom, FPV drone dive, whip pan, slow push-in, tracking shot, low-angle hero shot, high-angle, Dutch angle, POV, rack focus.
- **Lens:** 35mm prime (natural), 85mm portrait (close-up, bokeh), 8mm wide (epic scale), telephoto compression (distant feel).
- **Aperture/DoF:** f/1.4 wide open (creamy background), deep focus (sab sharp).
- **Film look:** 35mm film grain, 8mm vintage, DV camcorder, clean modern.
- **Rule wahi hai:** ek clip = ek camera move. Freefield ka cinema-video 3 moves tak karta hai, lekin Muse-native mein ek move hi rakho — zyada moves se model confuse hota hai.

### Soul ID-style character consistency — bina training

Higgsfield Soul ID 20–80 photos se train karta hai. Freefield ka method (bina training) Muse ke method se milta hai:

- Project start mein **character reference sheet** banao: front, three-quarter, profile, 2–3 expressions — image-first workflow se.
- Har prompt mein fixed character-block word-for-word + drift locks (negative mein jo nahi chahiye).
- Last-frame chaining: clip N ka aakhri frame → clip N+1 ka image input.
- Naye scene se pehle reference set ko prompt ke saath review karo. Soul Cast jaisa rapid prototype: 1–3 reference images se pehle ek test clip, phir poora scene.

### Character replacement — recast approach

Video mein ek character replace karna Muse ke built-in tools se nahi hota. Raaste (priority order):

1. **Freefield `recast` (free)** — SCAIL-2 + SAM 3.1 tracking: video mein person track karke replace karta hai. GPU chahiye → Modal free tier ($30/mo credits). Deploy guide: `~/workspace/higgsfield/08-modal-deploy-guide.md`. Jab user clip + character image bhejega aur Modal token connect hoga, tab ye raasta use hoga.
2. **Higgsfield Genjutsu object-swap (paid API)** — `POST /higgsfield/genjutsu/motion-transfer/v1.0` aur object-swap endpoint. Connector `custom.higgsfield` ready hai; user ki API key chahiye.
3. Inputs jo chahiye: source clip (4–30s), character reference image(s), "baaki sab kuch exactly same" ki requirement.

### Freefield apps jo Muse ke kaam se related hain

- `motion-transfer` (Wan Animate 2), `genjutsu` (reference sheet → clip), `cinema-video` (33 camera moves), `dub` / `speak` / `talking` (lip-sync), `music` / `sfx`, `extend-video` (last frame se aage barhao). Ye sab Modal GPU par chalte hain — Muse ki machine par nahi.
