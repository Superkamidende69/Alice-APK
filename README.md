# Alice AI for Android

[Download Alice AI 0.127.1 for ARM64 Android](https://github.com/Superkamidende69/Alice-APK/raw/refs/heads/main/Alice-AI-Android-0.127.1.apk)

Open the downloaded APK on your phone or tablet to install it. Models are downloaded separately inside Alice AI.

## Alice AI 0.127.1 — Quicker speech for Bella

Bella speaks at a quicker pace in replies and previews. The sample went from 6.5 seconds to 5.6 seconds in a desktop synthesis check. Adjust her pace under **Settings → Voice → Playback speed**.

This signed APK supports ARM64 devices running Android 8.0 or later. Version code 166. Android performance remains unmeasured.

[Source commit](https://github.com/Superkamidende69/Alice-apk-source/commit/129a249ab940f202995482ac5f069dc36f4992c3) · [SHA-256 checksum](Alice-AI-Android-0.127.1.apk.sha256)

## Alice AI 0.127.0 — Bella offline voice

Open **Settings → Voice → Voice downloads** and choose **Bella · Kitten · US English**. The Kitten Nano INT8 voice pack is about 55 MB. Tap **Preview voice** to hear Bella after the download.

This signed APK supports ARM64 devices running Android 8.0 or later. Version code 165. The voice pack import was verified, and Bella and Amy both produced speech in Linux tests. Bella ran slower than real time in the Linux check. Android latency and memory use are pending device testing.

[Source commit](https://github.com/Superkamidende69/Alice-apk-source/commit/59fc1aaaa71e87912d67afe332803624074fab42)

## Alice AI 0.126.0 — Black, gray and white redesign

- Home puts chat and Live Voice at the center, with model selection beside the prompt.
- Tools uses a grid, and tablets have a slimmer navigation rail.
- The interface uses black, gray and white, including voice artwork, icons, dialogs and selection states.

This signed APK supports ARM64 devices running Android 8.0 or later. Version code 164. All 19 targeted tests passed, including grayscale checks on rendered screens. Physical-device testing is pending.

[Source commit](https://github.com/Superkamidende69/Alice-apk-source/commit/0daa8b86217549aaa76970d54753192494059332)

## Alice AI 0.125.0 — Phone and tablet redesign

- Start a chat or Live Voice from Home. Shortcuts put search, media, projects and tasks alongside the active model and device resources.
- Find settings by keyword. Browse installed models in two columns on wider tablets.
- Updated chat, voice controls, navigation and shared screens use a black background with teal accents.

This signed APK supports ARM64 devices running Android 8.0 or later. Version code 163. All 17 targeted layout and navigation tests passed. Four older test files were excluded due to compilation errors. Physical-device testing is pending.

[Source commit](https://github.com/Superkamidende69/Alice-apk-source/commit/76d1a6f2dac4b770031e4814d5bb05a8b8b3795e)

## Alice AI 0.124.0 — Live Voice timing and natural tool replies

- Live Voice can start at an earlier clause break. Piper can prepare one upcoming phrase while the current one plays. Holding and resuming replays the interrupted phrase and continues in order.
- Ask for the time in New York, then say “What about London?” to get a fresh reading. After a calculation, “How did you get that?” shows the calculator’s steps. Sensor replies describe what the device can measure.

This signed APK supports ARM64 devices running Android 8.0 or later. Version code 162. Five voice timing tests and twelve calculator and clock checks passed. On-device voice latency has yet to be measured.

[Source commit](https://github.com/Superkamidende69/Alice-apk-source/commit/4a9597244f7bdd39e05b95941264a9da9fa3ebd0)

## Alice AI 0.122.0 — Math benchmark with chat tools

On a model card, open **Run on-device test → Choose subject → Chat with tools · Math**. Alice runs six math questions as fresh chat turns using its local calculator and the selected model’s chat reply settings. The report shows which path answered each question and counts calculator and model results separately. The test uses a fixed model and leaves the model ratings used for automatic routing intact.

This signed APK supports ARM64 devices running Android 8.0 or later. Version code 160. The build and signing certificate were verified. On-device benchmark results remain untested.

[Source commit](https://github.com/Superkamidende69/Alice-apk-source/commit/192de224bc44fa2a417424b6e9c5f8e91ea4a48a)

## Alice AI 0.121.0 — Model-generated identity answers

In chat and Live Voice, the selected model answers identity questions in its own words using the name and creator saved in **Settings → Assistant → Identity**. With no model selected, Alice answers from the saved profile.

This signed APK supports ARM64 devices running Android 8.0 or later. Version code 159. The build and signing certificate were verified. On-device replies remain unverified.

[Source commit](https://github.com/Superkamidende69/Alice-apk-source/commit/0c82c45448d1075dd736dbe82473ce115e2409c0)

## Alice AI 0.120.0 — Hugging Face access checks

Alice checks the exact file before starting a gated model download from the catalog, including **Gemma 3 1B · LiteRT-LM**. If Hugging Face denies the saved token access, Alice shows the access error and offers to open the model page or replace the token. Accept the publisher’s terms and use a read token from the same account.

This signed APK supports ARM64 devices running Android 8.0 or later. Version code 158. The build and signing certificate were verified.

[Source commit](https://github.com/Superkamidende69/Alice-apk-source/commit/4fa36ce027fe67954a58b3991841ba2b76a50361)

## Alice AI 0.119.0 — Hugging Face links in Browse

**Open on Hugging Face** is now available before download on featured models, repository search results, and model variants in **Models → Browse**. Image model download dialogs also link to the publisher’s page.

This signed APK supports ARM64 devices running Android 8.0 or later. Version code 157. The build and signing certificate were verified.

[Source commit](https://github.com/Superkamidende69/Alice-apk-source/commit/cef48aef10c7734875acccfdf179e388b5f22ce7)

## Alice AI 0.118.0 — Hugging Face links on model cards

Open a chat or image model card and choose **Open on Hugging Face** to visit the publisher’s model page. New Hugging Face downloads save the link automatically. Use **Add Hugging Face link** for an older model whose source is unavailable.

This signed APK supports ARM64 devices running Android 8.0 or later. Version code 156. The build and signing certificate were verified.

[Source commit](https://github.com/Superkamidende69/Alice-apk-source/commit/8207a8e9862672ee7d8be65829cbfe9f3d1e1978)

## Alice AI 0.117.0 — Offline LiteRT-LM image and audio input

Compatible LiteRT-LM models can answer questions about photos, camera captures, and short WAV clips using built-in encoders. In **Models → Browse → Featured models**, download **Gemma 4 E2B · LiteRT-LM image and audio** (about 2.6 GB). Select it in **Tools → Camera & media**, then open **Media compatibility** to check that the model loads.

This signed APK supports ARM64 devices running Android 8.0 or later. Version code 155. The build and packaged runtime were verified. On-device image and audio inference remain unverified.

[Source commit](https://github.com/Superkamidende69/Alice-apk-source/commit/f3beaa9e5e26f82af331858474beb03672988ef9)

## Alice AI 0.116.0 — Offline LiteRT-LM chat and expanded model search

- Run compatible LiteRT-LM text models offline on the CPU with streamed replies. In **Models → Browse → Featured models**, choose **Gemma 3 1B · LiteRT-LM**. You can also import a `.litertlm` file or paste a direct file link.
- Browse Hugging Face by task and format. Image repositories can open in **Image models**, and text-to-speech results link to Alice’s supported offline voices, including Eva, Lisa, and Lada. Search results can include formats that require a different runtime.

This signed APK supports ARM64 devices running Android 8.0 or later. Version code 154. The build and packaged runtime were verified. On-device LiteRT-LM inference remains unverified.

[Source commit](https://github.com/Superkamidende69/Alice-apk-source/commit/84b518cdbcb1b33059002aa865e73f13d081d7bd)

## Alice AI 0.114.0 — LFM3 Uncensored ARA media pairing

Alice recognizes the NeosQ LFM3 Uncensored ARA Q4_K_M, Q8_0, and BF16 GGUF files and offers the matching projector from the same publisher. In **Ask about media → Projector & compatibility**, tap **Download matching projector**, then **Check capabilities**. The projector enables image and WAV input and the model's speech output when the device runtime reports those capabilities. It is about 950 MB and needs additional free RAM while loaded.

The signed APK supports ARM64 devices running Android 8.0 or later. Version code 152. The Android build succeeded; automated and physical-device multimodal tests were not run.

[Source commit](https://github.com/Superkamidende69/Alice-apk-source/commit/2c02d0e16397398e3a94d9c1fca3378d0c1c91eb)

## Alice AI 0.111.0 — Janus-Pro and the workflow builder

- In **Models → Browse**, open the Janus-Pro repository and download **Janus-Pro-1B.Q2_K.gguf** for local chat. For photo questions, select Janus-Pro and import **Janus-Pro-1B.mmproj-Q8_0.gguf** in **Camera & media → Projector & compatibility**. Image generation requires an export with separate generation weights. [Model files](https://huggingface.co/Websitedeveloper/Janus-Pro-1B-GGUF)
- Open **Tasks → New workflow** or type `/workflow` in chat to build and reorder steps. **Duplicate workflow** creates a fresh editable plan.

The release build passed 42 of 43 targeted Android tests. One model-card display assertion failed. The Janus template check passed against the Q2_K file header, and physical-device inference is still unverified. The APK supports ARM64 devices running Android 8.0 or later and uses version code 149.

[Source commit](https://github.com/Superkamidende69/Alice-apk-source/commit/393a0edbe7d9b70d2ac3a6619021b526cbd1543c)

## Alice AI 0.109.0 — Workflow controls, recovery, and model routing

- Open **Tasks → Workflow controls** or **Settings → Assistant → Workflow controls** to choose an approval level, pause workflows, or review the local action history.
- Alice checks saved records after an interrupted workflow write. A matching note or checklist item is verified without writing it again. Conflicting records can be rechecked in Task progress.
- Run separate **Coding**, **Planning**, and **Tool execution** benchmarks from a model card. Automatic routing uses measured subject scores, prompt space, RAM, and speed. Earlier compatible benchmark scores carry over.

All 76 targeted automated tests passed. The APK uses the existing debug signing key and supports ARM64 devices running Android 8.0 or later. Version code 147. Physical-device testing is pending.

[Source commit](https://github.com/Superkamidende69/Alice-apk-source/commit/300fc1ea2aedc99d66d4964975fc0c33d2e5c3ae)

## Alice AI 0.106.0 — Tasks, schedules, and project context

- Create and manage persistent tasks from chat. Review progress, approve steps, retry failures, or cancel tasks from the task panel.
- Schedule local workflows with Android alarms and reminder events.
- Bring linked notes and relevant unfinished tasks into chat context. See which sources Alice used.

All 26 targeted automated tests for this build passed. The APK uses the existing debug signing key and supports ARM64 devices running Android 8.0 or later. Version code 144.

[Source commit](https://github.com/Superkamidende69/Alice-apk-source/commit/66ef1b9cff50519bf73a01dc33a886be2405e5f1)

## Alice AI 0.103.5 — Compact model cards

Model cards show benchmark scores and average token speed. Open **View benchmark report** for full results or **Model details and setup** for technical information and controls.

This build also gives credit for completed equations and correctly selected summaries followed by explanations. New benchmark reports retain up to 1,000 characters per answer. Rerun older results marked **Saved response clipped** to capture the full answer.

The model card UI check and eight benchmark grading tests passed. The debug-signed APK supports ARM64 devices running Android 8.0 or later and uses version code 141.

[Source commit](https://github.com/Superkamidende69/Alice-apk-source/commit/dfbcf3818eeff48034faabefedb54c68e7859741)

## Alice AI 0.99.0 — Lock identity

Go to **Settings → Assistant → Identity** to review the saved assistant name and creator. Turn off **Lock identity** to edit those fields, then turn it back on before saving. Personality settings and model switches leave the saved profile intact.

Direct identity questions use the saved profile in Chat and Live Voice. Model questions report the selected model or the last recorded model used in the conversation.

The signed APK supports ARM64 devices running Android 8.0 or later. All 81 targeted automated tests passed.

The previous APK has been replaced by 0.100.0 in this repository.

## Alice AI 0.98.0 — Spoken corrections in Live Voice

Say “Remind me to call Sam Friday at 6 PM, actually Saturday at seven thirty PM.” The review shows Saturday at 7:30 PM. Spoken corrections work offline in English for reminders, calendar drafts, and timers. Review the revised values before confirming.

This release also brings Live Voice into chat, with voice timing, **Hold reply**, and **Resume reply**. Tap the voice icon in the composer, then **Start listening**.

The signed APK supports ARM64 devices running Android 8.0 or later. All 59 targeted automated tests passed.

73,522,218 bytes · Version code 131

## Alice AI 0.95.1 — Live token speeds

Chat shows live and average tokens per second above the composer during model generation. Live Voice shows both in the transcript header. The counters also work with the reply activity rows hidden. The final average is available after each completed reply.

Use **Settings → Chat & display → Show token output speed** to control the meters. The signed APK supports ARM64 devices running Android 8.0 or later.

All 67 targeted automated tests passed.

72,879,886 bytes · Version code 128

## Alice AI 0.95.0 — Reply activity in Chat and Live Voice

Chat and Live Voice show an animated indicator with the current stage and elapsed time. The activity stays above the completed reply. Tap it to expand timings and any draft the local model provided, or tap again to collapse it. Voice reads the final answer.

To hide the activity rows, turn off **Show reply activity in chat and Live Voice** in **Settings → Chat & display**.

The signed APK supports ARM64 devices running Android 8.0 or later. All 65 targeted automated tests passed, including reply activity, draft separation, and voice playback.

73,498,099 bytes · Version code 127

## Alice AI 0.94.0 — Project documents in chat

Use **+ → Attach document collection** to link a collection to a chat. Alice searches that collection offline for answers and follow-ups. Tap a citation to open its passage and PDF page. Change the collection under **Chat options → Project documents**.

This APK also includes **Balanced, Battery Saver, and Performance** profiles and the **Worked for** timing breakdown from 0.93.0. Find the profiles under **Settings → Chat & display**.

The signed APK supports ARM64 devices running Android 8.0 or later. All 46 targeted tests passed, including scoped document search and citation lookup.

72,879,886 bytes · Version code 126

## Alice AI 0.92.0 — Agent progress and recovery

**Tools → Agents** shows the current tool and decisions used. If a task stops before a tool result is saved, the trace marks the attempt as unconfirmed. Resume keeps the saved observations and permissions and blocks an identical retry of that attempt.

This update includes the preceding improvements:

- **Offline document collections** let you focus document search and cited answers on one project. Existing documents appear under Unfiled.
- **Follow-up context** can return to the previous topic or numbered choice after a quick clock or calculator check.
- **Model routing** considers whether a voice model is already loaded and estimates space for the message and reply instructions.

The signed APK supports ARM64 Android devices running Android 8.0 or later. All 64 targeted tests passed for this build. Background agent interruptions still need physical-device testing.

72,879,886 bytes · Version code 124

## Alice AI 0.88.0 — Interrupt Live Voice by speaking

Open **Voice settings** and turn on **Interrupt by speaking**. With Android 13 or newer, an installed offline speech recognizer, and a supported headset, speak during a reply to pause playback and start a follow-up. Alice filters recognized speech that matches its reply. **Interrupt & talk** is available for speakers, Omni audio, and unsupported audio routes.

The signed ARM64 APK supports Android 8.0 or newer. All 25 targeted simulated Android tests passed. Headset behavior and interruption latency still need physical-device verification.

72,863,502 bytes · Version code 120

## Alice AI 0.87.2 — Smoother Live Voice timing

With **Start speaking early** enabled, the first phrase can still play as soon as it is ready. Alice groups waiting sentences into one utterance to preserve natural punctuation pauses. With a Piper voice pack, the next audio clip is prepared while the current clip plays.

The signed APK supports ARM64 devices on Android 8.0 or newer. All 41 targeted tests passed on simulated Android. Actual pause lengths still need testing on a physical device.

72,863,502 bytes · Version code 119

## Alice AI 0.87.1 — Live Voice with downloaded chat models

Select an installed chat model and open **Live Voice**. With a standard chat model, Alice uses Android’s offline speech recognition, sends the transcript to the chat model, and reads the reply with your selected voice. Omni audio settings apply only when the matching model is selected and its add-on is installed.

The signed APK supports ARM64 devices on Android 8.0 or newer. Standard Live Voice requires Android 12 or newer and an installed offline recognizer. All 56 targeted tests passed on simulated Android.

72,863,502 bytes · Version code 118

## Alice AI 0.87.0 — Faster, cleaner Live Voice

Alice warms up the offline speech engine when you open Live Voice. With **Start speaking early** enabled, it can start at a natural pause while the rest of the reply is still generating. Playback reads link names and skips raw URLs, Markdown markers, and fenced code. The full reply is available in the transcript.

The signed APK supports ARM64 devices on Android 8.0 or newer. All 51 targeted tests passed on simulated Android. The change in latency has yet to be measured on a physical device.

72,863,502 bytes · Version code 117

## Alice AI 0.86.1 — Context benchmarks and model comparisons

Open an installed GGUF model and tap **Test context sizes**. Alice runs a fixed short prompt at supported sizes up to 4,096 tokens and reports load time, time to first visible text, output rate, and sampled RAM. Chat settings stay in place until you tap **Use** on a result. Applying a result saves the context size and its benchmark. The short prompt does not measure performance with a full context window.

Open **Models → Library → Compare models** for side-by-side results from two installed models. Prioritize first-text speed, output rate, or lower sampled RAM, then apply the recommendation if it suits your needs.

The signed APK supports ARM64 devices on Android 8.0 or newer. All 41 targeted tests passed on simulated Android.

72,863,502 bytes · Version code 116

## Alice AI 0.85.1 — Model dropdown in chat

Tap the model name in the message box to switch between installed models. The current model is marked in the dropdown, and your conversation and unsent draft stay in place. On compact screens, tap the chat title to open the same picker. Choose **Open model library** when you want to browse or manage models.

The signed APK supports ARM64 devices on Android 8.0 or newer. All 32 targeted tests passed on simulated Android.

72,847,118 bytes · Version code 114

## Alice AI 0.85.0 — Model benchmarks and Android actions

Open an installed model and tap **Run on-device test**. The redesigned benchmark shows the current test stage, then groups load time, time to first visible text, output speed, and memory samples into a report you can copy. The fixed prompt makes new runs easier to compare. Older runs are labeled separately.


This build also includes the Android assistant shortcut to Live Voice, reviewed timer and reminder actions, and calendar drafts. Alice hands timers to Clock and opens calendar drafts for you to save in Calendar.

The signed APK supports ARM64 devices on Android 8.0 or newer. All 27 targeted benchmark and routing tests passed on simulated Android. Speed and memory readings depend on your device and model.

72,845,386 bytes · Version code 113

## Alice AI 0.83.0 — Focus for Live Voice

Focus gives Live Voice a blue ring that responds to microphone input. The screen shows whether the mic is on or paused, and the transcript stays visible above the voice controls. On tablets, the transcript sits beside the ring.


The signed APK supports ARM64 devices on Android 8.0 or newer. All 18 targeted tests passed on simulated Android. Lint reported zero errors and 102 existing warnings.

72,827,887 bytes · Version code 109

## Alice AI 0.82.0 — Assistant identity

Open **Settings → Assistant → Identity** to edit the assistant name and creator credit. The fields start with Alice and Kami from Darkstorm Servers. Tap **Save** to enable the profile.

- Ask “Tell me about yourself” or “Who made you?” in chat or Live Voice. Alice answers straight from the saved profile, even with no chat model selected.
- Ask “Which model are you running?” to see the selected model. When automatic routing is on, Alice identifies the selected fallback.
- Custom instructions default to identity questions. Select **As reply preferences** for general preferences such as metric units. Tone, length, and format follow the current request when it specifies them.
- Live Voice includes a mic-level waveform, a visible mic status, and a transcript that appears beside the waveform on tablets.

The signed APK supports ARM64 devices on Android 8.0 or newer. All 20 targeted tests passed on simulated Android. Lint reported zero errors and 102 existing warnings.

72,827,887 bytes · Version code 108

## Alice AI 0.80.2 — Chat reply reliability

Install this ARM64 build on Android 8.0 or newer. It uses the same package ID and signing certificate as 0.80.0.

- Alice holds back common grading comments and retries once with a fresh prompt. If the retry also fails, the question stays available for **Retry**.
- Stopping answer review keeps the completed first draft. Review decisions such as “Final answer: KEEP” stay private.
- Alice skips detected grading comments when preparing follow-up context. Simple greetings use a single model pass.

All 604 automated tests passed. Android lint reported zero errors and 102 existing warnings. The tests used simulated model output. The reply filter uses wording patterns and may miss unusual phrasing.

72,827,883 bytes · Version code 105

## Alice AI 0.80.0 — Chat workspace for phones and tablets

Install over 0.79.1 on ARM64 Android 8.0 or later. The app keeps the same debug signing certificate and requested permissions. Your existing chats, models and memory stay on the device.

- **Switch chats.** Tap the sidebar button to search by title or message on a phone. On a tablet, collapse the sidebar to make more room. Alice keeps temporary drafts for up to 16 existing conversations while you switch between them.
- **Write a prompt.** Tap the composer for model and thinking controls. On narrow screens, use the plus menu for thinking settings. Long-press a previous question and choose **Edit in composer** to revise it as a new message.
- **Open a tool.** Type `/` to see shortcuts such as `/model`, `/effort`, `/memory` and `/web`. Web search requires a submitted query.
- **Read replies.** Use **Copy code** to copy a code block by itself. Code is displayed locally and never executed. Tap **Worked for** to see generation details, or use the down arrow to return to the latest reply.

All 588 automated tests passed, including eight new chat workspace tests. Android lint reported 0 errors and 102 warnings. Testing used simulated Android devices and model generation. Physical device testing remains outstanding.

73,383,072 bytes · Version code 103

## Alice AI 0.79.1 — Repeated answers in chat

Install this update over 0.78.0 or 0.79.0 on ARM64 Android 8.0 or newer. It keeps the same app ID, debug signing certificate and requested permissions.

- Alice now separates the latest request from earlier messages. While a reply matches a recent answer, Alice holds the matching text back from the chat and voice stream.
- If Alice detects a copy in response to a different question, it retries once without the full transcript or recalled memories. It keeps the current instructions and can keep a follow-up topic or selected option. Tap the context details to see when a retry happened.
- If the model repeats the answer again, Alice stops and keeps your question available for **Retry**. You can still ask Alice to repeat a reply. Similar questions with identical answers can trigger a retry, and some paraphrases may slip through.

This build also includes the 0.79.0 interface refresh. Home brings together voice, search, media, projects and device resources. Tap the chat composer for extra controls or a speed or context measurement for details. Tablets get side navigation and two-column layouts.

All 580 automated tests passed, including eight new tests for repeated answers. Android lint reported 0 errors and 105 warnings. Testing used simulated generation. Physical device testing with downloaded models remains outstanding.

73,355,197 bytes · Version code 102

## Alice AI 0.78.0 — On-device memory learning

Install this update over 0.77.0 on ARM64 Android 8.0 or later. It uses the same debug signing certificate and requests the same permissions.

- Open **Settings → Memory & context → Learning Center** and turn on **Learn from my memory ratings**. Learning is off by default. Saved memory recall must also be enabled.
- Tap **Memory context** under a reply and choose **Rate memory**. **Helpful** raises that memory’s priority for similar questions. **Irrelevant** excludes it from saved-memory recall for the same question and lowers its priority for related questions. Recent chat messages can still mention the fact.
- Use **Correct memory** to edit a fact or type “Correction: I live in Denver” and review before saving. Ratings alone never rewrite facts.
- Alice can ask about one memory when its relevance is uncertain. Use the Learning Center to turn off these questions, undo ratings, pause learning or reset all ratings.

A small classifier learns from up to 120 recent ratings on this device. It adjusts saved-memory selection across local models and leaves downloaded model weights unchanged. By default each chat learns separately. Enable **Recall past chats** to share feedback within the same memory space.

All 567 automated tests passed, including a simulated chat that checked how feedback changed the next prompt. Android lint reported 0 errors and 107 warnings. Physical device testing remains outstanding.

72,803,767 bytes · Version code 100

## Alice AI 0.77.0 — Projects and checklists

Install this ARM64 update over 0.75.0 or 0.76.0 on Android 8.0 or later. It uses the same debug signing certificate and requested permissions.

- Open **Projects** from Home or Chats. Tap **New** to start a project with a name and first step. Existing chat checklists appear in their memory space.
- Search titles and steps, pin projects, and switch between **Open** and **Finished**. Tap a card to resume the original conversation and review the checklist. Paused chats and archived spaces stay hidden.
- This build includes the 0.76.0 checklist upgrade. Try “Add step: test offline voice”, “Show steps”, “Prioritize step 2”, “Finish step 2” or “Reopen step 2”. Each chat can track 12 open steps and the last 12 completed steps.
- Project management runs offline without a language model. To copy open steps into the separate Tasks organizer, tap **Review copies for Tasks** and choose **Save tasks**.

All 555 automated tests passed. Android lint reported 0 errors and 107 warnings. The tests included simulated phone and tablet layouts. Physical device testing remains outstanding.

73,315,510 bytes · Version code 99

## Alice AI 0.75.0 — project summaries and conversation continuity

Install this update over 0.73.0 or 0.74.0 on ARM64 Android 8.0 or later. It uses the same debug signing certificate and permissions.

- Open **Chat options → Project summary** to review your working brief, goals, decisions, constraints and open questions. Try “Where did we leave off?” or “What did we decide?” These English commands work offline without loading a model.
- Send “Next step: test offline voice” to record a task in this chat. Ask “What's my next step?” to review it. Say “Next step done” to clear the active step. History and reviewed briefs remain unchanged. Recording a step does not execute it or set a reminder.
- Choose **Continue in new chat** to review and edit a short brief before starting a new thread. The original conversation stays intact. Your usual history and saved memory settings still apply.
- This update includes the 0.74.0 follow-up improvements. Alice can look back up to eight exchanges for short follow-ups and identify a choice like “the second one” in a clear numbered list. Adjust **Follow-up context** under **Chat options → Memory for this chat**.

The summary relies on explicit statements and can miss informal wording. Paused recall, paused short-term memory and archived spaces disable project summaries.

All 537 automated tests passed. Android lint reported 0 errors and 107 warnings. Testing used Robolectric and simulated generation. Physical device testing remains outstanding.

73,282,669 bytes · Version code 97

## Alice AI 0.73.0 — automatic model routing

Install this signed update over Alice on an ARM64 phone or tablet running Android 8.0 or later. Manual selection remains the default.

1. In **Models → Library**, select your everyday model. Open each model you want Alice to switch to and choose **Run on-device test**.
2. Open **Models → Library → Model routing** and turn on **Automatic routing**. You can also find it under **Settings → Assistant**.
3. Set preferences for everyday chat, coding, writing, research and voice, or leave them on Automatic. **Preview a request** shows a suggested model without sending a message or loading weights.
4. Tap **Auto** under a routed reply to see which model Alice used and why.

Alice checks the current RAM estimate and successful local tests before switching models. Voice favors the shortest measured time to first text. Research, documents and long inputs favor larger context windows. Coding uses model name hints. You can override these choices per task. If a model fails to load, Alice can try your default before generation begins. Routing runs locally and never downloads a model or starts a search.

### Other changes since 0.69.0

- **Model setup and diagnostics** show format issues, estimated context cache sizes, load time, first visible text, and a sample of test process RAM. Changing a model’s context, format or per-model response mode requires another successful test for automatic selection.
- **Missing chat templates** can be resolved automatically for matching Llama 3 tokenizers. For other models, open **Chat format** to select the publisher’s recommended format. The model file stays unchanged.
- **Mini-Qwen4 MoE 160M** is available in the catalog using the publisher’s Q8 GGUF export.

All 520 automated tests passed, including 12 routing tests. Android lint reported 0 errors and 107 warnings. The APK passed signing, ZIP integrity and 16 KiB alignment checks. The certificate and Android permissions match 0.72.0. The routing tests used simulated model results. Speed, memory use and answer quality vary by model and device.

Version **0.73.0** · Android version code **95** · **73,255,700 bytes**


`bbb1235142dbf5b1a9b54358351c40a5e2ffa768603af915f7d5075e03630e42`

## Alice AI 0.69.0 — embedding, image-runtime and privacy fixes

Install over your existing Alice AI app. Models remain separate downloads. This APK retains the composer, Thinking controls, effort levels and performance updates from 0.68.0.

- Migrated semantic-memory embeddings to the current llama.cpp batch API. Five host JNI test inputs produced vectors exactly matching the previous bridge, including a repeated-input check.
- Fixed the upstream tiny-autoencoder initialization-order bug with a guarded, idempotent patch. The image sub-build now checks incremental dependencies so a patched header cannot leave an old library linked. Alice still disables the optional TAESD path; actual tiny-autoencoder inference was not tested.
- Removed the isolated, unused 54-class EST certificate-enrollment package from Bouncy Castle's PDF crypto artifact. The build rejects unexpected package contents or references from retained classes. PDF CMS/PKCS support remains, password- and certificate-encrypted PDF tests passed, and the upstream 1.87 MIT license is bundled. No trust-manager warning suppression was added.
- Added explicit Android backup rules excluding app data from automatic cloud backup and device transfer. Manual exports remain available. OEM enforcement needs physical-device checks.
- Removed an unused message-hint string.

**Validation:** all **487 automated tests passed**, with no failures, errors or skips. Android build and fresh online lint passed with **zero lint errors and 108 remaining warnings**, down from 111. The trust-manager, missing extraction-policy and unused-resource warnings are gone. Remaining notices include translation cleanup, storage API suggestions, dependency versions, target SDK, ARM64-only packaging and a programmatic view constructor. Other upstream native warnings from the previous audit remain; this is the first fix batch.

Original APK signing identity, ZIP integrity and 16-KiB alignment passed. APK inspection confirmed the license is included and EST classes are absent from DEX. Host embedding checks do not replace physical Android model, image, backup, voice or UI testing.

Version: **0.69.0**, Android version code **91**. APK: **78,603,638 bytes**.

APK SHA-256: `606d65e45dbe2b03f6b9511ec5e6c1a96376963d1f2427446430614f71bd8b76`

## Alice AI 0.68.0 — focused composer, thinking controls and performance updates

Install this APK over your existing Alice AI app. Models remain separate downloads.

- The message field and Send stay visible while secondary buttons hide until the composer is focused. Stop remains accessible during generation.
- Tap the sparkle button while editing, or use **Settings → Chat & display → Thinking & intelligence**, for the Thinking switch and **Low, Medium, High, Extra high** effort levels. **Model defaults** restores the previous model policy.
- Effort changes guidance and supported thinking budgets, rather than the model's underlying intelligence. Native thinking switching currently supports recognized Qwen3 templates. Other model formats receive guidance and may not obey Thinking Off. Existing context/output limits still apply.
- This APK includes the previously unpublished dependency updates, optional weekly runtime checks, Compact context, response timing, exact token-count cache and guarded GGUF prompt reuse from 0.65–0.67.

**Validation:** all **483 automated tests passed**, with zero failures, errors or skips. Android build and lint passed with **zero lint errors and 111 warnings**. Original signing identity, APK ZIP integrity and 16-KiB alignment passed. Phone idle/expanded composer renders were inspected. Physical Android keyboard, voice, model behavior and performance still need device testing; no tablet speedup is claimed.

Version: **0.68.0**, Android version code **90**. APK: **73,250,056 bytes**.

APK SHA-256: `8b700e79a56d7b44ae234ffb3946b35c9fb435404e4bd9ab28fff37aa4fdcd91`

### Composer and effort details

The idle composer keeps the message field and Send visible. Focus reveals attachment/tools, voice, chat options where space permits, and a sparkle control for Thinking & intelligence. Normal phone/tablet layouts expand vertically while editing; short landscapes retain a compact layout. Focus loss, hiding the keyboard through Alice, and hardware/IME Back collapse secondary controls. Send becomes Stop during a running reply and remains reachable. Actual Android keyboard/back-navigation behavior still needs device testing.

Tap the sparkle while editing, or open Settings > Chat & display > Thinking & intelligence. The dialog contains a Thinking switch and Low, Medium, High and Extra high effort. Apply saves preferences for future model loads; idle engines unload to apply the choice. Cancel leaves settings unchanged. Model defaults clears the composer overrides and restores each model's Response mode policy. Until the switch is changed it is labeled Model default; effort alone preserves that thinking policy.

For recognized Qwen3 ChatML thinking templates, an explicit Thinking On starts the thinking phase; Off requests the direct-answer prefix. Other architectures keep their existing native template policy and receive direct-answer/carefulness guidance through assistant instructions. Untagged thinking or model noncompliance cannot be reliably suppressed by a switch. Global composer thinking choices override per-model Response mode only where native switching is supported.

Effort budgets are Low 64, Medium 128, High 256, Extra high 512 thinking tokens where supported. The existing shared-context/output reserve can impose a smaller cap, so adjacent levels may behave similarly with short contexts. Effort also changes answer guidance for checking assumptions and alternatives. It does not change model weights, training capability, context allocation, CPU threads or automatically enable review passes. Higher effort may take longer. Thinking output remains separated from final text using existing supported markers.

Includes earlier dependency updates, optional update checks, exact token-count caching, Compact context, performance timing and guarded native prompt reuse. Physical Android voice, keyboard, layout and model-specific response quality remain device checks.

Validation: all 483 automated tests passed, zero failures/errors/skips. Android build and lint passed; lint findings: {'Warning': 111}. Original signing identity, ZIP integrity and 16 KiB alignment verified. Phone idle/expanded composer renders inspected. APK size: 73250056; SHA-256: 8b700e79a56d7b44ae234ffb3946b35c9fb435404e4bd9ab28fff37aa4fdcd91.

### Included dependency maintenance and update checks

- PDF cryptography modules bcprov, bcpkix and bcutil explicitly aligned at 1.87 (was PDFBox-transitive 1.72).
- AndroidX Core 1.15.0 (was 1.13.1), compatible with compileSdk 35. Later AndroidX and MediaPipe releases remain review candidates, not blind upgrades.
- Settings > About & privacy > Runtime & dependency updates: installed inventory, manual metadata checks, optional weekly checks on app launch, cached status, and Alice APK download repository.
- Tracks Alice APK, AndroidX, MediaPipe, PDFBox, jsoup, Bouncy Castle, Sherpa voice, llama.cpp, image runtime and image GGML.
- Weekly checks default off; GitHub and Maven see IP address, no chats/tokens/models sent. No code, weights or APKs auto-installed. No periodic background service.
- Stable numeric Maven versions only, bounded HTTPS responses, standard TLS checks, fixed hosts, no redirects, individual failure status, six-hour automatic retry cooldown, seven-day successful check interval, old report reset on APK version change.
- Exact runtime commits retained; changed upstream commits require a rebuilt and tested APK.
- Remaining Bouncy Castle EST trust-manager warning retained, not suppressed. Bytecode inspection confirmed its helper has a trust-all server method. Alice does not call EST, and app HTTP uses standard platform TLS. This is not a guarantee about all library paths.
- Physical-device networking, UI and voice/model performance need device testing.

Validation: build passed; all 460 tests passed (zero failures/errors/skips), including AES-256 encrypted PDF load and rejection of wrong passwords. Lint: {'Warning': 106}. Original signing certificate, ZIP integrity and 16 KiB alignment verified. All ten metadata endpoints responded HTTP 200 in a live host check. APK bytes: 73227032; SHA-256: 10758d09b231d958ceafa33558be9562b3262d681df50fa28d6d1da5056cb428.

### Included performance measurements and Compact context

Tap a completed reply's token-speed line to see model-ready, prompt-ready, first output and first final-answer text timing. These are monotonic milestones from request start, not additive phase durations. Model-ready includes worker queue delay; prompt-ready includes recall and counting. Final-answer availability is measured before UI/speech scheduling and excludes thinking. Voice timing is not measured. Existing saved statistics remain readable.

GGUF token counts use a bounded exact-result cache per engine (16 entries, at most 65,536 retained UTF-16 characters). The cache contains prompt text only in process memory and clears when the engine closes. Failed token counts are not cached. Models and tokenizers do not share entries. This avoids repeated tokenization during prompt construction and usage calculations; it does not reuse native KV state or skip model inference.

Settings > Memory & context > Context priority > Compact context caps AssistantPrompt inputs at 1,536 tokens or the existing smaller budget, with at most two recalled sources and up to 256 recall tokens. This is optional; Balanced remains the default. Smaller prompt allocation trades older history and recall for reduced prompt processing, not a smaller model context allocation. Saved memories are not deleted. Existing safety/grounding instructions remain subject to the same fit checks. Oversized input gives a prompt-budget limitation rather than being silently truncated.

Alice already retained the loaded model between normal messages; the new meter identifies whether it was reused. Native conversation KV reuse, hardware/thread autotuning, and new voice pipeline changes are not implemented in this release.

Includes 0.65.0 dependency maintenance and optional runtime update checks, plus earlier audit fixes. Physical-device latency, voice, model correctness and resource use still need device testing; no numeric speedup is claimed.

Validation: all 472 automated tests passed, zero failures/errors/skips. Android build and lint passed; lint findings: {'Warning': 106}. Original signing identity, ZIP integrity and 16 KiB alignment verified. APK size: 73229082; SHA-256: e109360cb8c03a7ae3c06f9ed05f43952ed899178d39543e8784628a7e8eaacd.

### Included native prompt reuse

Supported causal transformer text models can reuse an exact token prefix from the last completed prompt on the same loaded engine. Reuse requires at least 32 matching tokens, retained positions starting at zero, and successful sequence-tail removal. At least the last prompt token is decoded again to refresh logits. Generated answer tokens are not used as the prefix index. Cached token IDs live only with the engine; no new model, context allocation, or on-disk KV snapshot is created.

Recurrent and hybrid models, noncausal contexts, smaller new prompts, lost prefix positions, changed leading tokens, or rejected sequence removal use full processing. An interrupted or failed generation is not retained as a reusable prompt. Media/speech context resets and response-mode changes invalidate the index. Unloading the engine removes the state. No model compatibility is inferred from a filename.

Settings > Chat & display > Reuse GGUF prompt state enables/disables the feature (default enabled), taking effect on the next model load. Idle setting changes unload the current model. Other backends retain their existing behavior.

Tap a completed reply's token-speed details for prompt tokens reused / total across passes, and cumulative native prefill milliseconds. Prefill begins after native tokenization and includes cache maintenance and decoding. Output token counts exclude reused prompt tokens. Benefits depend on the actual common prefix; changes in memory, clocks or conversation formatting may reduce reuse to zero. A cache does not increase the model's context window or guarantee identical floating-point results for every model.

Host validation used publisher-checksummed bartowski/SmolLM2-135M-Instruct-GGUF, SmolLM2-135M-Instruct-Q4_K_M.gguf at revision 09816acd5d99df7be770d85ea30822623dab342c, 105454432 bytes, SHA-256 2e8040ceae7815abe0dcb3540b9995eaa1fa0d2ca9e797d0a635ae4433c68c2d. Through the production JNI implementation, repeated prompts reused 55 of 56 tokens and a changed follow-up reused 44. Cached/fresh output matched in the final checks for repeated, changed, smaller and unrelated prompts, response-mode reset, and disabling/re-enabling caching. Cancellation recovery also passed with zero prompt reuse after interruption. An earlier shorter-prompt divergence led to unconditional full processing for smaller new prompts. Logs retained; temporary test weights were removed after testing and are not in the APK.

Physical Android performance and model-specific output quality remain device checks. No tablet speedup percentage is claimed. Includes earlier dependency maintenance, update checks, token-count cache, Compact context, timing and audit fixes.

Validation: all 474 automated tests passed (zero failures/errors/skips). Android build and lint passed; lint findings: {'Warning': 107}. Original signing identity, ZIP integrity and 16 KiB alignment verified. APK size 81090251, SHA-256 e37f9ff4c4935f4642ffa4bed488dcff8dc5c1ae40411510959ca57a9f62a269.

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
