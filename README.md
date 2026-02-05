# 🔬 KRISTAL PATHFINDER — Disease Gap Intelligence

**Free AI-powered research gap scanner for scientists, researchers, and clinicians.**

Built by **Mullair Jeudi MD** · [Kristal Labs](https://kristallabs.carrd.co)

> *"Helping researchers find gaps and cures."*

---

## 🧬 What Is This?

Every disease has blind spots — areas where the science is thin, underfunded, or overlooked. Kristal Pathfinder finds them.

This project includes two things:

| Component | Description |
|-----------|-------------|
| **🔬 Pathfinder Tool** | Interactive HTML tool — open it, scan any disease, get a gap report |
| **🤖 Pathfinder Daemon** | 24/7 autopilot that scans 12 diseases and publishes free reports to Dev.to |

Both are **100% free**. No login, no paywall, no tracking.

---

## 🔬 The Tool — For Researchers

### What It Does
- Select a disease → AI scans PubMed + ClinicalTrials.gov → identifies research gaps
- Returns structured reports with gap severity, existing evidence, and suggested directions
- Single HTML file — no installation, runs in any browser

### How to Use
1. Download **`Kristal_Pathfinder_v2.html`**
2. Double-click to open in any browser
3. Enter your Claude API key ([get one free](https://console.anthropic.com))
4. Select a disease and scan

### Live Version
> 🔗 **[Use it now](https://kristal-labs--mullairj.repl.co)** *(hosted on Replit)*

---

## 🤖 The Daemon — Autopilot Research Reports

The daemon runs 24/7 on Replit, automatically scanning diseases and publishing public reports.

### 12 Diseases in Rotation
1. Schizophrenia
2. Alzheimer's disease
3. Amyotrophic lateral sclerosis (ALS)
4. Parkinson's disease
5. Treatment-resistant depression
6. Multiple sclerosis
7. Systemic lupus erythematosus
8. Post-acute sequelae SARS-CoV-2 (Long COVID)
9. Huntington disease
10. Bipolar disorder
11. Autism spectrum disorder
12. Pancreatic ductal adenocarcinoma

One disease per week. After 12 weeks, it restarts with fresh data.

### Deploy Your Own (15 minutes)
See **[daemon/README.md](daemon/)** for full deployment instructions. Everything is free:

| Service | Cost |
|---------|------|
| PubMed API | Free |
| ClinicalTrials.gov API | Free |
| Dev.to API | Free |
| Replit hosting | Free |
| UptimeRobot monitoring | Free |
| **Total** | **$0/month** |

---

## 🎯 Who This Is For

- **Researchers** looking for meaningful gaps to investigate
- **PhD students** searching for thesis topics with real impact
- **Clinicians** curious about where their field needs more evidence
- **Grant writers** identifying underfunded research areas
- **Science journalists** finding stories about overlooked diseases
- **Developers** who want to fork this and add new diseases or data sources

---

## 📊 Example Output

Each scan produces:
- **Gap identification** — What's missing in the literature
- **Severity rating** — How critical each gap is
- **Existing evidence** — What we know so far
- **Suggested directions** — Where research should go next
- **Trial landscape** — Active and recruiting clinical trials

---

## 📁 Repository Structure

```
kristal-pathfinder/
├── Kristal_Pathfinder_v2.html    ← The tool (open in browser)
├── LICENSE                        ← MIT License
├── README.md                      ← You're here
└── daemon/                        ← 24/7 autopilot
    ├── index.js                   ← Main daemon (Express server)
    ├── scanner.js                 ← PubMed + ClinicalTrials scanner
    ├── platforms/
    │   └── devto.js               ← Dev.to publisher
    ├── package.json
    ├── .replit
    └── replit.nix
```

---

## 🛠️ Technical Details

### The Tool
- **Single-file architecture** — One HTML file, no build step, no dependencies
- **Client-side AI** — Your API key stays in your browser, never sent to any server
- **Claude AI powered** — Uses Anthropic's Claude for intelligent gap analysis
- **Privacy-first** — No data collection, no analytics, no cookies

### The Daemon
- **Hardened security** — API key authentication, circuit breaker, duplicate detection
- **Persistent state** — Replit DB survives container restarts
- **Self-healing** — UptimeRobot keeps it alive 24/7
- **Validated output** — Reports must pass length, content, and structure checks before posting

---

## 🤝 Contributing

Contributions welcome:
- **Add diseases** — Extend the rotation with new conditions
- **Improve analysis** — Make the gap detection sharper
- **Add data sources** — Connect to WHO, FDA, EMA databases
- **Add platforms** — Publish to OSF, ResearchGate, PubMed Commons
- **Translate** — Make the tool accessible in other languages

To contribute:
1. Fork this repository
2. Make your changes
3. Submit a pull request

---

## 📖 Citation

If you use Kristal Pathfinder in your research, please cite:

```
Jeudi, M. (2025). Kristal Pathfinder: AI-Powered Disease Research Gap Intelligence.
Kristal Labs. https://github.com/YOUR_USERNAME/kristal-pathfinder
```

DOI via Zenodo: *(coming soon — will be added after GitHub release)*

---

## 📄 License

**MIT License** — Free to use, modify, and distribute. See [LICENSE](LICENSE).

---

## 🌟 The Vision

```
Daemon posts gap report →
Researchers find it via Google →
They discover the free tool →
They scan diseases we couldn't →
One of them might find the cure
```

---

## 💰 Total Cost to Run Everything

| Component | Monthly Cost |
|-----------|-------------|
| Pathfinder Tool | $0 (static HTML) |
| Pathfinder Daemon | $0 (free APIs + free hosting) |
| Monitoring | $0 (UptimeRobot free) |
| **Total** | **$0** |

---

**Built with care by Mullair Jeudi MD · Kristal Labs**

*Named for Kristal. Built for everyone who deserves a cure.* ⭐
