# KLOAKD

See, navigate, and extract from any website on earth. Autonomously.

7 specialized modules. Self-hosted AI. Zero per-token costs. One API.

- 📖 [Documentation](https://docs.kloakd.dev)
- 🚀 [Get Started](https://docs.kloakd.dev/docs/quickstart)
- 🐍 [Python SDK](https://github.com/kloakd/kloakd-sdk-python)
- 📦 [TypeScript SDK](https://github.com/kloakd/kloakd-sdk-js)
- 🔵 [Go SDK](https://github.com/kloakd/kloakd-go)
- ☕ [Java SDK](https://github.com/kloakd/kloakd-sdk-java)
- 🔗 [Website](https://kloakd.dev)

---

### The problem

You need data from a website. Sounds simple. Then you hit Cloudflare. Then a login wall. Then an SPA that renders nothing without JavaScript. Then infinite scroll. Then your selectors break because the site redesigned overnight.

You've now spent 3 weeks building a scraper for one site. You have 200 more to go.

### What KLOAKD does

KLOAKD is autonomous web intelligence infrastructure. Point it at any URL - it figures out the rest.

```python
from kloakd import Kloakd

client = Kloakd(api_key="sk-live-...", organization_id="your-org-id")

# Bypass anti-bot protection automatically
page = client.evadr.fetch("https://any-protected-site.com")
# → Detects Cloudflare, rotates TLS fingerprint, passes challenge. You see: HTML.

# Map an entire site in seconds
site = client.webgrph.crawl("https://example.com", max_depth=3)
# → 247 pages discovered, hierarchy tree built, API endpoints identified.

# Extract structured data — no selectors needed
data = client.kolektr.page("https://example.com/products")
# → 1,200 records extracted. Schema inferred. JSON returned.

print(data.records[0])
# {"name": "Widget Pro", "price": 29.99, "rating": 4.8, "in_stock": true}
```

That's 6 lines. No Puppeteer. No Playwright. No CSS selectors. No XPath. No maintenance.

---

### 7 modules, one platform

| Module | What it does | What you'd otherwise build yourself |
|--------|-------------|-------------------------------------|
| **Evadr** | Anti-bot bypass | 50+ evasion techniques, TLS fingerprint rotation, CAPTCHA solving, proxy chaining. Handles Cloudflare, AWS WAF, Akamai, DataDome, PerimeterX, and more. |
| **Webgrph** | Site discovery | Concurrent BFS crawler with depth-balanced budgeting. Maps full site hierarchy in seconds. Streams progress via SSE. |
| **Skanyr** | API discovery | 22 protocol detectors find REST, GraphQL, WebSocket, gRPC, tRPC, and 16 other API patterns — passively, from network traffic. No active probing. |
| **Nexus** | Strategy engine | 6-layer cognitive architecture (Rust): Perception → Reasoning → Synthesis → Verification → Execution → Knowledge. Decides *how* to extract before touching the page. |
| **Parlyr** | Conversational NLP | "Extract all product prices from this page" → it understands, strategizes, and executes. 3-tier intent resolution in <500ms. |
| **Fetchyr** | RPA & authentication | OAuth2, SAML, SSO with 9 providers, MFA handling (TOTP, SMS, push), form automation, session management. Gets you past any login. |
| **Kolektr** | Data extraction | 45-pattern extraction taxonomy. Self-healing selectors that survive site redesigns. Batch operations. Deduplication. Structured JSON output. |

Every module works standalone. Chain them for complex workflows:

```python
# Login → discover → extract: 4 lines
session = client.fetchyr.login(url, user_field, pass_field, username, password)
site = client.webgrph.crawl(url, session_artifact_id=session.artifact_id)
apis = client.skanyr.discover(url, site_hierarchy_artifact_id=site.artifact_id)
data = client.kolektr.page(url, api_map_artifact_id=apis.artifact_id)
```

---

### Why engineers choose KLOAKD

**Self-healing extraction.** Selectors break when sites change. KLOAKD's evolution engine detects breakage, repairs selectors, and learns from corrections — automatically. No 3am PagerDuty alerts because a CSS class changed.

**Cognitive strategy engine.** Not just "fetch and parse." A 6-layer Rust engine analyzes the page (Perception), reasons about the best extraction approach (Reasoning), generates extraction code (Synthesis), formally verifies it won't break (Verification), executes it (Execution), and remembers what worked (Knowledge). This is how you handle 95%+ of the web without per-site configuration.

**50+ anti-bot evasion techniques.** TLS fingerprint matching (JA4), browser integrity bypassing, behavioral simulation (mouse, typing, scrolling patterns), network fingerprint protection, honeypot detection, challenge solving (Turnstile, PoW, Press & Hold), proxy rotation with geo-targeting, and more. The 5-tier fetch chain escalates automatically until it gets through.

**Self-hosted AI. Zero external costs.** Runs on Mistral 7B via Ollama. No OpenAI bills. No Anthropic bills. No per-token pricing. No data leaving your infrastructure. Your queries, your models, your hardware.

**Everything behind auth.** SAML, OAuth2, SSO with 9 identity providers, 5 MFA methods (TOTP, SMS, email, push, backup codes), cookie session management, form automation with visual recognition. If a human can log in, KLOAKD can too.

**Real-time visibility.** SSE-streamed pipeline events show exactly what's happening: "Connecting → Analyzing site structure → Detected React SPA → Bypassing Cloudflare (Tier 2) → Extracting 247 records..." Not a spinner. A narrated experience.

---

### Install in 60 seconds

**Python**
```bash
pip install kloakd-sdk
```

**TypeScript / JavaScript**
```bash
npm install kloakd-sdk
```

**Go**
```bash
go get github.com/kloakd-dev/kloakd-go
```

**Java**
```xml
<dependency>
  <groupId>dev.kloakd</groupId>
  <artifactId>kloakd-sdk</artifactId>
  <version>0.1.0</version>
</dependency>
```

---

### Architecture

```
Your Code (SDK)
    │
    ▼
api.kloakd.dev ──── Gateway (auth → entitlement → rate limit → metering)
    │
    ├── Evadr       Anti-bot intelligence
    ├── Webgrph     Site structure mapping  
    ├── Skanyr      API discovery (22 detectors)
    ├── Nexus       Cognitive strategy engine (Rust, 6 layers)
    ├── Parlyr      Conversational NLP (3-tier intent resolution)
    ├── Fetchyr     RPA & authentication (9 SSO providers, 5 MFA methods)
    ├── Kolektr     Structured extraction (45 patterns, self-healing)
    └── kloakd      Kernel fetch engine (invisible, powers everything)
```

**551,000+ lines of code.** Python backend. React dashboard. Rust strategy engine. Not a wrapper around someone else's API — the intelligence runs on your infrastructure.

---

### SDKs

| Language | Package | Docs |
|----------|---------|------|
| Python | [`kloakd-sdk`](https://pypi.org/project/kloakd-sdk/) | [Python Guide](https://docs.kloakd.dev/docs/sdk-python) |
| TypeScript | [`kloakd-sdk`](https://www.npmjs.com/package/kloakd-sdk) | [TypeScript Guide](https://docs.kloakd.dev/docs/sdk-typescript) |
| Go | [`kloakd-go`](https://pkg.go.dev/github.com/kloakd-dev/kloakd-go) | [Go Guide](https://docs.kloakd.dev/docs/sdk-go) |
| Java | [`kloakd-sdk`](https://central.sonatype.com/artifact/dev.kloakd/kloakd-sdk) | [Java Guide](https://docs.kloakd.dev/docs/sdk-java) |

---

### By the numbers

| Metric | Value |
|--------|-------|
| Anti-bot evasion techniques | 50+ |
| API protocol detectors | 22 |
| Extraction patterns | 45 across 6 families |
| SSO identity providers | 9 |
| MFA methods supported | 5 |
| Strategy engine layers | 6 (Rust) |
| ML/AI classes | 718+ |
| Lines of code | 551,865 |
| External AI dependency | **Zero** |

---

### Links

- **Documentation** — [docs.kloakd.dev](https://docs.kloakd.dev)
- **API Reference** — [docs.kloakd.dev/api-reference](https://docs.kloakd.dev/api-reference)
- **Quickstart** — [docs.kloakd.dev/docs/quickstart](https://docs.kloakd.dev/docs/quickstart)
- **Website** — [kloakd.dev](https://kloakd.dev)

---

<p align="center">
  <strong>Stop building scrapers. Start extracting data.</strong>
</p>
