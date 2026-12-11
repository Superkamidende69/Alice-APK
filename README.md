# Alice AI for Android

[Download Alice AI 0.50.0 for ARM64 Android](https://github.com/Superkamidende69/Alice-APK/raw/main/Alice-AI-Android-0.50.0.apk)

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
