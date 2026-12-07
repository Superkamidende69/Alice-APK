# Alice AI for Android

[Download Alice AI 0.46.0 for ARM64 Android](https://github.com/Superkamidende69/Alice-APK/raw/main/Alice-AI-Android-0.46.0.apk)

Open the downloaded APK on your phone or tablet to install it. Models are downloaded separately inside Alice AI.

Version 0.43.0 adds automatic working memory, a review inbox for proposed long-term memories, and memory maintenance for conflicting facts and review reminders. All memory processing stays on the device.

Version 0.44.0 removes the fixed 384-token text-output ceiling, adds bounded automatic continuation for GGUF and KLM output limits, and provides Continue for the latest model answer. Answer review preserves the full draft when it cannot fit a complete review. All 130 automated tests passed; physical-device testing remains.

Version 0.46.0 includes a Stop button that keeps partial chat output, background chat generation with an ongoing notification and Stop action, and progress recovery. Allow notifications to use the background Stop control. Force-stopping the app ends generation.

Repetition safeguards now detect repeated sections, numbered list items and substantial answers recycled from recent turns. Replies stopped for repetition are omitted from future model context. Exceptions support explicit repetition requests, fenced code and Markdown tables. Automatic continuation is off by default. All 159 automated tests passed; physical-device testing remains. Paraphrased loops may still evade detection.
