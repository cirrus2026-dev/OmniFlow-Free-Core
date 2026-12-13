<p align="right">
  <a href="README.md">ภาษาไทย</a> | <strong>English</strong>
</p>

# OmniFlow Free Core (v1.0.0)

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
- **Partner Export (15%/month Revenue Share):** Export your custom flow to apply as an OmniFlow Partner—built-in PII scrubbing automatically strips phone numbers, bank details, API keys, and private URLs locally before saving.
  - *Qualification & 15%/month Payout Terms:*
    1. Only complete, non-duplicate industry workflows submitted with Flow Simulator test proof are eligible for Marketplace approval.
    2. Email your exported `.omnipack.json` and test proof to **`omniflow.dev2026@gmail.com`**—approved partners receive a renewable single-shop unlock token (e.g., 90-day cycles).
    3. The **15%/month** revenue share and free license renewal apply strictly to verified, active paid subscriptions from other stores using your pack past the 30-day billing cycle *(self-referrals do not qualify)*.
- **Seamless Continuity After 180 Days:** After the 180-day trial, only the Flow Builder locks *(your saved flows remain intact)* while your storefront automatically switches back to the **Built-in AI Brain + 4 Lifetime Core Menus** with zero downtime.

---

## <img src="docs/icons/sparkles.svg" width="20" height="20" align="absmiddle" alt="" /> Full Free Core Capabilities (Free Forever — 1 Main Shop)

### 1. Lifetime Core Operations (4 Main Menus — Unlimited Days)
- <img src="docs/icons/layout-dashboard.svg" width="16" height="16" align="absmiddle" alt="" /> **Command Center (Dashboard):** Daily sales & KPI summary, 3-step Launchpad, customizable drag-and-pin dashboard grid, Bot Health diagnostics (`#canary`), and Theme Engine (Dark / Clean Light / System + custom wallpaper).
- <img src="docs/icons/messages-square.svg" width="16" height="16" align="absmiddle" alt="" /> **Unified Inbox & Live AI Chat:** Connect **LINE OA** and <img src="docs/icons/icon-facebook.svg" width="16" height="16" align="absmiddle" alt="" /> **Facebook Messenger** (1 main shop), seamless AI + human takeover (`#bot` / `#บอท` pause & resume), **Floating PiP Chat Window** (always-on-top or draggable in-page dock), Sandbox Chat Simulator with message replay, Image-to-Catalog visual matching, CRM notes, and quick replies.
- <img src="docs/icons/receipt.svg" width="16" height="16" align="absmiddle" alt="" /> **Orders & Customers (CRM):** Multi-item invoicing, customizable PDF receipts/quotations with your store header & logo, automatic stock deduction on deposit, **payment slip & duplicate-slip verification** (with PromptPay QR support), and UTF-8 Excel/CSV export.
- <img src="docs/icons/boxes.svg" width="16" height="16" align="absmiddle" alt="" /> **Inventory & Pricing (Catalog):** Manage products, images, and stock levels, customize 2-tier price column labels and wholesale quantity discounts, lock catalog edits with a Catalog PIN, and protect every quote with deterministic **HardGuard** price checks.

### 2. Settings, AI Freedom & Local Security (Free Forever)
- <img src="docs/icons/cpu.svg" width="16" height="16" align="absmiddle" alt="" /> **Multi-Provider AI Brain:** Connect **Cloud AI** (Gemini, OpenAI, Claude, Groq, DeepSeek, Grok, Qwen, OpenRouter) or run **100% Private Local AI** at zero API cost (Ollama, LM Studio).
- <img src="docs/icons/globe.svg" width="16" height="16" align="absmiddle" alt="" /> **Free Built-in Quick Tunnel:** Spin up a public HTTPS Webhook URL in one click for LINE/Facebook without renting a server.
- <img src="docs/icons/clock.svg" width="16" height="16" align="absmiddle" alt="" /> **Store Hours & 24h VIP Exempt List:** Configure operating hours while allowing selected VIP customer IDs to chat with the bot 24/7.
- <img src="docs/icons/shield-check.svg" width="16" height="16" align="absmiddle" alt="" /> **Self-Hosted Security & Tamper Seal:** All data stays in local SQLite on your machine, paired with Auto-Lock screen timer, Admin PIN guard, sound & desktop toast notifications, Windows Boot Auto-Start generator, and cryptographic file integrity verification.

---

## <img src="docs/icons/package.svg" width="20" height="20" align="absmiddle" alt="" /> Installation & 1-Click Launch

### Option 1: Windows (Recommended for Store Owners)
1. Click **`Releases`** on the right sidebar ➔ download **`OmniFlow-Free-Core-v1.0.0.zip`** and extract it *(or click **`<> Code`** ➔ **`Download ZIP`**)*.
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

1. **Create Your Store Owner Account:** Enter your store details and set a password to initialize your local workspace.
2. **Connect Your AI Brain (Settings ➔ AI Brain & Models):** Choose a Cloud API or Local AI provider (such as Ollama or LM Studio), paste your API key, test the connection, and save.
3. **Add Products & Prices:** Open **Inventory & Pricing** to add items, prices, and product images, then click **Sync Catalog**.
4. **Connect Messaging Channels (Settings ➔ Profile & Channels):** Enable **LINE OA** or **Facebook**, paste your channel credentials, save, and copy the Webhook URL into your platform settings.

---

## <img src="docs/icons/message-circle.svg" width="20" height="20" align="absmiddle" alt="" /> Upgrade / Partner Program / Contact

Need 2+ shops, multi-staff roles (RBAC), 20+ extra channels (Shopee, TikTok Shop, Lazada, WhatsApp, etc.), AI Knowledge Hub, Deep Analytics, or to submit a Partner Flow (15%/month share):
- **Contact Email:** [`omniflow.dev2026@gmail.com`](mailto:omniflow.dev2026@gmail.com)
