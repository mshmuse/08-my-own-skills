# Voice Note Transcription

User ke voice notes faster-whisper se transcribe karo. Setup 19 Nov 2026 ko verify hua.

## Setup (verify hua)

- **faster-whisper 1.2.1** — venv: `~/workspace/venvs/whisper/`
- **whisper-small model** — `~/workspace/models/whisper-small/` (model.bin 483MB, load-verified)
- **Transcripts** — `~/workspace/transcripts/`

## Sab se ahem rule: Urdu ke liye kabhi tiny mat use karo

**whisper-tiny Urdu transcripts ko garbled kar deta hai.** Urdu voice notes ke liye hamesha **whisper-small** (ya us se bara model) use karo, language Urdu force karke.

Verify hua natija (19 Nov): 124 second ke voice note ka whisper-small transcript poora Devanagari mein aaya — tiny se bohat behtar, lekin jagah jagah abhi bhi garbled tha.

## Kaise karo

- Lambi recordings ko bounded chunks mein transcribe karo aur beech mein ruka kaam dobara shuru kiye baghair resume karo (system skill `transcribe-recordings` ka pattern).
- Transcript ko `~/workspace/transcripts/<name>/transcript.txt` mein save karo.
- Agar user ne script ya context pehle se diya ho to us se match karke transcript ki tasdeeq karo — lekin transcript mein apni taraf se words mat bharo.

## Kabhi ye mat karo

- **Garbled transcript ko kabhi user ki baat ke tor par pesh mat karo.** Jahan shak ho, wahan saaf likho ke ye hissa unclear hai.
- Transcript ka daawa sun kar verify kiye baghair mat karo — Muse audio sun nahi sakti, sirf text dekh sakti hai.
- Model chhota karke waqt mat bachao — tiny ki "fast" transcript bekaar hai.

## Imandaar limits

- Whisper-small bhi Urdu mein jagah jagah garbled hota hai — transcript ko draft samjho, final nahi.
- Sound ka mood ya tone transcript se verify nahi hota.
