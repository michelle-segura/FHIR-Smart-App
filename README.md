# SMART Patient Implant Portal App

A patient-facing SMART on FHIR app that allows patients to view their demographics, recent health observations, and implanted medical devices. The app creates a realistic **Digital Medical Implant Card** (with a scannable QR code and a link to manufacturers website) and generates an encrypted **SMART Health Link (IPS Bundle)** to share with healthcare professionals.

- App: https://michelle-segura.github.io/FHIR-Smart-App/launch.html
- Repository: https://github.com/michelle-segura/FHIR-Smart-App

## Launch Instructions

1. **URL to open:** Open `https://michelle-segura.github.io/FHIR-Smart-App/launch.html` directly in your browser.
2. **Sandbox / launcher:** SMART Health IT R4 Sandbox (public test environment).
3. **Launch mode:** Patient **Standalone Launch** (Sandbox Launch type 3).
4. **Configuration values to enter:** None to enter manually. The public client configuration, R4 sandbox FHIR base URL, scopes, and redirect URI (`https://michelle-segura.github.io/FHIR-Smart-App/index.html`) are pre-configured in `launch.html`.
5. **Step to follow:**
   1. Open `https://michelle-segura.github.io/FHIR-Smart-App/launch.html`.
   2. On the SMART Health IT sandbox sign-in screen, select any synthetic test patient and approve the requested scopes.
   3. The sandbox redirects back to `https://michelle-segura.github.io/FHIR-Smart-App/index.html`. 
   4. Review **Patient information**, **Implanted devices (Digital Implant Card)**, and **Recent results**.
   5. If the selected sandbox patient has no implanted medical devices, click **Load synthetic demo implant** to load a sample Medtronic pacemaker record.
   6. Click **Simulated Implant Card** to open the digital implant card modal. Scan the card's QR code with a second device (e.g., a phone) to verify that it opens the standalone printable card view (`#card=...`), or click **Print card**.
   7. Under **Share your health summary**, click **Create QR code** to encrypt the Patient Summary (IPS Bundle) and generate a SMART Health Link QR code. Scan it or copy the link to view it in `viewer.tcpdev.org`.
6. **What a successful launch should show:**
   - The **Welcome / Sign in** panel is replaced by the loaded patient's **Name**, **Gender**, **Birth date**, and **Age**.
   - **Implanted devices** displays either verified medical implants from the sandbox or the clear empty-state message (*"No implanted devices were found. If you are expecting an implant card, ask your care team to verify your record."*), along with the **Load synthetic demo implant** button.
   - **Recent results** displays the latest recorded Height (in both ft/in and cm), Weight, Blood Pressure, HDL cholesterol, and LDL cholesterol.
   - **Share your health summary** generates a scannable QR code and copyable viewer link where summary of the patient's health record is displayed.

---

### Requirement 1: Working app and clear purpose
- **Purpose:** Empower patients with implanted medical devices to view key implant identification details, carry a digital Medical Implant ID Card, and share a concise Patient Summary with clinicians via a scannable QR code.
- **Intended user:** Patients who have implanted medical devices, as well as healthcare professionals who scan the shared QR codes during care or emergencies (such as prior to an MRI).
- **Changes from the starter app:**
  - Added FHIR `Device` and `Procedure` retrieval to build a **Digital Implant Card** section.
  - Added filtering (`filterMedicalImplants()`) to exclude non-medical consumer electronics (such as monitors, televisions, and webcams) that appear in some public sandbox records.
  - Added a **Load synthetic demo implant** button that populates a realistic fictional Medtronic pacemaker for demonstration purposes and resets any previously generated QR code so the patient's health summary stays in sync.
  - Built a realistic **Simulated Implant Card** modal styled as a physical wallet card, complete with **UDI** (Unique Device Identifier), color-coded **MRI Safety Status** badges, **Date implanted**, **Implanting physician**, **Body location**, a **Manufacturer Website** lookup button, and a QR code.
  - Implemented a feature that allows someone to scan an implant card's QR code and immediately view on another device.
  - Customized the **International Patient Summary (IPS)** so the **Medical Devices** section creates a **Device Name** and **Implant Type** table (or plain text `"No medical devices recorded."` when empty) rather than defaulting to extra viewer columns (`Subject`, `Timing`, `Source`, `Body site`) or broken narrative links.

### Requirement 2: FHIR data retrieval and use
- **Resources retrieved:**
  - `Patient`: Retrieved using `client.patient.read()` to obtain the patient's name, gender, birth date, and calculated age.
  - `Observation`: Queried using `Observation?patient={id}&code=...&_count=100` using LOINC codes for Height (`8302-2`), Weight (`29463-7`), Blood Pressure panel (`85354-9`) and components (`8480-6`, `8462-4`), HDL cholesterol (`2085-9`), and LDL cholesterol (`13457-7`).
  - `Device`: Queried using `Device?patient={id}&_count=50` and filtered to exclude non-medical consumer electronics.
  - `Procedure`: Queried using `Procedure?patient={id}&_count=50` to link implant procedure dates, body sites, and performing physicians back to each `Device` via `Procedure.focalDevice.manipulated.reference`.
- **How the returned data is used:**
  - Populates the on-screen patient profile, latest measurements table, and implant cards.
  - Builds a client-side FHIR `Bundle` (`type: "document"`) representing an International Patient Summary (IPS), since the SMART Health IT R4 sandbox does not implement `Patient/$summary`.
  - When a synthetic demo implant is loaded, the full device details are used for the on-screen card and printable wallet card, while only the **Device Name** and **Implant Type** (e.g., `Cardiac Pacemaker`) are included in the shared Patient Summary narrative table.

### Requirement 3: SMART workflow and settings
- **Authorization workflow:** Uses the **SMART on FHIR Standalone Launch** with OAuth 2.0 Authorization Code Flow and PKCE, supported by fhirclient.js v3.0.1.
  1. `launch.html` initiates authorization via `FHIR.oauth2.authorize()`.
  2. The patient selects a test record and grants scopes in the SMART Health IT R4 sandbox.
  3. The sandbox redirects back to `index.html` with an authorization code.
  4. `index.html` calls `FHIR.oauth2.ready()` to complete the authorization process and obtain an access token.
  5. The app uses the authorized SMART client to retrieve FHIR R4 Patient, Observation, Device, and Procedure resources.
- **Libraries used (CDN):**
  - `fhirclient@3.0.1` — Handles SMART on FHIR authorization, OAuth 2.0, and FHIR API requests.
  - `qrcodejs@1.0.0` — Generates QR codes for the Digital Implant Card and SMART Health Link.
  - `jose@4.15.5` — Provides client-side encryption for SMART Health Link data using AES-256-GCM (A256GCM).

### Requirement 4: Accurate and understandable information
- **Clear presentation:** Organizes data into scannable cards and tables with plain-language labels, color-coded MRI safety pills (`MR Safe`, `MR Conditional`, `MR Unsafe`, `Unverified`), and dual-unit height display (`ft/in` and `cm`).
- **Missing data handling:** Every field explicitly falls back to `"Not recorded"` when absent from FHIR. When no medical implants are found (either absent or after filtering out non-medical devices), the app displays: *"No implanted devices were found. If you are expecting an implant card, ask your care team to verify your record."*
- **Communicating limitations:** Both the on-screen wallet card modal and the SMART Health Link section include clear notices stating that the data is for **sandbox/demo use only**, that the simulated card must be verified against official manufacturer labeling, and that the shared link is hosted on a public third-party demo service.

### Requirement 5: Responsible development
- **Synthetic data only:** The app was developed and tested using the public SMART Health IT R4 sandbox and simulated implant information. No real patient information should be entered or used for demonstrations.
- **Secret protection:** The Patient Summary and Digital Implant Card use AES-256-GCM encryption. The app generates random encryption keys in the browser to encrypt the information before creating shareable QR codes. No static client secrets or API keys are included in the application code. However, the encryption key is included in the Implant Card QR code so another device can decrypt and display the card.
- **Limitations:**
  - The Implant Card QR code contains both the encrypted card information and its decryption key. Anyone with access to the complete QR code can decrypt the information. Therefore, this feature is intended for demonstration with synthetic data only.
  - Medical device filtering currently uses a keyword exclusion list to identify common non-medical electronics rather than a comprehensive medical device terminology database.
  - Patient Summary sharing relies on external demo services for hosting and viewing SMART Health Links.

### Requirement 6: "Kill the Clipboard" feature
- **Feature:** The app allows patients to digitally share their Medical Implant ID Card and International Patient Summary (IPS) using scannable QR codes. This reduces the need to fill out paper forms or rely on memory when checking in.
  - **Patient Summary SHL QR Code:** Creates a standards-based SMART Health Link that securely shares the patient's demographics, observations, and implant information. Clinicians can scan the QR code using another device to access the information.
  - **Digital Implant Card QR Code:** Adds a QR code directly to the implant card. Scanning it on another device opens a separate, print-ready version of the card that patients or clinicians can view.
