# Darius Șerban

I am a product engineer and 2026 Computer Science graduate in Ploiești, Romania. I build and run client web apps, mobile apps, and low-latency desktop tools.

My portfolio is [plainsite.dev](https://plainsite.dev/en/) and my email is serbdari98@gmail.com.

<table width="100%">
  <tr>
    <td align="center" width="50%">
      <a href="https://dayrodistribution.com"><img width="100%" src="assets/dayro-website.webp" alt="Home page of the Dayro Distribution bilingual product catalogue" /></a>
      <br /><b>Dayro Distribution website</b><br /><sub>Client work, live</sub>
    </td>
    <td align="center" width="50%">
      <a href="https://plainsite.dev/en/projects/field-sales-ordering-app/"><img width="100%" src="assets/ordering-app.webp" alt="Office approval screen of the field sales ordering app shown with demo data" /></a>
      <br /><b>Ordering app for a field sales team</b><br /><sub>Client work, shown with demo data</sub>
    </td>
  </tr>
</table>

## How I work

I define the problem, design, architecture, and acceptance criteria. AI coding agents write the code on separate branches, and models from other providers review the changes before merge. I approve every deploy and verify the result on the live product with measured evidence.

## Selected work

### Client work

Client repositories are private.

- **[Dayro Distribution website](https://dayrodistribution.com).** I built and host this bilingual catalogue of 277 products across 1,680 variants for a Romanian distributor of construction fixings.
  <br /><sub>Bilingual RO/EN, quote flow to WhatsApp and email, 32 unit tests and Playwright checks</sub>
- **[Ordering app for a field sales team](https://plainsite.dev/en/projects/field-sales-ordering-app/).** Sales agents place orders on their phones and the office approves them for XML export. The app syncs read-only from the accounting database and blocks all writes to it.
  <br /><sub>Daily 06:00 read-only sync with SQL write guard, 73 automated tests</sub>
- **Platform for youth sports clubs.** Two of us build one system for clubs, coaches, and parents across web, Android, and iOS.

### Open source

- **[dualspeakers](https://github.com/Fushi500/dualspeakers).** Plays the same audio on two Windows outputs with a -0.021 ms median offset measured at the listening position with a microphone.
  <br /><sub>WASAPI exclusive mode, per-output drift control, 241 tests</sub>
- **[nutrition-label-llm](https://github.com/Fushi500/nutrition-label-llm).** LoRA fine-tune of Qwen2.5-14B that turns noisy OCR text from EU nutrition labels into normalized per-100g JSON.
  <br /><sub>4-bit QLoRA, 50,000 synthetic EU label examples, single RTX 5090</sub>
