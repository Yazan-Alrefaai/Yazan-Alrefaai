# Yazan Alrefaai

Software engineer. I build **bilingual (English / Arabic, full RTL) web applications**, native
desktop apps, and tooling around LLM security.

Most of what I ship has to read naturally in two languages and mirror cleanly under `dir="rtl"`.
That constraint drives a lot of my decisions — content modelled as `{ en, ar }` pairs rather than
translation files bolted on late, logical CSS properties instead of `left`/`right`, and both
languages emitted as real crawlable URLs rather than a client-side text swap.

**Portfolio:** [yazanalrefaai.com](https://www.yazanalrefaai.com/en/)

---

## Tools I reach for

| | |
| --- | --- |
| **Web** | TypeScript, Next.js 16 (App Router), React 19, Tailwind CSS 4, Framer Motion |
| **3D / graphics** | Three.js, React Three Fiber, WebGL — procedural geometry, no downloaded models |
| **Backend** | PHP, Laravel, Blade, SQLite |
| **Native desktop** | Swift + AppKit (macOS), C# + WPF / .NET 8 (Windows) |
| **Python** | Security research, benchmarking, Streamlit |
| **Practice** | Static export & GitHub Actions deploys, strict TypeScript, i18n / RTL, accessibility |

---

## Selected work

### [injection-guard](https://github.com/Yazan-Alrefaai/injection-guard)
A three-layer defence against **indirect prompt injection** in LLM-integrated apps — Unicode/HTML
sanitising, a 28-pattern heuristic bank covering *both* English and Arabic, and spotlighting of
untrusted content before it reaches the model. Scored 95% accuracy / 96.3% F1 with zero false
positives on a 20-payload corpus. Group security research project, UAE University.
`Python` · `Streamlit` · `Ollama`

### [smokey-desktop-pet](https://github.com/Yazan-Alrefaai/smokey-desktop-pet)
A desktop cat written twice, natively: Swift/AppKit on macOS and C#/WPF on Windows. Walks, naps,
climbs your screen edges and the borders of real application windows, and can be picked up and
dropped with gravity. All artwork is procedural vector drawing — no image assets. Runs fully
offline: no account, no API, no telemetry.
`Swift` · `AppKit` · `C#` · `WPF` · `GitHub Actions CI`

### [Mozaic](https://github.com/Yazan-Alrefaai/Mozaic) · [live](https://yazan-alrefaai.github.io/Mozaic/)
Bilingual brand and menu site for a coffee shop in Al-Shaalan, Damascus. WebGL mosaic hero, static
export to GitHub Pages, every string a translated pair, photography pre-encoded and the originals
deliberately kept out of the repo.
`Next.js` · `React Three Fiber` · `Tailwind`

### [tailor](https://github.com/Yazan-Alrefaai/tailor) · [live](https://yazan-alrefaai.github.io/tailor/)
Bilingual site for a bespoke tailor, built around a **procedural Three.js suit configurator** —
the garment is generated in code rather than loaded from a model file.
`Next.js` · `Three.js` · `Framer Motion`

### [mudun-al-baher](https://github.com/Yazan-Alrefaai/mudun-al-baher) · [live](https://yazan-alrefaai.github.io/mudun-al-baher/)
Arabic-first single-page restaurant site with an English toggle and procedural 3D fish.
`Next.js` · `React Three Fiber` · `RTL`

### [inventory-system](https://github.com/Yazan-Alrefaai/inventory-system)
Inventory, sales and accounting system built for a shop that actually runs on it. Handles the full
cycle — receiving stock, cash and credit sales, partial payments, debt balances, expenses, daily
profit — in **USD and SYP side by side**, behind an Arabic RTL interface designed for
non-technical staff. SQLite by choice, so there is no database server to maintain.
`Laravel` · `PHP 8.3` · `Blade` · `SQLite`

---

## Reach me

- **Portfolio** — [yazanalrefaai.com](https://www.yazanalrefaai.com/en/)
- **Email** — [alrefaai37@gmail.com](mailto:alrefaai37@gmail.com)
- **Location** — Damascus, Syria
