# Offer A — Maximus Personal Shopper Enterprise (Tier A)

- **Pricing:** `$12,000–$20,000 USD` one-time setup
- **Optional Retainer:** `$1,500–$2,500/mo` (catalog expansion, seasonal SKU onboarding, & telemetry tuning)
- **Payment Terms:** `50%` upfront deposit via US ACH / Contra; `50%` on staging sign-off
- **Live Proof URL:** https://better-style-shop.vercel.app/fitting/

## Scope & Deliverables
1. **Deterministic Fit Truth Solver (`04_fit_truth_solver.py`):**
   - ISO 8559-1 anthropometric grading across `S–4XL` (`chest`, `waist`, `hip`, `shoulder`, `inseam`, `height`).
   - Exact garment-to-body clearance and stretch-ratio gates (`G_STRETCH`, `GG31_GWN`, `O7_COLLAR`) so recommendations are geometry-backed rather than guessed.
2. **AI Shopper Concierge (`05_maximus_concierge.py`):**
   - Guided fit-intent and size-confidence Q&A wired directly to deterministic solver outputs.
3. **60 FPS Live WebGL2 / R3F Fitting Stage:**
   - Real-time `S–4XL` body/size morphing with GLSL tension heatmap overlay for immediate visual fit inspection.
4. **Storefront Integration:**
   - Drop-in integration for Shopify / headless Next.js storefronts with zero impact on existing checkout flows.
