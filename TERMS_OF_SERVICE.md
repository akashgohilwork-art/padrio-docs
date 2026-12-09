# Terms of Service & Commercial License — Padrio

**Effective Date:** December 9, 2026  
**Last Updated:** December 9, 2026  
**Application:** Padrio (`com.padrio` for Android, `com.padrio.wear` for Wear OS Companion, and optional local `host/padrio` bridge)  
**Developer:** Akash Gohil  
**Support Contact:** akashgohil.work@gmail.com

---

## 1. Acceptance of Terms

By downloading, installing, accessing, or purchasing an upgrade in **Padrio** (`com.padrio`, `com.padrio.wear`, or the optional local desktop companion bridge `host/padrio`), you agree to be bound by these Terms of Service ("Terms"), our [Privacy Policy](./PRIVACY_POLICY.md), and our [Refund, Returns & Cancellation Policy](./REFUND_POLICY.md). If you do not agree to these Terms, do not install or use the application.

You must be at least **13 years old** (or the minimum digital consent age in your jurisdiction, including **18 years old** or verified parental consent where required under applicable law) to enter into commercial transactions on Google Play.

---

## 2. Software License Grant & Fair-Use Limits

Subject to your compliance with these Terms:

- **License Scope:** Akash Gohil grants you a limited, revocable, non-exclusive, non-transferable, non-sublicensable license to install and use Padrio on compatible Android and Wear OS devices that you own or control, for **personal or internal work productivity use**.
- **Account-Bound Entitlements:** Google Play in-app lifetime upgrades (`padrio_pro_lifetime`, `padrio_ultra_lifetime`) are tied to the Google Play Account used at checkout and may be restored across your eligible devices signed into that Google Account via Google Play's `Restore Purchases` flow.
- **Fair-Use Device Checks (Planned Safeguard):** As disclosed in Section 5A of our [Privacy Policy](./PRIVACY_POLICY.md), future releases may enforce a fair-use limit of **3 to 5 concurrent active installations per paid license** (using non-reversible, one-way hashed slot identifiers) to prevent large-scale credential sharing or commercial redistribution.
- **Restrictions:** You may not:
  1. Sell, rent, lease, sublicense, redistribute, or commercially host modified binaries of the Google Play paid edition (`play` flavor).
  2. Reverse engineer, decompile, patch, or tamper with `KeystoreEntitlementCache`, `PlayBillingBackend`, Android Keystore HMAC verification, or Play Integrity checks to bypass paid tier gates (except where reverse engineering is expressly permitted by mandatory applicable law).
  3. Remove proprietary notices, trademarks, or attributions.

---

## 3. Commercial Purchases, Pricing & Taxes

- **Google Play as Merchant of Record:** All commercial purchases in the Google Play build (`play` flavor) are billed, collected, and processed exclusively by **Google Play Billing**. Google LLC (or its local affiliate) acts as Merchant of Record, handles currency conversion, collects applicable VAT/GST/sales tax, and issues your official tax receipt.
- **One-Time Lifetime Upgrades:**
  - **Padrio Lite:** Free forever with no ads and no payment obligation.
  - **Padrio Pro (`padrio_pro_lifetime`) & Padrio Ultra (`padrio_ultra_lifetime`):** Sold as **one-time, non-consumable lifetime upgrades** for the Padrio Android and Wear OS application lifecycle. There are **no recurring charges or auto-renewals**.
- **Pricing Changes:** Developer reserves the right to adjust pricing for future purchasers or introduce new optional add-on capabilities; already-completed lifetime tier purchases (`padrio_pro_lifetime` / `padrio_ultra_lifetime`) retain their unlocked tier features unless revoked due to refund or chargeback.
- **Refunds & Cancellations:** All refund eligibility, pending payment rules, and automatic entitlement revocation upon Play refund or chargeback are governed by our [Refund, Returns & Cancellation Policy](./REFUND_POLICY.md).

---

## 4. Acceptable Use & Human-in-the-Loop Safety (`AI Operator` Mode)

Padrio turns your Android device into a hardware Bluetooth Classic HID Keyboard, Relative Mouse, Absolute Digitizer, Consumer Media Remote, and (when explicitly switched to **AI Operator** Workspace Mode) a local HID bridge listening on `127.0.0.1:8765`.

You expressly agree that you will:

1. **Operate Only Authorized Systems:** Use Padrio, `AI Operator` mode, and Wake-on-LAN only on computers, routers, networks, and accounts that **you own or have explicit authorization to operate**.
2. **Maintain Human Oversight:** When using `AI Operator` mode or MCP automation tools, **you remain solely responsible** for every keystroke, pointer click, hotkey, and file/system command dispatched to your host computer. Always monitor live AI step banners and carefully verify out-of-band confirmation prompts on your phone or Wear OS watch before approving sensitive, financial, credential, deletion, or system-level operations.
3. **Prohibited Conduct:** You must not use Padrio for unauthorized computer access, unlawful surveillance, automated credential stuffing, malware deployment, denial-of-service, or any activity violating applicable local, national, or international laws.

---

## 5. Hardware, OS & Network Compatibility Disclaimers

Bluetooth hardware emulation and Wake-on-LAN depend on third-party device hardware, firmware, and operating system policies outside our control:

- **Android Bluetooth HID Support:** Padrio requires **Android 9.0 (API 28)** or higher with an intact `BluetoothHidDevice` system profile. Certain custom OEM ROMs, enterprise Mobile Device Management (MDM) restrictions, or manufacturer Bluetooth stacks may throttle or block external HID connections.
- **Host Device & BIOS Caveats:** Corporate-managed PCs/Macs may restrict pairing unapproved Bluetooth HID peripherals. **Wake-on-LAN** relies on router UDP broadcast forwarding, Ethernet/NIC standby power, and motherboard BIOS/UEFI Wake-on-LAN settings, which must be configured on the target machine.
- **Third-Party Trademarks:** Android, Wear OS, and Google Play are trademarks of Google LLC. Windows, macOS, Linux, Bluetooth, and any third-party AI/MCP clients referenced in documentation belong to their respective owners and do not imply endorsement or affiliation.

---

## 6. Disclaimer of Warranties & Limitation of Liability

- **"AS IS" and "AS AVAILABLE":** To the maximum extent permitted by applicable law, Padrio and the optional `host/padrio` bridge are provided **"AS IS"** and **"AS AVAILABLE"**, without warranties of any kind, whether express, implied, or statutory, including implied warranties of merchantability, fitness for a particular purpose, uninterrupted operation, or error-free execution.
- **No Liability for Host Actions:** Akash Gohil shall not be liable for any indirect, incidental, special, consequential, or punitive damages—including data loss, unintended file deletions, accidental purchases, or system misconfigurations—resulting from manual HID input, Wake-on-LAN triggers, or `AI Operator` commands executed on your host computer.
- **Aggregate Cap:** To the maximum extent permitted by mandatory law, the developer's total aggregate liability arising out of or relating to commercial transactions in Padrio shall not exceed the **amount you actually paid to purchase your Padrio upgrade in the 12 months preceding the claim**.

Nothing in these Terms excludes or limits liability that cannot legally be excluded under mandatory consumer law (including fraud, gross negligence where non-excludable, or statutory product liability).

---

## 7. Updates, Termination & Survival

- **Updates:** Future updates may modify, enhance, or deprecate features for technical, security, or Play policy reasons.
- **Termination:** Your license terminates automatically if you materially breach these Terms (such as tampering with billing verification or engaging in prohibited unauthorized access), or when a purchase is refunded or charged back via Google Play. Sections governing Acceptable Use, Disclaimers, Limitation of Liability, and Governing Law survive termination.

---

## 8. Governing Law, Dispute Resolution & Contact

- **Governing Law:** These Terms and any commercial disputes arising from Padrio are governed by the laws of **India**, without prejudice to mandatory consumer protection laws in your country of residence (such as the Consumer Protection Act, 2019 in India or mandatory EU/UK consumer statutes).
- **Support & Grievance Contact:** Before initiating formal proceedings, please contact us so we can resolve billing, licensing, or technical issues promptly:
  - **Developer / Grievance Officer:** Akash Gohil
  - **Email:** akashgohil.work@gmail.com

---

## 9. Related Policies

- [Privacy Policy](./PRIVACY_POLICY.md)
- [Refund, Returns & Cancellation Policy](./REFUND_POLICY.md)
