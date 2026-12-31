# Jivan-grid-# ✚ JeevanGrid — Offline-First Clinical Triage & Epidemiological Surveillance

> **Built for HackTheCure (Youth Track)**  
> *Rural-first • Low-connectivity health support • Zero-setup AI workflow*

🌐 **Live Web App:** [Open JeevanGrid Live Demo](https://github.io) *(Enable GitHub Pages in Settings → Pages to activate)*

---

## 1. Project Summary

**JeevanGrid** is a single-file, offline-first clinical triage and regional epidemiological surveillance web application designed for families, patients, and community health workers in low-connectivity areas. It evaluates red-flag symptoms locally without internet access, cross-checks medications for safety warnings, generates scannable offline QR clinical passes for doctors, provides a **1-Click Google Gemini** prompt launcher without requiring an API key, and tracks anonymized symptom clusters by 6-digit postal code to surface local outbreak trends early.

---

## 2. The Problem We Identified

In rural and semi-urban communities, three everyday gaps delay timely medical care:

1. **Unreliable Internet Connectivity:** Cloud-only health apps fail when mobile data drops or signal strength is weak.
2. **Unsafe Self-Medication & Unstructured Clinic Visits:** Patients often take over-the-counter painkillers without knowing common contraindications (such as NSAID risks during suspected vector-borne fevers) and arrive at clinics without organized vitals or symptom timelines.
3. **Delayed Local Outbreak Visibility:** Individual clinic visits rarely show when multiple households in the same postal code begin reporting similar fever or respiratory clusters simultaneously.

---

## 3. Key Features (4 Integrated Modules)

### 🩺 Tab 1: Clinical Triage & Live Vitals
- **Anatomical Body-Zone Symptom Selector:** 18 visual symptom cards organized across 6 body zones (*All, Head & Eyes, Chest, Abdomen, Skin, Whole Body*) with optional browser voice-note input.
- **Optional Vitals & Medication Safety Check:** Supports temperature (°F), blood pressure, blood sugar (mg/dL), SpO₂ (%), weight (for clinical context only), and current medications to flag potential safety concerns.
- **Deterministic Offline Rule Engine:** Evaluates red-flag combinations locally in JavaScript and assigns **Low**, **Moderate**, or **Emergency** risk guidance aligned with WHO / IDSP primary care principles.

### 📋 Tab 2: Dual-Mode AI Care & Safety Protocol
- **Zero-Setup 1-Click Google Gemini Launcher:** In Online Web Mode, users do not need an API key—JeevanGrid compiles de-identified age group, duration, symptoms, and vitals into a structured clinical prompt, copies it to the clipboard, and opens Google Gemini in one click.
- **Optional Direct API Mode (`gemini-2.5-flash`):** Users who optionally configure their own key in Settings can run in-app requests, including prescription image text review.
- **Structured Safety Guidance:** Displays cautious first-aid steps, doctor consultation questions, and urgent emergency red-flag reminders.

### 🪪 Tab 3: Offline QR Clinical Pass & Emergency SOS
- **Scannable Offline QR Pass:** Generates a compact plain-text summary (Case ID, PIN area, age group, key symptoms, vitals, and risk level) directly on the device for quick clinic handoff.
- **One-Click Sharing & SOS:** Includes WhatsApp summary formatting, a printable clinical sheet, and quick-dial buttons for **108 Ambulance** and **104 Health Helpline**.

### 🌐 Tab 4: Regional Epidemiological Radar & Audio Alarms
- **Postal-Code Outbreak Surveillance (`localStorage`):** Tracks anonymized demo symptom counts by 6-digit PIN code (pre-loaded with demo areas `322201–322203`), triggers a local early-warning alert when cluster thresholds are met, and supports **CSV data export**.
- **Synthesized Web Audio Medication Alarm:** Generates audible hydration and medication reminders directly through the browser's built-in Web Audio API—with countdown timers, 10-second test mode, snooze controls, and zero external audio files.

---

## 4. Technical Architecture & Development Evolution

- **Single-File Portable Architecture:** Built entirely inside one self-contained `index.html` file using semantic HTML5, responsive CSS (Light & Dark modes), and vanilla JavaScript.
- **Iterative Commit History:**
  - `v0.1` — Core offline symptom selector and basic risk triage prototype.
  - `v0.5` — Added live vitals strip, medication safety checks, and structured Gemini prompt builder.
  - `v1.0 (Final)` — Integrated offline QR clinical pass, PIN-code outbreak surveillance radar with CSV export, synthesized Web Audio alarms, and mobile UI polish.

---

## 5. How to Run Locally

1. Download or clone this repository.
2. Open `index.html` in any modern mobile or desktop web browser (Chrome, Edge, Safari, Firefox).
3. No backend server, build step, or API key is required to test all offline features, QR generation, audio alarms, and the 1-Click Gemini launcher.

---

## 6. AI Transparency & Authorship Disclosure

- **Concept, Problem Framing & Clinical Workflow (Human-Designed):** The core vision of combining offline rural symptom triage, medication contraindication checks, QR clinic passes, PIN-code outbreak radar, and zero-API-key Gemini prompt launching was conceived, structured, and iteratively tested by the creator.
- **AI Development Assistance:** Generative AI tools were used as a coding assistant to accelerate HTML layout, Light/Dark CSS styling, and JavaScript DOM/Web Audio implementation based on the creator's exact feature specifications.

---

## 7. Medical Disclaimer

*JeevanGrid is an educational hackathon prototype built for HackTheCure. All epidemiological counts are simulated local demo records stored in browser `localStorage`. This application does not diagnose medical conditions, prescribe medication or fluid doses, or transmit alerts to public health authorities. Always consult a qualified healthcare professional or local emergency services for medical advice.*
