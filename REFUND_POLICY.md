# Refund, Returns & Cancellation Policy — Padrio

**Effective Date:** December 9, 2026  
**Last Updated:** December 9, 2026  
**Application:** Padrio (`com.padrio` for Android & `com.padrio.wear` for Wear OS Companion)  
**Developer:** Akash Gohil  
**Support Contact:** akashgohil.work@gmail.com

---

## 1. Commercial Model Overview

Padrio follows a transparent **try-before-you-buy, one-time lifetime unlock** commercial model:

- **Padrio Lite (Free Forever):** Includes core Bluetooth Classic HID Touchpad, Keyboard (5 international layouts), Quick Deck, Wake-on-LAN, and Remote Workspace Mode at no cost and with zero advertisements, allowing you to verify Bluetooth HID compatibility with your Android phone and target computer before purchasing.
- **Paid In-App Upgrades (One-Time Lifetime Products):**
  - `padrio_pro_lifetime` (**Padrio Pro**) — One-time, non-consumable purchase unlocking Power Workspace Mode, Consumer Media Controls (`Report ID 4`), Precision Absolute Digitizer (`Report ID 3`), expanded Quick Deck tiles/sliders/D-pads, and Wear OS Companion control.
  - `padrio_ultra_lifetime` (**Padrio Ultra**) — One-time, non-consumable purchase unlocking everything in Pro plus AI Operator Mode (`127.0.0.1:8765`), MCP host bridge tools, live AI step telemetry, and out-of-band Watch/Phone action approval prompts.
- **No Recurring Charges or Auto-Renewals:** Padrio does **not** sell recurring plans or auto-renewing passes. There are no ongoing billing cycles to cancel after a lifetime upgrade purchase.

Because Padrio upgrades are digital software entitlements delivered immediately upon payment confirmation, traditional physical **returns** (shipping goods back) do not apply; eligibility for **refunds** and **cancellations** is governed by the terms below.

---

## 2. Google Play Billing & Standard 48-Hour Refunds

All commercial purchases for the Google Play edition (`play` flavor) are processed exclusively by **Google Play Billing** (`com.android.billingclient`), with Google LLC (or its regional affiliate) acting as **Merchant of Record** for checkout, invoicing, local taxes (VAT/GST), and payment processing.

- **Within 48 Hours of Purchase:** You can request a refund directly through Google Play using your Google account's [Order History](https://play.google.com/store/account/orderhistory) or Google Play Help, which handles most immediate accidental or buyer's-remorse requests automatically under Google Play's standard refund rules.
- **No Developer Card Access:** Padrio never receives, processes, or stores your credit card, UPI, net-banking, or billing address details.

---

## 3. Developer Good-Faith Refund Window (Days 3–7)

If more than 48 hours have passed since your purchase (up to **7 calendar days** from the transaction timestamp) and Google Play declines an automated self-serve refund, you may contact the developer directly at **akashgohil.work@gmail.com**. We review refund requests in good faith and approve refunds for:

1. **Verified Hardware or OS Bluetooth HID Incompatibility:** Your Android device's Bluetooth stack or OEM firmware cannot maintain the Bluetooth HID Device profile (`BluetoothHidDevice`) with your target host despite basic troubleshooting, and this issue was not observable prior to upgrading.
2. **Accidental Duplicate or Wrong-Tier Purchases:** You accidentally purchased both `padrio_pro_lifetime` and `padrio_ultra_lifetime`, or experienced a billing processing error.
3. **Material Defect Not Resolved Within Reasonable Time:** A documented core Pro/Ultra feature fails to operate as advertised on a supported Android 9+ (API 28+) device and cannot be resolved with guidance or a timely patch.

**How to Submit a Request:**
Email **akashgohil.work@gmail.com** with the subject `Padrio Refund Request` and include:
- Your **Google Play Order ID** (format: `GPA.XXXX-XXXX-XXXX-XXXX` from your Google Play email receipt)
- The **purchased SKU** (`padrio_pro_lifetime` or `padrio_ultra_lifetime`)
- Your **Android device model, OS version, and target host OS** (for compatibility issues)
- A brief description of the issue

Requests are typically reviewed within **3 business days**. Approved developer-initiated refunds are issued via Google Play Console directly back to your original payment method; settlement timing (commonly 3–10 business days depending on bank/card issuer) is controlled by your payment provider and Google Play.

---

## 4. Pending Purchases, Cancellations & Entitlement Revocation

- **Pending Payment Methods:** If you choose a delayed or cash-based Google Play payment method (`PurchaseState.PENDING`), paid features remain locked until Google Play confirms payment settlement. You may cancel a pending transaction directly in Google Play before payment settles.
- **Automatic Entitlement Revocation on Refund or Chargeback:**
  - Padrio caches your verified entitlement locally using Android Keystore HMAC protection (`padrio_entitlement`) so paid features work offline on flights, LANs, or air-gapped workstations.
  - Whenever Google Play Billing confirms online that a prior purchase has been **refunded, cancelled, or charged back**, `PlayBillingBackend` automatically revokes the locally cached Pro/Ultra entitlement and restores the app to **Padrio Lite**.
- **Anti-Abuse:** Repeated patterns of purchasing, unlocking features, and requesting refunds/chargebacks for the same account may result in denial of discretionary developer-approved refunds beyond statutory minimums.

---

## 5. Statutory Consumer Rights (EU, UK, India & Other Jurisdictions)

Nothing in this policy limits non-waivable statutory consumer protection rights in your jurisdiction:

- **India:** Purchases are governed in accordance with the **Consumer Protection Act, 2019** and applicable Reserve Bank of India / payment-aggregator rules where relevant.
- **European Union & United Kingdom:** Where mandatory law grants a 14-day statutory right of withdrawal for digital content unless you expressly consent to immediate performance and acknowledge loss of the withdrawal right at checkout, Google Play checkout disclosures and local statutory remedies apply.
- **Other Jurisdictions:** Any mandatory local consumer rights regarding defective digital goods apply alongside this policy.

---

## 6. Non-Commercial Distributions (`Direct` Sideload & Host CLI)

- The optional **Direct Sideload** edition (`BuildConfig.IS_SIDELOAD = true`, distributed outside Google Play without Play Billing) and the companion desktop **Host Bridge / MCP Server** (`host/padrio`) are provided free of charge with no in-app commercial transactions; accordingly, no payment, refund, or billing relationship arises from those builds.

---

## 7. Related Policies & Support

- [Privacy Policy](./PRIVACY_POLICY.md)
- [Terms of Service](./TERMS_OF_SERVICE.md)
- **Billing & Refund Inquiries:** akashgohil.work@gmail.com
