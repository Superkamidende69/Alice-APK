# Alice AI for Android

[Download Alice AI 0.53.0 for ARM64 Android](https://github.com/Superkamidende69/Alice-APK/raw/main/Alice-AI-Android-0.53.0.apk)

Open the downloaded APK on your phone or tablet to install it. Models are downloaded separately inside Alice AI.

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
