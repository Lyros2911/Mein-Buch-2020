# CONTEXT.md — Vollstandiger Kontext fur KI-Assistenten

> **Lies das zuerst.** Diese Datei gibt dir den kompletten Hintergrund zu Gottfried Hammerl, Auryx AI, Austria Imperial Green Gold und der Entstehungsgeschichte von allem.

---

## Wer ist Gottfried Hammerl?

Gottfried ist Technologe, Grunder und Geschichtenerzahler aus der Steiermark, Osterreich. Er lebt in Seiersberg bei Graz. Im Jahr 2020 begann fur ihn ein personlicher Neustart: Trennung, Umzug, Reisen. Aus dieser Phase entstand alles, was heute Auryx AI und Austria Imperial ist.

### Kernwerte
- Unabhangigkeit
- Mobilitat
- Selbstbestimmung
- Kreative Freiheit

---

## Das Buch "2020"

Das Buch ist das Fundament der gesamten Geschichte. Es ist autobiografisch und beschreibt Gottfrieds Transformation durch **7 symbolische Reifenplatzer** — jeder steht fur einen Moment, in dem Druck und Richtungswechsel zusammentrafen.

Die 7 Reifenplatzer sind die 7 Kapitel des Buchs. Jeder Platzer ist real passiert und gleichzeitig eine Metapher fur einen Lebensumbruch.

Siehe: [chapters/](./chapters/) fur die einzelnen Kapitel.

---

## Die Unternehmen

### Auryx AI LLC — 100% Gottfried

Auryx ist kein Produkt. Auryx ist **das System, das Produkte aufbaut und international positioniert.**

- **Was Auryx tut:** Strategische Entwicklung, digitale Infrastruktur, KI-Automatisierung, internationales Scaling
- **Technologie:** Content Engine (Text, Bild, Video, Research, Voiceover), Dashboard, Onboarding, Revenue Tracking
- **Offizieller Technologiepartner der AIGG GmbH** mit 10% D2C-Nettoumsatz
- **Permanente Showcase-Rechte** an AIGG (uberlebt auch einen Exit)
- **Website:** auryx.ai / auryx.cloud

### AIGG GmbH — 50/50 Gottfried & Peter Kracksammer

Austria Imperial Green Gold ist Gottfrieds und Peters gemeinsames Unternehmen fur Premium-Export aus der Steiermark.

- **Stammkapital:** 35.000 EUR (Einzahlung: je 2.500 EUR)
- **Gesamtvertretung:** Beide gemeinsam
- **Produktlinien:**
  - **Kurbiskernol** ("Green Gold") — Maskottchen: **Kerni** (der Goldhuter)
  - **Kren** (Meerrettich) — Maskottchen: **Scharfer Rudi** (der Krieger)
  - **Krenpellets** — Nahrungserganzung fur Pferde & Kamele
- **Website:** austriaimperial.com
- **Dreisprachig:** Deutsch, Englisch, Arabisch

**WICHTIG: Auryx und AIGG sind zwei komplett getrennte Firmen mit unterschiedlichen Eigentuemern. AIGG ist der erste Kunde und Showcase von Auryx.**

---

## Revenue-Modell (vertraglich fixiert, unterschrieben 26.02.2026)

Der Revenue-Waterfall:
1. Vorleistungen zuruckfuhren (pro Periode)
2. Laufende Kosten decken
3. **Auryx AI: 10% vom D2C-Nettoumsatz** (Technologiepartner-Vergutung)
4. **Peter: 10% vom Export-Nettoumsatz** (bestehende Netzwerk-Kontakte, z.B. Saudi-Arabien)
5. **Rest: 50/50** zwischen Gottfried und Peter

### Budgetrahmen
- Bis 500 EUR: eigenstandig
- 500-3.000 EUR: mit Info an den anderen
- Ab 3.000 EUR: gemeinsame Entscheidung
- Dynamische Staffelung: bis 20k Monatsumsatz = 3k Budget; bis 100k = 10k; daruber = 5%

### Deadlock-Regelung
14 Tage intern, 30 Tage Mediation, symmetrischer Shoot-Out

---

## Rollenverteilung

| Person | Rolle |
|--------|-------|
| **Gottfried Hammerl** | Grunder Auryx (100%), Mitgrunder AIGG, operative Freiheit Content/Tech/Marketing/Tour |
| **Peter Kracksammer** | Mitgrunder AIGG, Export & Produkt, Behorden, Logistik, Saudi-Netzwerk, hat den Tesla S |

---

## Technologie-Stack

### Auryx Content Engine
- Turborepo Monorepo (TypeScript, Node.js 20+)
- Engine-API (Fastify) + Worker (BullMQ) + Redis
- Provider-System: Text (GPT-4o), Bild (DALL-E 3), Video (Veo 2), Research (Tavily + GPT-4o), Voiceover
- Footage-Pipeline: Google Drive -> FFmpeg Scene-Detection -> GPT-4o Vision -> Video-Assembly
- Airtable als CRM/Content-Datenbank
- Google Cloud Storage fur Assets

### Auryx Website
- Next.js 15, React 19, Tailwind CSS 4, TypeScript
- Stripe Integration, Revenue Dashboard
- Content Dashboard mit Engine-Integration
- Onboarding-Wizard (Firma, Maskottchen, Produkte, Video-Settings)

### AIGG Website
- Next.js 16, React 19, Tailwind CSS 4, TypeScript
- Stripe Shop mit Airtable Order Lifecycle
- Admin-Dashboard mit Revenue-Waterfall Visualisierung
- Attribution Tracking (UTM), Partner Commissions

### Infrastruktur
- VPS Server (145.223.80.78)
- Docker + Traefik (Reverse Proxy, Let's Encrypt TLS)
- n8n (Workflow-Automatisierung)

---

## Die Maskottchen

### Kerni — Der Goldhuter
- Produkt: Kurbiskernol (Green Gold)
- Charakter: Hutet das Gold der Steiermark
- Ursprunglich "Sageem" — ein Pferd auf einem Kurbisfeld
- Wird in KI-generierten Videos als aktiver Hauptcharakter eingesetzt

### Scharfer Rudi — Der Krieger
- Produkt: Kren (Meerrettich)
- Charakter: Kampferisch, scharf, direkt

---

## Die Promotion-Tour (geplant)

### Route
Graz -> Ungarn -> Rumanien -> Bulgarien -> Turkei -> Kurdistan -> Kuwait -> Saudi-Arabien (Riad & Jeddah) -> Jordanien -> Turkei -> Griechenland -> Albanien -> Kroatien -> Graz

### Eckdaten
- 6 Monate, 60 Stopps, durchschnittlich 3 Tage pro Ort
- Kustenorientiert, max. 200km pro Etappe
- Peter hat den Tesla S, Gottfried hat ein Wohnmobil
- 20-kW-Dieselgenerator, autarke Stromversorgung ab Istanbul

### Die drei Ebenen der Tour
1. **Produktprasentation:** Kurbiskernol, Kren, Krenpellets, Live-Verkostungen
2. **Storytelling:** Kerni als Maskottchen, Buch "2020" als Hintergrund, Tesla+Anhanger+Generator als Innovationssymbol
3. **Dokumentation:** Video-Doku der gesamten Route, Tesla-Leistungsdaten, Produktreaktionen, Kulturbegegnungen

### Kernbotschaft
> "Steirisches Green Gold trifft arabische Pferdekultur — Tradition trifft Elektromobilitat — Landwirtschaft trifft KI"

### Saudi-Arabien — Markteintritt (3 Phasen)
1. **Positionierung:** Premium europaische Qualitat, nachhaltig, regional, authentische Grunderstory
2. **Netzwerk:** Pferdehalter, Kamelfarmen, Premium-Lebensmittelhandel
3. **Auftritt:** Grosser Prasentationsstopp in Riad (3 Tage), Erholung & Content in Jeddah

---

## Nebenprojekt: DJ Lyros

- Lo-Fi, Drum & Bass, Instrumental — vollautomatisiert
- Suno, Google Sheets, Telegram-Bots, Playwright, n8n, Make
- Hat NICHTS mit Austria Imperial oder Auryx zu tun
- Ist Gottfrieds kreatives Ventil

---

## Videomaterial

- 121 DJI-Drohnenaufnahmen (OsmoPocket3), 14.67 GB, Mai 2025
- Material aus Reisen und Gesprachen (u.a. Saudi-Arabien)
- Wird fur Austria Imperial YouTube-Kanal und Footage-Pipeline genutzt
- AIGG nutzt eigenes Material + KI; Standard-Kunden nutzen 100% KI

---

## Timeline-Ubersicht

| Jahr | Meilenstein |
|------|-------------|
| 2020 | Personlicher Neustart, Trennung, Umzug nach Seiersberg, Reisen, Buch "2020" |
| 2021-2024 | Technologische Entwicklung, erste Projekte, Aufbau der Infrastruktur |
| 2025 | Austria Imperial Konzept, Drohnenaufnahmen, erste Produkt-Tests |
| 2026 Jan | AIGG GmbH Grundung, Peter Kracksammer als Partner |
| 2026 Feb 26 | Strukturvereinbarung unterschrieben, Revenue-Modell fixiert |
| 2026 (geplant) | Promotion-Tour, Saudi-Arabien Markteintritt, YouTube-Kanal |
