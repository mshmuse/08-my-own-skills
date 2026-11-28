# UR SOHAIB Website Builder

UR SOHAIB jaisi creator website banao — nafay3d.com ke structure par, "UR SOHAIB" branding ke saath. Ye skill 16 Nov 2026 ko banayi gayi asal website se likhi gayi hai.

## Pehle saaf batao: public link milega ya nahi

Website banane se PEHLE user ko batao ke kaun si qism ban rahi hai — ye trade-off chhupao mat:

- **Fullstack (artifact slug `ur-sohaib`):** newsletter signups apne backend DB mein save hote hain, lekin **koi public link nahi mil sakta** — sirf user ki Library mein rehti hai.
- **Static copy (artifact slug `ur-sohaib-website`):** wahi content, backend nahi (newsletter mailto handoff se hoti hai), lekin **publish ho sakti hai — public link milta hai** jo kisi bhi browser mein khulta hai.

User ko link share karna hai to static banao. Backend chahiye to fullstack banao aur saaf batao ke link nahi milega.

## Structure (UR SOHAIB site se)

- **Hero:** "Hey, I'm UR SOHAIB" + AI-generated cartoon DP.
- **Style library:** 48 styles, har ek ke saath generated thumbnail, filters, copyable prompts, "Get the prompt".
- **Skill cards:** Faceless Shorts + AI Video Editor — install steps ke saath.
- **Clone-any-style prompt builder.**
- **Skill downloads** aur **newsletter signup**.
- **YouTube card.**

## Publish flow

- Publish ke liye user ki approval chahiye (approval card). **Pehli approval timeout ho gayi thi, doosri approve hui thi** — agar approval timeout ho to dobara bhejo, haar mat mano.
- Public link ka format: `https://muse.ai/s/<slug>-<id>/<token>` — jis ke paas link hai wo khol sakta hai.

## Imandaar gaps (dobara mat chhupao)

- **YouTube:** koi asal channel URL kabhi nahi diya gaya — card mein likha hai "Search UR SOHAIB on YouTube". Agar user URL de to `artifact.edit` se slug `ur-sohaib` mein add karo.
- **Skill downloads:** buttons starter-kit text file download karte hain, Nafay ki original skill files nahi.
- Public link ko `browser.open` se fetch karne ki koshish mat karo — tool `control_plane_destination_blocked` deta hai; ye link kharab hone ka saboot nahi hai.

## Branding rules

- "UR SOHAIB" har jagah jahan original mein creator ka naam tha.
- DP aur thumbnails AI-generated — user ki real photo use mat karo jab tak wo khud na de.
- Share message tayyar karke do (Roman Urdu, link ke saath) taake user dost ko bhej sake.
