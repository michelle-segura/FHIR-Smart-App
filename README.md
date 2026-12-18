# SMART Patient Implant Portal App

A patient-facing SMART on FHIR app that allows patients to view their demographics, recent health observations, and implanted medical devices. The app creates a realistic **Digital Medical Implant Card** (with a scannable QR code and a link to manufacturers website) and generates an encrypted **SMART Health Link (IPS Bundle)** to share with healthcare professionals.

- App: https: https://michelle-segura.github.io/FHIR-Smart-App/launch.html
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
  - Built a realistic **Simulated Implant Card** modal styled as a physical wallet card, complete with **UDI**, color-coded **MRI Safety Status** badges, **Date implanted**, **Implanting physician**, **Body location**, a **Manufacturer Website** lookup button, **Print card** support (`@media print`), and a QR code.
  - Implemented client-side URL-hash routing (`#card=...`) so scanning an implant card QR code on another device immediately opens a standalone, printable card view without requiring sign-in.
  - Customized the **International Patient Summary (IPS)** `Composition` narrative so the **Medical Devices** section renders a clean **Device Name** and **Implant Type** table (or plain text `"No medical devices recorded."` when empty) rather than defaulting to extra viewer columns (`Subject`, `Timing`, `Source`, `Body site`) or broken narrative links.

### Requirement 2: FHIR data retrieval and use
- **Resources retrieved:**
  - `Patient`: Read via `client.patient.read()` for full name, gender, birth date, and calculated age.
  - `Observation`: Queried via `Observation?patient={id}&code=...&_count=100` using LOINC codes for Height (`8302-2`), Weight (`29463-7`), Blood Pressure panel (`85354-9`) and components (`8480-6`, `8462-4`), HDL cholesterol (`2085-9`), and LDL cholesterol (`13457-7`).
  - `Device`: Queried via `Device?patient={id}&_count=50` and filtered to exclude non-medical consumer electronics.
  - `Procedure`: Queried via `Procedure?patient={id}&_count=50` to link implant procedure dates, body sites, and performing physicians back to each `Device` via `Procedure.focalDevice.manipulated.reference`.
- **How the returned data is used:**
  - Populates the on-screen patient profile, latest measurements table, and implant cards.
  - Builds a client-side FHIR `Bundle` (`type: "document"`) representing an International Patient Summary (IPS), since the SMART Health IT R4 sandbox does not implement `Patient/$summary`.
  - When a synthetic demo implant is loaded, the full device details are used for the on-screen card and printable wallet card, while only the **Device Name** and **Implant Type** (e.g., `Cardiac Pacemaker`) are included in the shared Patient Summary narrative table.

### Requirement 3: SMART workflow and settings
- **Authorization workflow:** Uses the **SMART on FHIR Standalone Launch** with OAuth2/PKCE (handled by `fhirclient.js` v3.0.1 loaded via CDN).
  1. `launch.html` initiates authorization via `FHIR.oauth2.authorize()`.
  2. The patient selects a test record and grants scopes in the SMART Health IT R4 sandbox.
  3. The sandbox redirects back to `index.html` with an authorization code.
  4. `index.html` calls `FHIR.oauth2.ready()` to exchange the code for an access token and query the FHIR R4 API.
- **Libraries used (CDN):**
  - `fhirclient@3.0.1` — SMART on FHIR OAuth2 and API client.
  - `qrcodejs@1.0.0` — Client-side QR code generation for both the Simulated Implant Card and the SMART Health Link.
  - `jose@4.15.5` — Client-side `A256GCM` encryption for SMART Health Link payloads.

### Requirement 4: Accurate and understandable information
- **Clear presentation:** Organizes data into scannable cards and tables with plain-language labels, color-coded MRI safety pills (`MR Safe`, `MR Conditional`, `MR Unsafe`, `Unverified`), and dual-unit height display (`ft/in` and `cm`).
- **Missing data handling:** Every field explicitly falls back to `"Not recorded"` when absent from FHIR. When no medical implants are found (either absent or after filtering out non-medical devices), the app displays: *"No implanted devices were found. If you are expecting an implant card, ask your care team to verify your record."*
- **Communicating limitations:** Both the on-screen wallet card modal and the SMART Health Link section include clear notices stating that the data is for **sandbox/demo use only**, that the simulated card must be verified against official manufacturer labeling, and that the shared link is hosted on a public third-party demo service.

### Requirement 5: Responsible development
- **Synthetic data only:** Designed and tested strictly against the public SMART Health IT R4 sandbox and a clearly labeled synthetic demo implant (`DEMO-SN-884210`). Users are warned not to enter real patient information.
- **Secret protection:** As a static client-side GitHub Pages application, no client secrets, API keys, or private credentials are stored in the repository. Patient Summary bundles are encrypted in the browser with a randomly generated 256-bit key (`A256GCM`) before being uploaded to the demo SHL host (`api.vaxx.link`).
- **Implementation limitations:**
  - The shared **Implant Card QR code** (`#card=...`) encodes card data in the URL fragment so another device can view/print it without a backend server; this is convenient for demo purposes but should not be used with real PHI.
  - Non-medical device filtering uses a keyword exclusion list tailored to common sandbox test devices rather than a full clinical UDI/GMDN database lookup.
  - Relies on external public demo services (`api.vaxx.link` and `viewer.tcpdev.org`) for SMART Health Link hosting and viewing.

### Requirement 6: "Kill the Clipboard" feature
- **Feature:** The app enables patients to share both their **Medical Implant ID Card** and their **International Patient Summary (IPS)** digitally via scannable QR codes rather than filling out paper forms or relying on memory at check-in.
  - **Patient Summary SHL QR Code:** Encrypts the patient's demographics, observations, and implant name/type into a standards-based SMART Health Link (`shlink:/...`) that clinicians can scan directly in a compatible viewer.
  - **Digital Implant Card QR Code:** Generates a QR code right on the card that opens a standalone, print-ready copy on another device so the patient or clinician can view it immediately.
