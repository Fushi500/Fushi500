# Darius Șerban

I am a product engineer and 2026 Computer Science graduate in Ploiești, Romania. I build and run client web apps, mobile apps, and low-latency desktop tools.

My portfolio is [plainsite.dev](https://plainsite.dev/en/) and my email is serbdari98@gmail.com.

## Open source

### [dualspeakers](https://github.com/Fushi500/dualspeakers)

Plays one Windows audio stream across an analog speaker and a USB soundbar with a -0.021 ms median offset measured by microphone at the listening position, inside a 0.3 ms target. Calibration uncovered a fixed 9.600 ms DSP delay inside the soundbar that WASAPI cannot see. Switching to WASAPI exclusive mode cut the output buffer from 22 ms to 3 ms and exposed capture-to-render clock drift. Each output corrects that drift with its own lock-free ring buffer, variable-ratio resampler, and PI control loop.

<sub>1,056 to 144 frames per output buffer, 241 tests, zero audio-thread allocations</sub>

### [nutrition-label-llm](https://github.com/Fushi500/nutrition-label-llm)

4-bit QLoRA fine-tune of Qwen2.5-14B-Instruct that turns noisy, multilingual OCR text from EU nutrition labels into a fixed per-100g JSON schema. It repairs garbled OCR characters, drops per-portion columns, normalizes comma and point decimals across European languages, and converts salt to sodium. Trained on 50,000 synthetic examples built from Open Food Facts on a single RTX 5090.

<sub>Unsloth and TRL, 40,000 train, 5,000 validation, and 5,000 test examples</sub>

## How I work

I define the problem, design, architecture, and acceptance criteria. AI coding agents write the code on separate branches, and models from other providers review the changes before merge. I approve every deploy and verify the result on the live product with measured evidence.

## Client work

Client repositories are private.

- **Bilingual B2B product catalogue website.** I built and host a Romanian and English product catalogue for a construction-fixings distributor, with a quote flow to WhatsApp and email.
- **[Ordering app for a field sales team](https://plainsite.dev/en/projects/field-sales-ordering-app/).** Sales agents place orders on their phones and the office approves them for XML export. The app syncs read-only from the accounting database and blocks all writes with an SQL guard.
- **Platform for youth sports clubs.** I co-build a web, Android, and iOS system for clubs, coaches, and parents.
