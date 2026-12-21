<p align="right">
  <a href="README.md">ภาษาไทย</a> | <strong>English</strong>
</p>

# OmniFlow Free Core (v1.0.5)

**AI Sales & Smart Operations for SMEs** — A self-hosted AI sales assistant and omnichannel customer chat platform for online stores. Installed and run locally on your own machine so 100% of your store data stays private.

---

## <img src="docs/icons/workflow.svg" width="20" height="20" align="absmiddle" alt="" /> Design Custom AI Bot Workflows Your Way (Free 180-Day Trial)

Stop settling for rigid, one-size-fits-all chatbots. With the built-in **Visual AI Flow Builder**, store owners can design and customize exactly how the bot talks, calculates prices, and closes sales:

- **Visual Drag-and-Wire Canvas:** Freely place nodes and wire connections from all 4 sides, with 30-step Undo/Redo, an interactive Guided Tour, flow backup/restore, and a printable **Flow Summary** view.
- **3 Bot Control Modes:**
  1. **Smart Agent:** AI-led responses that adapt naturally to customer context.
  2. **Hybrid Rules:** Combine strict business rules with flexible AI replies.
  3. **Strict Guard:** 100% deterministic flow execution—the bot follows your exact steps without improvising.
- **13 Specialized Flow Nodes:**
  - *Triggers & Routing:* Inbound Message Trigger, Keyword/Image Condition Router, FAQ Quick Reply.
  - *AI & Vision:* AI Slot Extractor (collects size, quantity, phone number, etc.), Dual-Engine Vision Product Matching, Smart Agent Brain.
  - *No-Code Pricing & Industry Formulas:* **HardGuard Math Quote** featuring **6 ready-to-use industry presets** (Retail/Cafe, Area `W × H` for curtains/glass/signs/construction, Duration/Rental Booking, Repair/Service Labor + Distance, Deposit Split) plus a safe custom math formula editor.
  - *Follow-up, CRM & Escalation:* Delay Follow-up Timer (auto-cancels if the customer replies or an admin takes over), Auto Tag & CRM Note, Payment Slip Verification & Pause Bot, Template Reply, Human Admin Handoff, and Safe HTTP Webhook.
- **AI Flow Co-Pilot:** Describe the workflow you want and let the AI Co-Pilot draft or update the flow for you with live preview and undo.
- **Flow Simulator & Live Trace:** Test conversations step-by-step inside the built-in simulator and inspect live execution traces before publishing to customers.
- **Partner Export (15%/month Revenue Share):** Export your custom flow as an `.omnipack.json` pack—built-in PII scrubbing automatically strips phone numbers, bank details, emails, social links, API keys, and private URLs locally before saving *(see the expandable Partner Program screening criteria at the bottom of this page)*.
- **Seamless Continuity After 180 Days:** After the 180-day trial, only the Flow Builder locks *(your saved flows remain intact)* while your storefront automatically switches back to the **Built-in AI Brain + 4 Lifetime Core Menus** with zero downtime.

---

## <img src="docs/icons/sparkles.svg" width="20" height="20" align="absmiddle" alt="" /> Full Free Core Capabilities (Free Forever — 1 Main Shop)

### 1. Lifetime Core Operations (4 Main Menus — Unlimited Days)
- <img src="docs/icons/layout-dashboard.svg" width="16" height="16" align="absmiddle" alt="" /> **Command Center (Dashboard):** Daily sales & KPI summary, 3-step Launchpad with a quick **`ตั้งค่าก่อนเริ่มใช้งาน` Facebook video guide**, customizable drag-and-pin dashboard grid, Bot Health diagnostics (`#canary`), **6 curated Light/Dark themes (4 Light + 2 Dark)**, custom wallpaper opacity controls, and **automatic 2K/4K UI Scaling (`UI Scale`)**.
- <img src="docs/icons/messages-square.svg" width="16" height="16" align="absmiddle" alt="" /> **Unified Inbox & Live AI Chat:** Connect **LINE OA**, <img src="docs/icons/icon-facebook.svg" width="16" height="16" align="absmiddle" alt="" /> **Facebook Messenger**, **WhatsApp**, plus **20 additional BETA channels** unlocked for live testing (1 main shop), seamless AI + human takeover (`#bot` / `#บอท` pause & resume), **Floating PiP Chat Window** (always-on-top or draggable in-page dock), Sandbox Chat Simulator with message replay, Image-to-Catalog visual matching, CRM notes, and quick replies.
- <img src="docs/icons/receipt.svg" width="16" height="16" align="absmiddle" alt="" /> **Orders & Customers (CRM):** Multi-item invoicing, customizable PDF receipts/quotations with your store header & logo, automatic stock deduction on deposit, **payment slip & duplicate-slip verification** (with PromptPay QR support), and UTF-8 Excel/CSV export.
- <img src="docs/icons/boxes.svg" width="16" height="16" align="absmiddle" alt="" /> **Inventory & Pricing (Catalog):** Manage products, images, and stock levels, customize 2-tier price column labels and wholesale quantity discounts, lock catalog edits with a Catalog PIN, and protect every quote with deterministic **HardGuard** price checks.

### 2. Settings, AI Freedom & Local Security (Free Forever)
- <img src="docs/icons/cpu.svg" width="16" height="16" align="absmiddle" alt="" /> **Multi-Provider AI Brain:** Connect **Cloud AI** (Gemini, OpenAI, Claude, Groq, DeepSeek, Grok, Qwen, OpenRouter) or run **100% Private Local AI** at zero API cost (Ollama, LM Studio).
- <img src="docs/icons/globe.svg" width="16" height="16" align="absmiddle" alt="" /> **Free Built-in Quick Tunnel:** Spin up a public HTTPS Webhook URL in one click for LINE/Facebook without renting a server.
- <img src="docs/icons/clock.svg" width="16" height="16" align="absmiddle" alt="" /> **Store Hours & 24h VIP Exempt List:** Configure operating hours (including overnight schedules) and pick individual VIP customers directly from chat threads for 24/7 bot replies.
- <img src="docs/icons/shield-check.svg" width="16" height="16" align="absmiddle" alt="" /> **Self-Hosted Security & Tamper Seal:** All data stays in local SQLite on your machine, paired with Auto-Lock screen timer, Admin PIN guard, sound & desktop toast notifications, Windows Boot Auto-Start generator, and cryptographic file integrity verification.

---

## <img src="docs/icons/package.svg" width="20" height="20" align="absmiddle" alt="" /> Installation & 1-Click Launch

### Option 1: Windows (Recommended for Store Owners)
1. Click **`Releases`** on the right sidebar ➔ download **`OmniFlow-Free-Core-v1.0.5.zip`** and extract it *(or click **`<> Code`** ➔ **`Download ZIP`**)*.
2. Double-click **`Start-OmniFlow.bat`** inside the extracted folder.
   - It automatically prepares Node.js, installs required packages, generates security keys, and opens `http://127.0.0.1:4003`.

### <img src="docs/icons/icon-docker.svg" width="18" height="18" align="absmiddle" alt="" /> Option 2: Docker (For Servers / VPS)
```bash
cd gateway
docker compose up -d --build
```
Open your browser at `http://127.0.0.1:4003`.

---

## <img src="docs/icons/rocket.svg" width="20" height="20" align="absmiddle" alt="" /> Quick Start Guide (4 Steps to Go Live)

> - 📘 **Book 1 — Quick Start Illustrated Manual (8 Pages):** [`OmniFlow_เริ่มต้นใช้งานไว.pdf`](OmniFlow_เริ่มต้นใช้งานไว.pdf)
> - 📕 **Book 2 — Complete Step-by-Step User Manual (All Buttons & Screens):** [`OmniFlow_คู่มือใช้งานฉบับเต็ม.pdf`](OmniFlow_คู่มือใช้งานฉบับเต็ม.pdf)
> - 🎬 **Setup Tutorial Video (Facebook):** [Watch Pre-Launch Setup Guide](https://www.facebook.com/reel/1115372978187897)

1. **Create Your Store Owner Account:** Enter your store details and set a password to initialize your local workspace.
2. **Connect Your AI Brain (All-in-One Settings ➔ AI Brain & Models):** Click any of the 11 AI brand icons (Cloud API or Local AI like Ollama / LM Studio), paste your API key, click **Scan & Rank Models** to verify and select a model, and click **Save Settings**.
3. **Add Products & Prices:** Open **Inventory & Pricing** to add items, 2-tier prices, and product images (up to 8 MB), then click **Sync Catalog**.
4. **Connect Messaging Channels (All-in-One Settings ➔ Profile & Channels):** Use the **3-column channel selector** to enable **LINE OA**, **Facebook**, **WhatsApp**, or any of the **20 BETA channels**, paste your credentials, click **Save Settings**, and copy the Webhook URL into your platform settings *(includes built-in white-label **`/privacy`** and **`/data-deletion`** pages ready for Facebook Messenger App Review)*.

---

## <img src="docs/icons/message-circle.svg" width="20" height="20" align="absmiddle" alt="" /> Upgrade / Partner Program / Contact

Need 2+ shops (Multi-Shop isolation), multi-staff roles (RBAC), Broadcast campaigns, AI Knowledge Hub, Deep Analytics, ERP Sync, Custom Named Domain, or to submit a Partner Flow (15%/month share):
- **3-Month Welcome Promo (Starter / Pro / Enterprise Monthly):** **Month 1 -50%** (`฿745` / `฿1,495` / `฿2,995`) • **Month 2 -25%** • **Month 3 -15%** • Month 4+ standard rate *(manual monthly renewal, no auto-charge — or save **25% with 3 months free** on Yearly)*
- **Contact Email:** [`omniflow.dev2026@gmail.com`](mailto:omniflow.dev2026@gmail.com)

<details>
<summary><strong>Click to expand: Partner Flow Screening Criteria & 15%/month Program Terms</strong></summary>

### 1. Partner Benefits & 90-Day Renewal Cycles vs. 180-Day Free Trial
- **Standard Free Core Trial:** Every Free Core user receives all 4 Core Operations menus free forever plus a full **180-day (6-month)** Flow Builder trial (other Free Core stores within their first 180 days can try Partner packs).
- **Partner Renewal Bonus (90-Day Cycles):** Once your pack is approved for the Marketplace, after your initial 180-day trial ends you receive renewable **90-day** single-shop Flow unlock codes for your own store as long as your pack remains active and maintained *(90-day cycles prevent one-off abandoned submissions)*.
- **15%/month Revenue Share:** Calculated strictly from **verified, active paid monthly subscriptions from other stores** using your pack past their first **30-day billing cycle** *(self-referrals on your own store do not qualify)*.

### 2. The 7 Partner Flow Screening Gates
1. **Focused Industry Solution & Originality:** Must solve a concrete business workflow (e.g., clinic/beauty, restaurant/cafe, curtains/glass/construction, repair/service, booking/rental, specialty retail) and must not duplicate starter templates already included free.
2. **Natural Customer Experience & Mandatory Human Handoff:** Messages must be polite, concise, and mobile-friendly (never overwhelming customers with 5–6 questions at once), and **must include clear routing to a live human admin** when the customer asks for a person, files a complaint/claim, or fails twice to clarify (never loop endlessly).
3. **15-Minute Store Portability:** Must not hardcode prompts or conditions tied only to the creator's brand/menu, and must include a **short store setup guide plus 5–10 sample catalog items** explaining where to enter prices and units.
4. **Graph Integrity & HardGuard Price Safety:** Maximum **25 nodes** (file size `<= 512 KB`), clean non-looping wiring, deterministic pricing bound to real catalog prices (no fake fixed prices or instructions allowing the AI to invent/discount prices), and zero unsafe scripts, prompt injections, external URLs, or residual PII.
5. **Legal Compliance & Anti-Spam Safety:** No gray-market/illegal businesses, no illegal/exaggerated medical or financial claims, and follow-up delay timers must respect healthy intervals compliant with Facebook 24h rules and LINE OA anti-spam policies.
6. **6-Case Simulator Stress Test Proof:** Must pass and attach **Flow Simulator** proof for all 6 scenarios: **(1)** normal purchase completion, **(2)** out-of-catalog/unpriced item inquiry, **(3)** incomplete size or unit, **(4)** customer haggling or prompt-injection attempts to lower prices, **(5)** product image or payment slip upload with proper bot pause, and **(6)** cancellation or human-agent escalation *(packs already tested in live customer traffic with anonymized chat logs receive priority review)*.
7. **Original Work & Post-Launch Maintenance:** Must be your original creation and maintained within **7–14 days** if stores report issues *(repeated unresolved defects or abandoned packs may be delisted, ending free renewal codes and revenue share)*.

### 3. Submission Checklist (`omniflow.dev2026@gmail.com`)
1. Exported `.omnipack.json` file from OmniFlow's Partner Export modal
2. Industry pack title, storefront summary, **short store setup guide & 5–10 sample catalog items**
3. Screenshots or a short screen recording of **Flow Simulator test results covering all 6 scenarios** *(plus anonymized live-chat transcripts if available)*
4. Your store's **Machine ID** (to issue your renewable 90-day Partner Flow unlock token upon approval)

</details>
