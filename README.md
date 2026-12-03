# Darius Șerban

I am a product engineer and 2026 Computer Science graduate in Ploiești, Romania. I build and run client web apps, mobile apps, and low-latency desktop tools.

My portfolio is [plainsite.dev](https://plainsite.dev/en/) and my email is serbdari98@gmail.com.

<p align="center">
  <a href="https://plainsite.dev/en/projects/field-sales-ordering-app/"><img width="80%" src="assets/ordering-app.webp" alt="Office approval screen of the field sales ordering app shown with demo data" /></a>
  <br /><b>Ordering app for a field sales team</b><br /><sub>Client work, shown with demo data</sub>
</p>

## How I work

I define the problem, design, architecture, and acceptance criteria. AI coding agents write the code on separate branches, and models from other providers review the changes before merge. I approve every deploy and verify the result on the live product with measured evidence.

## Selected work

### Client work

Client repositories are private.

- **Bilingual B2B product catalogue website.** I built and host a Romanian and English product catalogue for a construction-fixings distributor, with a quote flow to WhatsApp and email.
- **[Ordering app for a field sales team](https://plainsite.dev/en/projects/field-sales-ordering-app/).** Sales agents place orders on their phones and the office approves them for XML export. The app syncs read-only from the accounting database and blocks all writes with an SQL guard.
- **Platform for youth sports clubs.** I co-build a web, Android, and iOS system for clubs, coaches, and parents.

### Open source

- **[dualspeakers](https://github.com/Fushi500/dualspeakers).** Plays the same audio on two Windows outputs with a -0.021 ms median offset measured at the listening position with a microphone.
  <br /><sub>WASAPI exclusive mode, per-output drift control, 241 tests</sub>
- **[nutrition-label-llm](https://github.com/Fushi500/nutrition-label-llm).** LoRA fine-tune of Qwen2.5-14B that turns noisy OCR text from EU nutrition labels into normalized per-100g JSON.
  <br /><sub>4-bit QLoRA, 50,000 synthetic EU label examples, single RTX 5090</sub>
