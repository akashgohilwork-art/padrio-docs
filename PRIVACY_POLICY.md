# Privacy Policy for Padrio

**Effective Date:** December 6, 2026  
**Last Updated:** December 9, 2026  
**Application:** Padrio (`com.padrio`, Android & Wear OS Companion)  
**Developer:** Akash Gohil  
**Contact Email:** akashgohil.work@gmail.com

---

## 1. Plain-Language Summary

Padrio turns your Android phone and smartwatch into a wireless Bluetooth keyboard, mouse, presenter, and optional local desktop automation controller.

- **Local-First by Design:** Your keystrokes, touchpad movements, mouse clicks, and shortcuts travel directly from your phone to your paired computer or TV over Bluetooth Classic HID—never through an external Padrio cloud server.
- **No Ads. No User Accounts. No Keystroke Logging:** We do not sell your personal information, run third-party advertising SDKs, or log what you type.
- **Strict Permission Discipline:** Padrio does not request Camera, Microphone, Location, or Contacts permissions.
- **Explicit Consent for Any Future Cloud Feature:** Any future optional diagnostics or server-verified licensing check is clearly separated in Section 5 below.

---

## 2. Information Padrio Stores Locally on Your Device

To remember your setup between sessions, Padrio stores the following data **strictly in private on-device storage** (`Android DataStore` and app-private preferences, with Android cloud auto-backup disabled via `android:allowBackup="false"`):

1. **Paired Computer & TV Profiles (`HostProfileRepository`):** Device display names, Bluetooth MAC addresses, your selected OS layout (`Windows`, `macOS`, `Linux`, or `TV`), your chosen regional keyboard layout (`US`, `UK`, `DE`, `FR`, `ES`), optional user-entered Wake-on-LAN Ethernet/Wi-Fi MAC address (`wolMac`), and per-device cursor sensitivity or scroll preferences.
2. **App Preferences & Optional Local Display Name (`PreferencesRepository`):** Appearance theme (`System`, `Light`, `Dark`), selected Workspace Mode (`Remote`, `Power`, `AI Operator`), haptic/sound preferences, safety confirmation toggles, and an optional local display name/initials (defaults to `"Padrio User"` and never leaves your device).
3. **Custom Shortcuts, Control Pads & Home Dashboard State (`MacroRepository`, `CustomDeckRepository`, `HomeDashboardStore`):** Custom key combos, multi-step routines, folder names, Quick Deck sliders & D-pad presets, pinned Favorites, local usage frequency counts (used only on-device to rank your "Most Used" shortcuts), and an auto-pruned recent activity list (capped locally at 50 entries / 8 KB).
4. **Local Non-Input Reliability Counters & Diagnostics Log (`UxTelemetryStore`):** Aggregate counters for setup friction (for example, Bluetooth permission denials or connection handshake timeouts) and a rolling in-memory buffer of up to 200 technical connection status lines (`Settings -> Diagnostics`). These **never** record keystrokes, passwords, typed text, cursor coordinates, or PC window titles, and are never uploaded automatically.
5. **Signed Local Entitlement Cache (`KeystoreEntitlementCache`):** A hardware-backed Android Keystore HMAC record of whether `Pro` or `Ultra` lifetime unlock is active on your device.
6. **Optional User-Initiated Backup Files (`PadrioBackupCodec`):** When you tap **Export Backup**, Padrio writes a `.json` file containing your shortcuts, routines, and host profiles to a folder you manually choose via Android's system file picker.

---

## 3. Android Permissions & Why Padrio Uses Them

| Permission | Why It Is Requested | What It Never Does |
| :--- | :--- | :--- |
| `BLUETOOTH`, `BLUETOOTH_ADMIN` (Android <=11), `BLUETOOTH_CONNECT`, `BLUETOOTH_ADVERTISE` | Pair with your computers/TVs and send standard Bluetooth HID keyboard, mouse, digitizer, and media packets. | Never scans nearby Wi-Fi/BLE beacons for location tracking. |
| `FOREGROUND_SERVICE` & `FOREGROUND_SERVICE_CONNECTED_DEVICE` | Keep the Bluetooth HID service stable when you switch apps or present slides. | Never monitors content inside other apps. |
| `POST_NOTIFICATIONS` | Show active connection status, Presenter timer state, and AI safety approval prompts (when enabled). | Never sends promotional or marketing push ads. |
| `VIBRATE` & `WAKE_LOCK` | Tactile button feedback, optional 5-minute Presenter alerts, and short handshake stability. | — |
| `INTERNET` | Binds the local loopback socket (`127.0.0.1:8765`) for USB/ADB `AI Operator` mode, dispatches local UDP Wake-on-LAN packets, and supports Google Play services in Play Store builds. | Core `Remote` and `Power` modes do not upload user input to any server. |
| `ACCESS_NETWORK_STATE`, `ACCESS_WIFI_STATE`, `CHANGE_WIFI_MULTICAST_STATE` | Normal install-time permissions used strictly when you tap **Wake PC** (`Pro` / `Direct`) to broadcast a 102-byte UDP Wake-on-LAN Magic Packet on your local Wi-Fi subnet. | Never reads Wi-Fi SSID/BSSID, never requests Location permission, and never contacts cloud servers. |

**Permissions Padrio Does NOT Request:** `CAMERA`, `RECORD_AUDIO`, `ACCESS_FINE_LOCATION`, `READ_CONTACTS`, or broad file-storage access.

---

## 4. Device Features & Google Play Services Used (Google Play Edition)

Depending on how you use Padrio (specifically the Google Play Store distribution flavor), certain system or Google Play SDKs operate as follows:

1. **Google Play Billing (`com.android.billingclient:billing-ktx`):** Used only if you purchase a one-time `Pro` or `Ultra` lifetime unlock, or restore prior purchases. Payment instruments and billing identity are processed directly by Google Play under the [Google Privacy Policy](https://policies.google.com/privacy). Padrio receives only purchase verification metadata (`productId`, purchase state, and purchase token).
2. **Google Play Services Code Scanner (`play-services-code-scanner`):** When you choose to scan a QR code or Wi-Fi QR card, scanning executes out-of-process inside Google Play Services so Padrio never requests `CAMERA` permission. Padrio receives only the decoded QR string you preview before choosing whether to type it.
3. **Android System Voice Input (`RecognizerIntent`):** When you tap Voice-to-PC, Android delegates audio capture to your device's default speech recognizer app. Padrio never holds `RECORD_AUDIO` permission and receives only the transcribed text snippet to type over Bluetooth.
4. **Wear OS Companion Sync (`:wear`):** Connection status, media controls, and AI safety approval prompts sync strictly locally between your paired Android phone and Wear OS smartwatch over Google's Wearable DataLayer.
5. **Direct / Sideload Builds (`direct` flavor):** Direct builds omit Google Play Billing and Play Services Code Scanner altogether.

### Optional Windows Desktop Host & AI Operator Mode

If you voluntarily install and run the open Python host CLI/MCP server (`host/padrio`) on your own Windows PC:

- Communication between PC and phone stays over local ADB loopback (`127.0.0.1:8765`), and audit logs stay in your local SQLite file (`~/.padrio/history.db`).
- If you connect a third-party AI assistant (such as Claude Desktop, Claude Code, or another MCP client) and permit screen capture or clipboard reading, any screenshots or text shared with that AI model are handled under that third-party AI provider's privacy terms.

---

## 5. Planned & Opt-In Future Data Collection (With Notice & Consent)

To stay completely transparent about future app updates, the following capabilities are **clearly gated and governed by data minimization**:

### A. Server-Side License & App Integrity Verification (Planned Security Upgrade)

When server-side Play Store purchase validation is enabled to prevent counterfeit unlocks and manage cross-device lifetime licenses:

- **What may be transmitted:** Google Play `purchaseToken`, `productId`, Google **Play Integrity** attestation tokens, and a **one-way cryptographic hash** representing an anonymous installation/device slot (supporting a rolling limit of 3 to 5 active devices per lifetime license).
- **What is NOT collected:** Your real name, phone number, contacts, advertising ID (`AAID`), location, or keystrokes.
- **Purpose & Retention:** Strictly to verify authentic Google Play purchases and preserve your lifetime unlock across reinstalls or phone upgrades.

### B. Optional Crash Reporting & Aggregated Reliability Diagnostics (Strictly Opt-In)

At this release, Padrio does **not** run third-party analytics or crash-tracking SDKs. If optional crash diagnostics or privacy-preserving reliability metrics are introduced in a future version:

- They will be **OFF by default** and activated **only after your clear, unbundled opt-in consent** inside App Settings.
- Reports will include only app version, Android OS version, device model, stack traces, and non-identifying error codes—**never** keystrokes, clipboard text, screenshots, or computer names.
- You may withdraw consent at any time in Settings without affecting core remote functionality.

---

## 6. Data Retention, Deletion & Your Privacy Rights

Because Padrio stores user data locally today, **you already hold direct control**:

- **Export / Inspect:** Use **Settings -> Backup & Restore -> Export Backup File...** to inspect or save your configuration as plain readable JSON.
- **Delete On-Device Data:** Clear specific shortcuts/history in the app, clear diagnostics in **Settings -> Diagnostics -> Clear**, or clear all app data in **Android Settings -> Apps -> Padrio -> Storage -> Clear storage** (or uninstall the app). Note that clearing local app data removes locally stored profiles and shortcuts permanently.
- **Future Server-Verified License Slots & Consent Withdrawal:** Once server-side license verification or opt-in diagnostics is enabled, you may email `akashgohil.work@gmail.com` with your Google Play Order ID (or diagnostics request) to:
  - Request deletion or reset of server-linked device license slots (note: deleting a purchase-verification link permanently may disable automatic license restoration unless re-verified via Google Play),
  - Withdraw optional diagnostic consent at any time, and
  - Exercise rights granted under applicable privacy laws, including:
    - **India Digital Personal Data Protection (DPDP) Act, 2023:** Right to clear notice, unbundled consent, withdrawal of consent, correction/erasure of personal data, and grievance redressal.
    - **EU/UK GDPR:** Rights of access, rectification, erasure, restriction, data portability, and objection.
    - **California CCPA/CPRA:** Right to know, right to delete, and confirmation that **we do not sell or share** personal information for cross-context behavioral advertising.

---

## 7. Children's Privacy

Padrio is a general productivity and hardware input utility and is not directed at children under 13 (or under the applicable age of digital consent in your jurisdiction, such as 16 under EU GDPR or 18 under India's DPDP Act without verifiable parental consent). We do not knowingly collect personal data from children.

---

## 8. Changes to This Privacy Policy & Contact

If our data practices change—for example, when future server-side Play Integrity validation or optional opt-in diagnostics go live—we will update the **Last Updated** date above and provide notice in the app or release notes before collecting new categories of data.

For privacy questions, grievance redressal, or data deletion requests, contact:

- **Developer:** Akash Gohil
- **Email:** akashgohil.work@gmail.com
- **Repository:** Project issue tracker on GitHub (for public non-personal bug reports only)

---

## 9. Related Commercial & Legal Policies

- [Terms of Service & Commercial License](./TERMS_OF_SERVICE.md)
- [Refund, Returns & Cancellation Policy](./REFUND_POLICY.md)
