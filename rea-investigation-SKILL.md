# REA Investigation

## Kab ye skill use karo

- Jab user kahe ke kisi **app, binary, website ya capture ko samjho** — wo kaise kaam karta hai, us mein kya hai — ya us jaisa kuch banao.
- Method **REA (Reverse Engineer Anything)** ka hai: morluto/rea, version **6.9.0**, commit `3676ec6`, install + test **16 Nov 2026 ko verify** hua (sample JS app par asli analysis + Evidence JSON). Poora method `~/workspace/rea/REA-METHOD.md` mein hai.
- Ye skill `static-analysis` (CodeQL/Semgrep security scanning) se alag hai — wo vulnerabilities dhoondta hai, ye **kisi cheez ko samajhne** ka evidence-first tareeqa hai.

## REA ka sab se bara usool

**Observation, inference aur unknown ko alag rakho — kabhi mix mat karo.**

- **Observation** — jo asal mein dekha gaya (file mein ye code hai, is address par ye string hai).
- **Inference** — jo observation se nikala gaya (ye function shayad login handle karta hai).
- **Unknown** — jo pata nahi chala (ye code runtime par chalta hai ya nahi, static analysis se pata nahi chalta).
- **Static analysis ko runtime behavior mat samjho.** Jo cheez observe nahi hui, use **"unknown"** likho, **"absent"** mat kaho.

## Investigation ka method

### 1. Target pehle route karo — sahi tool chuno

Sawal se pehle target ki qism pehchano, phir us ka tool:

| Target | Pehla tool / command |
|---|---|
| ASAR ya extracted JavaScript/Electron tree | `analyze_javascript_application` |
| ZIP/APK/IPA/MSIX/DMG ya PyInstaller exe (member inventory) | `open_binary`, phir `inspect_artifact` |
| Native binary (pseudocode, assembly, strings) | `open_binary` + provider (Hopper/Ghidra/IDA/Kuna) |
| .NET assembly (PE/CLI) | `inspect_managed_artifact` |
| Android APK code/classes | `inspect_android_package` |
| Firmware image | `inspect_firmware_regions` / `extract_firmware` |
| Browser page / SPA traffic | `list_browser_targets` / capture tools |
| Saved HAR/SAZ/qlog capture | `inspect_web_network_capture` |
| SQLite database snapshot | `inspect_sqlite_database` |
| WASM / EVM / Go / Rust / PE / ELF / kernel module waghera | us ka dedicated `inspect_*` tool |

- Agar user sirf "meri app" kahe aur koi path ya naam na de, to **pehle poocho** — andaze se koi example app mat chuno.

### 2. CLI se chalao (MCP nahi)

Muse REA ke supported MCP clients ki list mein **nahi** hai — is liye yahan REA **CLI se direct** chalta hai:

```bash
node /home/hatch/workspace/rea/scripts/rea.mjs <command> --json
```

- Koi MCP registration nahi ki gayi. `rea setup` / `install.sh` nahi chalaya gaya — install sirf cloned source se hua hai (`npm ci` + `npm run build:cached`).
- REA **local-only** hai: koi account, deposit ya external service registration nahi hai.

### 3. Summary-first kaam karo

- Pehle default/summary result lo, poora graph mat mango. Bara result ho to `detail: "summary"` ke saath lo, phir `inspect_analysis_view` se sirf wo module/section dekho jo sawal ka jawab de.
- **`parent_evidence_id` sambhal kar rakho** — usi se baad ke views, traces aur comparisons hote hain.
- Ek hi analysis dobara mat karo. Agar result oversized ho, to retained Evidence se chhota view lo, producer ko dobara mat chalao.
- Bara output file mein save karo — poora Evidence chat mein mat daalo.

### 4. Sirf baaqi sawal trace karo

- Jab seed maloom ho (ek function, route, string, IPC channel, module), to `trace_application_feature` se sirf us ka incoming/outgoing trace karo.
- Broad bidirectional trace se bacho — wo ghair-mutaliqa modules bhi kheench lata hai.
- Module ka item/page pehle dekho; agar us se jawab mil jaye to trace ki zaroorat nahi.

### 5. Evidence ke saath jawab do

- Har conclusion ke saath **Evidence ID** likho.
- **Limitations aur incomplete coverage bhi likho** — jo check nahi hua, wo chhupao mat.
- Version comparison mein sirf digest, source-map ya structural fingerprint ke match qabool karo; module number ya minified naam identity nahi hain.
- Runtime sawal ka jawab static evidence se nahi hota — us ke liye runtime observation (browser/Electron/process capture) chahiye, aur wo sirf tab jab user ne ijazat di ho.
- Jawab Roman Urdu mein samjhao, har daaway ke saath Evidence ID aur limitations.

### 6. Bare investigation ka staged workflow

1. Request ko sawalon ki checklist banao — har jawab ke liye kaun si evidence chahiye.
2. Pehle se maujood session, Evidence aur bookmarks reuse karo; duplicate session mat kholo.
3. Sab se chhota useful overview/inventory lo; har sawal ko entry point se result tak follow karo.
4. Config aur packaged resources bhi dekho — sirf code se behavior infer mat karo.
5. Conclusion ko us evidence type se corroborate karo jo us ke liye zaroori hai.
6. Har conclusion ko Evidence ID, confidence, search boundary aur baaqi unknowns ke saath ek **finding ledger** mein likho.
7. Aakhir mein checklist dobara dekho — har sawal answered, partially answered ya unresolved mark karo.

### 7. Kaam khatam karna

- Agar user kuch **banana** chahe, to normal coding tools se banao — **observed behavior aur apne design choices ko alag rakho** (jo REA ne bataya wo "observed", jo tum ne decide kiya wo "design choice").
- Native session khula ho to `close_binary` se band karo. Investigation `reset_investigation` se khatam karo; zaroorat ho to `save_path` se pehle Evidence bundle save karo.

## Kya yahan chalta hai, kya nahi (imandaari se)

**Baghair extra engine ke chalta hai (verified):**

- JavaScript/Electron apps (static): modules, imports, source maps, routes, IPC, native add-ons — **test ho chuka hai** (sample app, `~/workspace/rea/sample-app/` + `sample-app-evidence.json`).
- .NET assemblies, archives/packages (ZIP/APK/IPA/MSIX/DMG/PyInstaller/Bun/Deno/Node SEA), Go/Rust binaries, PE/ELF/Mach-O inspection, WASM (WABT chahiye), EVM bytecode, SQLite snapshots, model artifacts (GGUF/safetensors), IL2CPP, Godot PCK, UnityFS, ESP32 images, kernel modules, Python .pyc, Erlang BEAM, Apple .ips crash reports, Windows shortcuts (.lnk), saved captures (HAR/SAZ/qlog, PCAP with TShark, signals with sigrok).
- Catalog: **196 CLI commands, 255 MCP tools, 6 MCP prompts.**

**Yahan installed NAHI hain — ye kaam nahi karenge:**

- **Native deep analysis** (pseudocode/assembly/decompile): Hopper, Ghidra, IDA, Kuna mein se koi installed nahi hai (doctor ne confirm kiya).
- **Android decompile:** JADX + full JDK — Java bhi installed nahi hai.
- **Firmware extraction:** Binwalk/Unblob.
- **Browser observation:** Chrome-family browser.
- WASM: WABT 1.0.42; packets: TShark 4.x; signals: sigrok-cli 0.7.2.

**REA koi security verdict nahi deta** — `audit-release-exposure` bhi sirf ye batata hai ke shipped artifact se kya recover hota hai, ye nahi ke app secure hai.

## Zaroori files

- `~/workspace/rea/REA-METHOD.md` — poora method (Roman Urdu)
- `~/workspace/rea/.agents/skills/reverse-engineer-anything/SKILL.md` — main workflow skill (v62) + `references/` (javascript-applications, native-and-artifacts, evidence-workflows, runtime-observation, android-applications, environments, desktop-build, connection-and-recovery)
- `~/workspace/rea/docs/getting-started/cli.md` — CLI commands aur Evidence workflows
- `~/workspace/rea/INSTALL-STATUS.md` — verified install/test facts

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.
