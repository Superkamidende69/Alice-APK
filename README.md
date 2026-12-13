# Alice AI for Android

[Download Alice AI 0.64.0 for ARM64 Android](https://github.com/Superkamidende69/Alice-APK/raw/main/Alice-AI-Android-0.64.0.apk)

Open the downloaded APK on your phone or tablet to install it. Models are downloaded separately inside Alice AI.

## Alice AI 0.64.0 — separate thinking and final answers

Recognized thinking from local GGUF models now appears in a separate, collapsed **Thinking** section above Alice's final answer. Thinking is saved separately with the chat; Copy, Share, voice, conversation context and background notifications use the final answer. The draft can be expanded locally, but it is raw model output and may be incomplete or misleading. Previously saved mixed replies are not rewritten, so start a new chat after installing.

For recognized Qwen3 thinking templates, Alice reserves output space for an answer. **Automatic** uses a direct-answer prefix when the template explicitly supports switching thinking off; otherwise it lets the model think before answering. The per-model **Response mode** offers Automatic, Model template, and Direct answer. Model template permits a larger thinking budget. A **thinking budget reached** label appears if Alice closes a thinking phase to make room for the answer. These controls are best-effort, and a small model can still produce an incomplete, poor or thinking-only answer. A thinking-only pass gets a clear local status and Retry instead of an empty chat message or Continue. Stop and background checkpoints preserve a bounded local draft without passing it into future prompts.

**Settings → Chat & display → Prefer finished answers** adds brief guidance to favor a direct, readable answer over narration of how the model plans to respond. Model personality and other instructions remain available. Model cards and diagnostics show the selected response mode alongside template-based thinking detection.

The linked, working non-Custom **LuckySexySuccubusQueen135Age/SexyGPT-v2-Thinking-Female-gguf** Q4_K_M file was checksum-verified and exercised through the production Java GGUF bridge and patched native runtime on the build host at a 1,024-token context. With the bounded thinking phase it produced separate final text for both a greeting and a story request. The malformed Custom export remains a different, unsupported file. This host check establishes the output boundary for those requests, not general answer quality or device performance.

**Validation:** all **447 automated tests passed**, with no failures, errors or skips. Native checks covered context/output limits, cancellation, recovery and model-specific response modes. Original APK signing identity, ZIP integrity and 16-KiB alignment passed. Physical Android voice, background execution, layout and general answer quality still need device testing.

Install over the existing Alice AI app. Models remain separate downloads.

Version: **0.64.0**, Android version code **86**.

APK SHA-256: `3c26a40b45d75a62dc80cac6c92c2cbb9d40e402ca433c63ffd6d60d4a487b92`

## Alice AI 0.63.1 — thinking labels and cleaner answers

Model cards in **Models → Library** and **Browse** now show:

- **Thinking detected:** recognized thinking markers were found in the local embedded chat template.
- **Switchable thinking:** the template includes those markers and an `enable_thinking` conditional. This describes a declared template option; it does not add an Alice toggle.
- **Thinking not detected:** the inspected template has no recognized markers. This does not establish that a model cannot reason; other formats may be unrecognized.
- **Thinking unverified:** the file is not downloaded, its format/template cannot be inspected, or inspection is incomplete, invalid or over its limits.

Open an installed model for the evidence and Alice's response mode. Copyable model diagnostics include the same details. A **Direct answers** suffix identifies Alice's current direct-answer prefix policy, not a guarantee that a model will obey.

Inspection runs off the UI thread, without loading weights, using the network or editing model settings. Template reads are limited to 64 KiB within the bounded GGUF metadata scan. Results are cached for up to 64 current file paths and invalidate when observed size or modification time changes. Undownloaded cards remain unverified; model names are not used as evidence. Phone cards were rendered and inspected at 390×820.

This APK also includes the unpublished 0.63.0 answer-handling changes. Recognized Qwen3 ChatML thinking templates now start with the thinking block closed to favor direct replies. Templates can place the opening thinking marker in the prompt, so the runtime now reports that state to the output filter. Recognized leading reasoning is filtered before reaching GGUF chat, speech, checkpoints and model-call consumers. Shared reply cleanup handles explicit leading blocks, streamed tag fragments and complete returned responses. Stop remains active while thinking is hidden; a reasoning-only pass gets a specific final-answer limitation.

The filter does not guess which arbitrary untagged prose is private reasoning. Previously stored untagged text is not rewritten. **Start a new chat after updating** to avoid feeding earlier mixed replies back into the model. Generated-token statistics still count tokens spent thinking. Fine-tuned models can disregard brevity instructions.

The linked non-Custom **LuckySexySuccubusQueen135Age/SexyGPT-v2-Thinking-Female-gguf** Q4_K_M file was publisher-checksummed and tested through the production Java GGUF bridge and patched JNI runtime on the build host at 1,024 context tokens. The closed thinking prefix was confirmed and it generated a nonempty 29-token reply without exposed thinking tags. This is distinct from the earlier malformed Custom export.

**Validation:** all **430 automated tests passed**, without failures, errors or skips. The included 0.63 native changes also passed 20 native assertions and the linked-model host test. Original APK signing identity, ZIP integrity and 16-KiB alignment passed. Physical Android layout, voice, performance and general model answer quality remain device checks.

Install over the existing Alice AI app. Models remain separate downloads.

Version: **0.63.1**, Android version code **85**.

APK SHA-256: `6cc8b56fa12219315246fe24cbbc0edfc597e3a2b57f9ea55297977d7161bb4b`

## Alice AI 0.62.1 — Dirty-Alice template compatibility

The native runtime now recognizes the published Dirty-Alice custom chat template when llama.cpp's ordinary formatter rejects it. Matching uses template contents, independently of filenames or catalog entries. It handles both literal and escaped newline forms and preserves message text. The custom format uses its own start boundary instead of prepending the legacy export's misleading quote-valued BOS token. Other model formats retain their existing handling; this is a specific compatibility formatter, not universal Jinja support. Model weights are not edited.

To use the tested Dirty-Alice export:

1. Install this APK over the existing Alice AI app.
2. Open **Models → Browse → Paste link** and enter **https://huggingface.co/mradermacher/Dirty-Alice-GGUF**.
3. Download **Dirty-Alice.Q4_K_M.gguf** — **319,740,480 bytes**, approximately **320 MB**.
4. Select it and start a new chat. Models remain separate downloads.

The publisher-checksummed Q4_K_M at revision `f8303112110ecfba455f317b20573d23188d263d` successfully loaded and generated a greeting through the patched native JNI runtime on the build host with a 1,024-token context. Model SHA-256: `ad51ef4ef7e8347175a05725ccecaba58319aa3cebf9de1f0d4e26290ce8f8db`.

The original **D1rtyB1rd/Dirty-Alice/Dirty-Alice-fp16.gguf** (934,267,936 bytes) passed template loading after this fix but immediately ended the tested replies without text. Its runtime also warns of missing pre-tokenizer metadata. A host-only experiment supplying Qwen2 pre-tokenizer metadata did not resolve that empty output; the experimental override is not shipped. This original artifact is not claimed repaired. Use the tested Q4 re-export for this model.

**Validation:** all **400 automated tests** and **15 native formatting assertions** passed. Original APK signing identity, ZIP integrity and 16-KiB alignment passed. The Q4 model smoke test ran on the build host; physical Android loading, RAM fit and general reply quality still need device testing.

Version: **0.62.1**, Android version code **83**.

APK SHA-256: `a4c1e7b0c0bcf98294d49de835824f32956429ff7dc51fa071acaf1a0e68499d`

## Alice AI 0.62.0 — detailed RAM and model error diagnostics

Open **Home → RAM details**, **Settings → Device → RAM details**, or **Models → Library → select model → RAM details**.

- Device RAM shows Android available memory, usage, low-memory status, threshold and headroom, with explicit binary MiB/GiB units.
- Alice's visible process footprint shows proportional resident memory (PSS), process coverage and the highest observed subtotal during the visit. Java/native heaps, RSS, cache and swap appear separately; overlapping counters are not added together.
- Measurements refresh every 15 seconds while the page is visible. Refresh and Copy RAM report are available. Home uses lightweight device readings; no background memory monitor or new permission is added.
- Selected-model estimates distinguish disk weights, context-scaled F16 KV cache where the GGUF header supports it, and a rough runtime/compute allowance. Unsupported or incomplete headers remain Unknown. The catalog fit filter remains a generic estimate; neither estimate guarantees fit.
- Optional **Inspect model file mappings** separates virtual mapped size from resident RSS/PSS for the selected file in the main process. It excludes KV/compute allocations and other processes. No mapping does not mean zero model memory.

Android can cache readings and restrict process visibility. Available memory includes memory Android expects to reclaim; swap is not extra physical RAM. Heap counters overlap process footprint. These are OS observations and clearly labeled estimates, rather than an exact per-model allocation meter.

This release also includes the unpublished 0.61 model diagnostics: chat and on-device tests retain the actual bounded inference error instead of always reporting format/RAM. Tap **Model error**, or open **Models → Library → select model → Model diagnostics**, to inspect and copy the local GGUF header, selected context and last failure. Reports exclude prompts and replies; model weights are not edited and nothing is uploaded automatically. Native load/decode failures retain their available error details. This exposes the reason a particular file fails; it does not guarantee support for every GGUF architecture or repair the linked gated SexyGPT model.

Install over the existing Alice AI app. Models are separate downloads.

**Validation:** all **400 automated tests passed**, with no failures, errors or skips. APK original signing identity, ZIP integrity and 16-KiB alignment passed. Physical-device RAM accuracy, process restrictions and model loading still require verification on the target device.

Version: **0.62.0**, Android version code **82**.

APK SHA-256: `b96fa56d9496fb2ac784302f36933f1df6bd16297ca70850db3b41c02a12c7dd`

## Alice AI 0.60.0 — date-aware free search

Web search remains **free, with no API key or subscription**. Automatic filtering now recognizes requests such as today, now, current/latest, yesterday, this week, this month and this year using the device clock and time zone. Results show the evidence window and applied search filter. Manual search ranges remain available.

To ask about current information:

1. Open **Home → Web search** or **Tools → Web search**.
2. Keep **Automatic · match the question** and enter a clear question.
3. Choose **Read & answer** to read up to three public source pages before generation.
4. Inspect the publication dates, excerpts and citations.

For current questions, search summaries, undated pages, future-dated pages and publications outside the requested window cannot establish a current answer. A recently published excerpt containing only older-year references is flagged as historical. Mixed-year evidence keeps a warning to distinguish the periods. If no source qualifies, Alice returns an explicit source-check limitation before loading a model.

Fetching a page today does not prove its figures are current. Publication metadata is kept separate from fetch time, modification dates and event times. Static Article/NewsArticle JSON-LD can supply datePublished without executing scripts. Grounded prompts include the captured device date and evidence window, and a final check replaces recognizable older-year-only drafts with a limitation.

Research agents use date-aware search and conclusion checks, including when a model's search phrase omits the goal's temporal words. Source-read status and publication dates remain in saved task records. Ordinary daily planning and successful local clock/device observations retain their existing behavior.

This is conservative English phrase/date screening, not verification of every fact or measurement period. Useful undated live pages may be refused, provider filters can still return older material, and model answers still require source review. Generic current/latest uses the last seven calendar dates; today uses the local calendar day and this week starts on Monday. Device clock accuracy matters.

The 0.59 interface and existing local assistant features are retained. Models are separate downloads; install this APK over the existing Alice AI app.

**Validation:** all **371 automated tests passed**, including stale-year cases, time-zone boundaries, date anchoring, publication metadata, grounding, source-reading consent and research-agent checks. A live host check returned ten public results and correctly classified an undated IANA page as having an unknown publication date for current-information purposes. Original signing identity, APK ZIP integrity and 16-KiB alignment passed. Physical-device networking, source coverage and model answer quality still need testing.

Version: **0.60.0**, Android version code **80**.

APK SHA-256: `1a3b1036aeb1fe752eef4870ee1d141c92aaeac81c2c3cf5d69681e92c145625`

## Alice AI 0.59.0 — organized interface rebuild

Alice now uses five persistent destinations: **Home**, **Chats**, **Tools**, **Models** and **Settings**. Phones use bottom navigation; wider screens use a fixed left rail. The black background remains, with a shared hierarchy of headings, cards, fields and controls.

- **Home:** start or continue a draft, use voice or web search, inspect the selected model/context and device resources, and reopen recent chats. Tablet Home uses two columns.
- **Chats:** a dedicated searchable conversation page with message counts and latest-message excerpts.
- **Tools:** searchable groups for Research & knowledge, Create & communicate, Plan & organize, and Configure & automate. Tablet layouts use two columns.
- **Settings:** separate Assistant, Memory & context, Chat & display, Voice, Device, and About & privacy sections.
- **Chat:** separated message turns, a compact scrollable action strip, and a composer checked at compact sizes.
- **Agents and image tools:** pinned headers and grouped controls. Image-model management has Library, Add models and Setup tabs.

Open **Tools → Agents**, **Tools → Skills & tools**, **Tools → Image studio**, or **Tools → Camera & media** for those features. Personality is under **Settings → Assistant**; memory and context controls are under **Settings → Memory & context**. Free web search remains available from Home and Tools.

Navigation stays visible inside models, settings and chat history, and adapts when window height is limited. The selected page, settings section, tool/history filters and model-library tab restore alongside the existing draft state. Switching pages keeps one top-level page open at a time.

Existing local models, chats, memory, tools, voice, image generation, downloads, Stop controls and background work are retained. Models are downloaded separately. Install this APK over the existing Alice AI app.

Optional rendered previews: [Phone Home](Alice-AI-0.59.0-Phone.png) · [Tablet Tools](Alice-AI-0.59.0-Tablet.png)

**Validation:** all **349 automated tests passed**, including the existing feature suites and new navigation, state recovery, settings, compact-layout and tablet-column checks. Native phone/tablet renders were inspected. Original signing identity, APK ZIP integrity and 16-KiB alignment passed. Physical-device layout, keyboard/insets, accessibility and background behavior still need device testing.

Version: **0.59.0**, Android version code **79**.

APK SHA-256: `ba35fffde0cea3a490364f65f30f1046b59a5e679fa8609f814ba4f83977d795`

## Alice AI 0.58.0 — free web research, tools and local agents

Web search stays **free, with no API key or subscription**. Open **Home → Web search** to use date-range and website-only filters, up to ten results, duplicate cleanup, Refresh and one-tap research across up to three different websites. Search uses DuckDuckGo's public HTML/Lite pages. Ordinary failures get at most one alternate-format request; verification/rate limits offer the browser.

Source reading uses two workers and an eighteen-second overall wait while preserving citation order. Source cards distinguish search summaries from fetched page excerpts and show fetch time plus a valid site-provided publication date when available. Date filters depend on the search engine. Unavailable pages keep an explicitly labeled summary fallback. Answers still depend on the selected local model; source links do not guarantee correctness.

This APK also includes the unpublished 0.55–0.57 improvements:

- **Home → Skills & tools:** per-chat reply profiles, a bounded custom profile, tool-route preview, separate sensor/model-selection controls, and Editing, Decision support and Troubleshooting profiles.
- **Local utilities:** unit/temperature/storage conversions, calendar-day calculations, tips, bill splits and Unicode text statistics without loading a language model.
- **Home → Agents:** Planning, Research and Device diagnostics with one local model, actual tool-result traces, saved tasks, manual Resume, background progress and Stop.
- Agent runs allow at most six decisions and five minutes. Tools are read-only; web/device access is opt-in. Invalid plans, repeated calls, disabled tools, context overflow and storage errors are handled explicitly. Conclusions can be wrong; inspect observations.

Models remain separate downloads. Local inference stays on the device. Web queries go to DuckDuckGo and selected source sites are contacted when you choose to read them. No paid search service, hosted Alice relay, model API, arbitrary code execution or simultaneous multi-agent execution is added.

**Validation:** all **337 automated tests passed**, original APK signing identity, ZIP integrity and 16-KiB alignment passed. A live host check returned ten Android documentation results and read an IANA source page. Physical Android UI/network/background behavior and model-specific answer quality still need device testing.

Version: **0.58.0**, Android version code **78**. Install over the existing Alice AI app.

APK SHA-256: `4558cc72f3718dcb008a699beb78df2b1440a43718b94a25432ffd683f3eb4f4`

Version 0.43.0 adds automatic working memory, a review inbox for proposed long-term memories, and memory maintenance for conflicting facts and review reminders. All memory processing stays on the device.

Version 0.44.0 removes the fixed 384-token text-output ceiling, adds bounded automatic continuation for GGUF and KLM output limits, and provides Continue for the latest model answer. Answer review preserves the full draft when it cannot fit a complete review. All 130 automated tests passed; physical-device testing remains.

Version 0.46.0 includes a Stop button that keeps partial chat output, background chat generation with an ongoing notification and Stop action, and progress recovery. Allow notifications to use the background Stop control. Force-stopping the app ends generation.

Repetition safeguards now detect repeated sections, numbered list items and substantial answers recycled from recent turns. Replies stopped for repetition are omitted from future model context. Exceptions support explicit repetition requests, fenced code and Markdown tables. Automatic continuation is off by default. All 159 automated tests passed; physical-device testing remains. Paraphrased loops may still evade detection.

Version 0.49.0 includes per-model GGUF context choices up to 8,192 tokens where supported, a context-usage meter, editable extractive rolling summaries and original-message retrieval. Context priorities let each chat favor Balanced, Recent conversation or Memory recall.

Draft context preview shows the planned textual prompt and selected sources without sending the draft or generating an answer. It uses the loaded model tokenizer when available; otherwise counts are clearly labeled estimates. Semantic matching, local tools and attachments are not simulated. Find these controls under Settings or Chat options → Memory for this chat.

All 189 automated tests passed, and APK signing checks passed. Physical-device testing remains. Larger context uses more RAM and can slow replies. Existing Stop, background generation, memory controls and repetition safeguards are retained.

Version 0.50.0 adds live tokens-per-second and saved average output speed for managed chat replies, including background notification readouts. Tap a reply's speed badge for generated-token totals, first-output latency and elapsed request time. Toggle the meter under Settings → Chat → Show token output speed.

GGUF and KLM use runtime token counters; other runtime rates are explicitly labeled estimates. Averages exclude model loading and prompt-processing waits, and include review/continuation generation intervals. Very short or single-chunk replies may have no measurable rate. All 199 automated tests and APK signing checks passed; physical-device testing remains.

## Alice AI 0.52.0 — local image generation

Open **Home → Image studio**, or type **create an image of …** / **/image …** in chat to prepare a prompt. Download the separate **SD 1.5 Q4_0** pack (about **1.57 GB**) inside the studio. The pinned model revision and SHA-256 are verified; its CreativeML OpenRAIL-M license is linked on the download page. No image model is bundled in the APK.

- Generate one image locally with prompt/negative prompt, 256/384/512-pixel size, 12/20/30 steps and an optional seed.
- Background generation includes progress and Stop. A separate image worker process keeps native image failures from closing chat.
- Saved PNGs have previews, export through Android's file picker, sharing and deletion. Deleting the model leaves saved images intact.
- The chat model unloads before image generation. Minimum free-RAM estimates are 2,560 MiB for 256 pixels, 3,072 MiB for 384 and 3,584 MiB for 512. Fit is not guaranteed; close other apps and start at 256 pixels.

CPU image generation may take several minutes. This first image runtime supports the complete SD 1.5 pack offered in the studio. MOSS, Flux, SDXL and arbitrary LoRAs are not enabled. Generation is offline after downloading the model, and images remain private until you export or share them.

This update also includes stronger repeated-sentence detection and GGUF repetition penalties from 0.50.1, expiring action confirmations and interrupted-answer recovery from 0.51.0, and clearer rejection of unsupported chat-model add-ons from 0.51.1. Invalid text and excessive output are bounded, and a failed answer-review pass preserves the complete first draft.

**Validation:** all **240 automated tests passed**, APK integrity, signing identity and 16-KiB alignment checks passed. The pinned native runtime produced a complete 256×256 test image on the build host. Physical Android performance, memory fit, notifications and Stop behavior still need device testing.

APK SHA-256: `98c728e8ce3db1a54551bd82176f683b84780880f55d81a40986e332f565ea96`

## Alice AI 0.53.0 — open image-model library

Open **Image studio → Image models** to import local **GGUF/safetensors** weights, browse files in a Hugging Face repository, or download a direct HTTPS weight-file link. Repository downloads pin revisions and verify publisher SHA-256 checksums when available. Direct links support an optional expected checksum; otherwise a local fingerprint is labeled separately. Saved encrypted Hugging Face tokens are reused for access.

Select a base checkpoint/denoiser and assign matching CLIP-L, CLIP-G/OpenCLIP, T5 and VAE components as needed. Embedded components satisfy their slots. Alice reports missing components and checks file roles before loading. Changed or missing assets require re-import. Stored files can be inspected and deleted without deleting generated images.

Native paths cover **SD 1.x, SD 2.x, SDXL, SD3 and Flux 1**. Recognition is not a guarantee that a particular model variant, quantization or component combination will run. Imported setups are experimental. MOSS/Qwen-image, Flux 2, Wan and other newer architectures, arbitrary LoRAs, video/inpainting-only paths, split shards and ONNX/TFLite pipelines still require further support. No remote Python or pickle checkpoint code is executed.

Memory estimates now account for family, selected weight sizes and image size. Conservative free-RAM floors at 256 pixels are 2.5 GiB for SD 1.x, 3.5 GiB for SD 2.x, 6 GiB for SDXL and 12 GiB for SD3/Flux, with at least 1 GiB above selected weight bytes. Larger sizes add headroom. Large families will often exceed a tablet's RAM. Fit is not guaranteed. Existing background generation, Stop, saved PNGs, export and sharing remain.

This release fixes a 0.52.0 image-download bug: the chat-only GGUF header validator rejected valid image GGUFs with zero metadata fields. Image downloads now use image-container validation.

**Validation:** all **259 automated tests passed**, including container bounds, component assignment, changed-file rejection, deletion, zero-metadata GGUF downloads and checksum failures. The updated Java/JNI setup interface produced a complete SD 1.5 image on the build host. APK signing identity, integrity and alignment checks passed. Physical Android inference and other family/component combinations remain unverified.

APK SHA-256: `f37fa561d6682c74224c42664f09f76c2ebde2a3e2a1193d9fdc94a97a6c16dc`

## Alice AI 0.54.0 — LFM3 Omni vision, hearing and speech

Alice now offers all five language quants from [Abliter8 LFM3 Omni](https://huggingface.co/abliter8-ai/lfm3-2b-omni-abliter8-gguf), with its matching BF16 vision/audio projector. Downloads pin the repository revision and published SHA-256 checksums. The projector stays separate from chat models; known projector imports require their published checksum. Previously downloaded model-SHA files are recognized.

To set up the model:

1. Open **Camera & media → Setup** and choose **Abliter8 Q4_0** for the smallest language quant tested here.
2. Use **Download next missing file** for the language weights, then again for the matching add-on.
3. Select **Use selected Omni model for chat**.
4. Enable **Omni microphone hearing** for local model-based transcription in dictation/live voice.
5. Optionally enable **Native female speech (experimental)**. Your selected local female voice remains the default.

The pair needs about **2 GB download storage** and roughly **3 GB free RAM** before loading; larger quants/context require more. These estimates do not guarantee fit. Close other apps if needed. The stock LFM3 pair with its smaller add-on remains available separately.

Camera/photos and WAV analysis use the configured pair. Media answers can be continued in chat or read aloud. Microphone turns are limited to ten seconds, use local endpoint detection, stop when leaving the foreground and are not saved. Live voice follows transcription → chat/tools → speech; existing action confirmations remain.

Optional native speech uses LFM3's own depthformer/LiquidCodec path with the embedded TTS template's female-voice instruction. Synthesis uses bounded short chunks, supports cancellation and restores ordinary text-generation state afterward. PCM playback uses temporary audio focus. It is experimental, foreground-only and may be slower than voice packs. The model's natural pace applies; voice-pack/playback-speed choices apply to the default voice. Video, full duplex and voice cloning are not enabled.

**Validation:** all **277 automated tests passed**, plus real native host checks using the publisher-checksummed Abliter8 Q4_0 and BF16 projector: text generation, red-image recognition, speech transcription, native speech, speech round-trip transcription and text generation after synthesis cancellation. APK signing identity, integrity and alignment checks passed. Physical Android microphone/playback, tablet RAM fit and latency remain unverified. Other quants have not received the same host inference test. The model card leaves speech generation and video unqualified.

APK SHA-256: `f9e3b75ee5ac1ed0e05ee2573cc13a0297a4a06311479d6743f49be194b02fec`
