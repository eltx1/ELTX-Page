ELTX Landing — One-page HTML + JS (Cloudflare Pages)

1) Goal

Build a fast, single-page static site (no heavy frameworks) that:
	•	Looks and feels inspired by Shiba Inu (shib.io) and World Liberty Financial (WLFi) (bold hero, dark theme, elegant glow, strong CTAs).  ￼
	•	Embeds a DEX swap inside the page (like WLFi):
	•	Ethereum: Uniswap Swap Widget (or a minimal in-page mount).  ￼
	•	Solana: Jupiter Plugin/Widget (embed without redirects).  ￼
	•	Deploys to Cloudflare Pages with security headers via _headers.  ￼

Visual references only (do not copy assets): SHIB’s bold hero/sections and WLFi’s prominent CTA + “Trade” flow.  ￼

⸻

2) Chain & Token Links (use exactly as below)

Ethereum
	•	Token Address: 0x1D8c1B91956E85F7CB1f2753E6226b93e5101A6c
	•	Etherscan: https://etherscan.io/address/0x1D8c1B91956E85F7CB1f2753E6226b93e5101A6c
	•	Etherscanner: https://ethscanner.io/address/0x1d8c1b91956e85f7cb1f2753e6226b93e5101a6c

Add a Buy on Uniswap button and (if feasible) embed Uniswap Swap Widget targeting the token above. Docs: “Swap Widget”.  ￼

Solana
	•	Token (CA): HL2tm9Xp8yRNr5tSonu2HGn9JKzQrLeke4PTVBQyaCGC
	•	Jupiter Token Page: https://jup.ag/tokens/HL2tm9Xp8yRNr5tSonu2HGn9JKzQrLeke4PTVBQyaCGC
	•	Orca Pool: https://www.orca.so/pools/9JotmGt6n9Yzyww327CfYHWEXRzMnjJT2wRYWMRaA6Jd

Embed Jupiter Plugin/Widget for in-page swapping to/from this Sol token. Docs: Jupiter Plugin.  ￼

⸻

3) Deliverables (What to build)
	•	A single static page (index.html) with:
	•	Dark hero (full-viewport), animated subtle gradient/glow, bold headline, two CTAs:
	•	“Swap Now” (opens in-page DEX swap area)
	•	“View Treasury” (scrolls to treasury section)
	•	Badges under the hero: chain(s), token address(es) (copy-to-clipboard), and links to explorers.
	•	About / Token section (short bullets, no promises of returns).
	•	Treasury section: shows the public treasury address placeholder + links to explorers.
	•	Roadmap (mini): four cards (Q4 2025 → Q2 2026).
	•	FAQ: 6 concise Q&A (DEX usage, safety, distributions concept, region limits, etc.).
	•	Footer: social links (Twitter, Telegram, GitHub) + “Not investment advice” notice.
	•	In-page DEX Swap:
	•	Solana: Embed Jupiter Plugin widget/modal in a dedicated section (no redirect).  ￼
	•	Ethereum: Try an embedded Uniswap Swap Widget. If embedding isn’t viable in pure static HTML, implement a tiny mount (React+Widget only) or fall back to a “Trade on Uniswap” button with prefilled URL. Docs: Uniswap Swap Widget.  ￼
	•	Performance: No heavy libraries beyond what the embedded widgets strictly require. Aim for ≤ 300 KB total page weight (excluding widget bundles).

⸻

4) Tech & Structure

Static only (no build step by default).
Notes
	•	Keep everything lightweight; no build tool unless required for the Uniswap widget mount.
	•	If Uniswap widget needs React: isolate it to a small mount (the rest of the page stays framework-free).

⸻

5) UI Spec (high level)
	•	Theme: deep blue/black background (#0B0D12), high-contrast text (#E8ECF1), subtle neon/glow accents.
	•	Typography: bold display for hero; legible body.
	•	Motion: very subtle (respect prefers-reduced-motion).
	•	Layout: mobile-first; fluid grid; large tap targets; sticky header with “Swap Now”.

Inspiration
	•	SHIB: bold hero, simple sectioning.  ￼
	•	WLFi: strong CTA and “Trade” experience; emulate the sense of an embedded swap.  ￼

⸻

6) Embedded Swap — Implementation Notes
	•	Solana (Jupiter)
Use Jupiter Plugin/Widget. Requirements: add their script/init per docs; configure default input/output to ELTX’s Sol token; ensure wallet connect works with common Solana wallets.  ￼
	•	Ethereum (Uniswap)
Preferred: Uniswap Swap Widget (theme-customized to match site). If static constraints block it, add a tiny React mount just for the widget (CDN or minimal bundler). Fallback: a prominent “Trade on Uniswap” button with pre-filled token address. Docs: Uniswap widget.  ￼

⸻

7) Cloudflare Pages Deployment
	•	Repo: push this project to GitHub.
	•	Cloudflare Pages: Connect the repo → Build command: None → Output: /.
	•	Add a _headers file to set CSP, X-Content-Type-Options, Referrer-Policy, etc. (CF Pages supports _headers natively).  ￼
	•	Confirm headers in the browser Network tab after deploy.

⸻

8) SEO & Metadata
	•	Proper <title> and <meta name="description">.
	•	Open Graph/Twitter meta for sharing image.
	•	robots.txt allow on production domain only.
	•	sitemap.xml with the root page.

⸻

9) Acceptance Criteria
	•	Design: Dark, elegant, Shib/WLFi-inspired hero; polished CTAs; subtle glow.  ￼
	•	Embedded swap works in-page (Jupiter on Solana; Uniswap widget or button on Ethereum).  ￼
	•	All links present & correct (exact tokens + explorers listed above).
	•	Responsive (≥320px width), accessible (keyboard focus, contrast), and fast (Lighthouse ≥ 90 Perf/Access on Mobile).
	•	Deployed on Cloudflare Pages with _headers applying security headers.  ￼
	•	No secrets anywhere in the repo.

⸻

10) Tasks for Codex (Do exactly this)
	1.	Scaffold files/folders exactly as in Tech & Structure.
	2.	Build the hero and sections per UI Spec, default language EN + toggle to AR via /locales.
	3.	Add copy-to-clipboard buttons for both token addresses.
	4.	Implement Jupiter Plugin embed for Solana swapping (in-page).  ￼
	5.	Implement Uniswap Swap Widget (or minimal mount) for Ethereum; if not feasible, fall back to a Uniswap trade link button.  ￼
	6.	Wire all links provided in Chain & Token Links (as-is).
	7.	Add _headers with CSP and security headers suitable for static Pages (no inline scripts unless allowed by CSP).  ￼
	8.	Deploy to Cloudflare Pages (no build), verify headers, and share Lighthouse mobile screenshots hitting ≥90.

⸻

References
	•	Shiba Inu (visual style inspiration): shib.io (home/links).  ￼
	•	WLFi (CTA/“trade” experience inspiration): worldlibertyfinancial.com.  ￼
	•	Uniswap Swap Widget docs: docs + GitHub.  ￼
	•	Jupiter Plugin (Solana swap embed) docs.  ￼
	•	Cloudflare Pages _headers docs.  ￼

⸻

If you want, I can trim this further or add a short “brand tone & colors” table.
