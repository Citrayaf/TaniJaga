# TaniJaga 🌾

**The incentivized cost ledger that pays Indonesian farmers to know their break-even price.**

Farmers photograph their farm receipts and earn a micro-cash reward for each valid upload. AI reads and audits every receipt, sorts the expense, and keeps a live break-even price per kilogram, building a credit-ready ledger along the way.

[![Python 3.10+](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat&logo=python&logoColor=white)](https://python.org)
[![Next.js 16](https://img.shields.io/badge/Next.js-16-black?style=flat&logo=next.js&logoColor=white)](https://nextjs.org)
[![Gemini Vision](https://img.shields.io/badge/AI-Gemini%20Vision-4285F4?style=flat&logo=google&logoColor=white)](https://ai.google.dev)
[![ElevenLabs TTS](https://img.shields.io/badge/Audio-ElevenLabs-black?style=flat&logo=elevenlabs&logoColor=white)](https://elevenlabs.io)
[![Supabase](https://img.shields.io/badge/Database-Supabase-3ECF8E?style=flat&logo=supabase&logoColor=white)](https://supabase.com)
[![Netlify](https://img.shields.io/badge/Deploy-Netlify-00C7B7?style=flat&logo=netlify&logoColor=white)](https://netlify.com)

---

## 🏆 Hackathon entry

This project is our entry to the **Forward AI in Business Hackathon** (University of Melbourne, 10–14 September 2026).

| | |
|---|---|
| **Primary track** | Track 3: Solve a Business Problem |
| **Special track** | Built With ElevenLabs |
| **Team** | Team TaniJaga: Muhammad Rayes Fitra Gifari, Citra Yasin Akbar Fadhlika, Muhammad Faiq Aurelio, Ayu Asfihani, Dawin Gunawan |
| **Live demo** | https://tanijogo.onrender.com/ |
| **Demo video (3–5 min)** | https://youtu.be/1NO2LqWhtUk |
| **Pitch deck** | [Pitch Deck](https://github.com/Citrayaf/TaniJaga/blob/main/deck/TaniJaga_Pitch_Deck_MBG.pdf) |

This repository is a fork of [Muhammad Rayes Fitra Gifari's repository](https://github.com/oejanggg/tanijogo), which holds the original commit history.

---

## 📌 Project overview

Getting smallholder farmers to keep consistent expense records is one of ag-tech's biggest hurdles. Most farmers know the market price but not their own production cost, so when a buyer asks *"How much are your chillies?"* the answer is a guess.

**TaniJaga (Farmer's Cost Ledger)** gives farmers a simple reason to record every cost: instant micro-cash rewards when they snap photos of agricultural receipts right at the farmgate. In return, the system:

- transcribes handwritten Indonesian receipts with **Gemini** vision;
- detects duplicates and tampering;
- categorizes expenses as `COGS`, `OPEX` or `CAPEX`;
- computes the true **Break-Even Point (BEP) per kg** for **corn, chili and rice**;
- generates spoken English audio briefings with **ElevenLabs**;
- compiles an AI-audited **KUR credit report** for lenders. KUR (*Kredit Usaha Rakyat*) is Indonesia's government-subsidised small-business loan scheme.

Comprehensive documentation is in [`docs/comprehensive_guide.md`](docs/comprehensive_guide.md).

### Why it matters

- Indonesia's Ministry of Finance reports that **77.5% of MSMEs have no financial statements** ([source](https://djpb.kemenkeu.go.id/kppn/solok/id/data-publikasi/artikel/3349-pentingnya-laporan-keuangan-bagi-umkm.html)).
- Prices below break-even are a recurring pattern. In January 2026, chili farmgate prices in parts of Java and Sumatra fell from about Rp 35,000/kg to about Rp 9,500/kg (Solopos / Espos.id). A farmer who does not know their break-even cannot tell a fair offer from a loss.
- A feasibility study of 100 large red chili farmers in Karanganyar Regency, Central Java, found an average break-even of about Rp 9,907/kg. Farmers' own costs vary widely, which is why each farmer needs their own number.
- Without a verifiable transaction history, farmers struggle to get formal credit. Our pitch cites BPS's 2023 agricultural census: about 17.3 million of Indonesia's 27.8 million farmers (62%) are smallholders with no verifiable transaction history.

### The loop

1. **Snap & Earn.** Photograph any farm cost receipt (seed, fertilizer, fuel, wages).
2. **Verify & Classify.** Vision AI checks quality and originality, then sorts the expense.
3. **Know Your Floor.** Every logged cost updates a live break-even price per kg and a report the farmer can show a buyer or a bank.

---

## 🌟 Key features

### 1. Multi-commodity cost engine and Bapanas price benchmarks

| Crop | Standard yield | BEP benchmark | Bapanas market price |
|---|---|---|---|
| 🌽 Corn (Jagung) | 5,000 kg/ha | Rp 3,250/kg | Rp 5,500/kg |
| 🌶️ Chili (Cabai Merah) | 1,200 kg/ha | Rp 23,200/kg | Rp 32,000/kg |
| 🌾 Rice (Padi) | 5,500 kg/ha | Rp 4,500/kg | Rp 6,800/kg |

The user's commodity selection persists across navigation, so yield baselines and calculations stay crop-specific.

### 2. Multimodal AI receipt audit (Gemini)
- Transcribes handwritten receipts, store stamps and wrinkled paper.
- Dual-layer audit: image quality (1–10), duplicate submissions, and agricultural price anomalies.
- Categorizes line items (Fertilizer, Seeds, Agrochemicals, Labor, Fuel).

### 3. Spoken audio briefings (ElevenLabs)
- Turns financial metrics into short spoken English briefings for farmers.
- Advises whether current purchases keep a healthy margin against live Bapanas market prices.

### 4. KUR credit statement and financial recap
- Summarizes gross revenue, operating expenses and net farm income.
- Breaks down inputs by category and top suppliers.
- Exports a credit report tailored for agricultural lenders such as Bank BRI.

### 5. Multi-tenancy and offline persistence
- Supabase Row Level Security (RLS) isolates each farmer's data.
- Browser local storage lets farmers in low-connectivity areas browse receipts and record harvest data offline.

---

## 🏗️ Architecture

```mermaid
flowchart TD
    subgraph Client["📱 Frontend (Next.js 16 / Netlify)"]
        UI["Mobile-First PWA<br/>Dashboard, Camera, Ledger & Reports"]
    end

    subgraph Intelligence["⚡ AI Intelligence API (FastAPI)"]
        OCR["🔍 Gemini Vision<br/>Dual-Layer Duplicate & Fraud Audit"]
        MATH["📊 Financial Engine<br/>Commodity BEP Calculation & Rewards"]
        TTS["🎙️ ElevenLabs TTS<br/>Spoken English Audio Brief"]
    end

    subgraph Storage["🗄️ Database & Auth (Supabase)"]
        AUTH["🔐 Supabase Auth<br/>User Profiles & Session Isolation"]
        DB["🗃️ PostgreSQL + RLS<br/>Receipts, Farmer Ledger, Harvest Data"]
    end

    UI -->|1. Upload Receipt Photo| OCR
    OCR -->|2. Line Items & Metadata| MATH
    MATH -->|3. Audio Script| TTS
    MATH -->|4. User-Scoped Insert| DB
    UI -->|5. Sign In / Read Ledger| AUTH
    AUTH -->|6. RLS Filtered Data| UI
```

---

## 🗂️ Repository structure

```text
.
├── backend/                          # Python financial intelligence backend
│   ├── api.py                        # FastAPI endpoints (/audit, /audit-batch, /health, /audio)
│   ├── ocr_pipeline.py               # Gemini vision receipt analysis & extraction
│   ├── financial_engine.py           # Multi-commodity BEP math & micro-rewards
│   ├── voice.py                      # ElevenLabs speech synthesis
│   ├── db.py                         # Supabase database client & helpers
│   └── schemas.py                    # Pydantic data contracts
├── frontend/                         # Next.js 16 web application
│   ├── app/                          # Next.js App Router
│   │   ├── page.tsx                  # Splash landing page & auth redirect
│   │   ├── login/ & signup/          # Authentication & profiles
│   │   ├── home/                     # Dashboard, wallet & photo audit trigger
│   │   ├── verdict/                  # AI audit result & audio playback
│   │   ├── confirm/                  # Manual edit keypad & category classifier
│   │   ├── receipts/                 # Monthly ledger with voice transcripts
│   │   ├── harvest/                  # Seasonal yield & crop-specific BEP calculator
│   │   └── report/                   # KUR credit report & recap
│   ├── lib/                          # Supabase client, ledger storage & hooks
│   ├── public/                       # Static assets & Netlify _redirects
│   ├── Dockerfile                    # Multi-stage frontend Dockerfile
│   └── netlify.toml                  # Netlify build & routing configuration
├── benchmarks/                       # Evaluation suite & benchmark data
│   ├── synthetic_dataset/            # 50-receipt synthetic evaluation dataset
│   ├── scripts/                      # batch_audit_50.py & dataset generators
│   ├── Test_Code.ipynb               # Prototyping notebook
│   └── README.md                     # Benchmark documentation & test instructions
├── docs/                             # Architecture & detailed guides
│   ├── comprehensive_guide.md        # Complete application handbook
│   ├── architecture.md               # Technical architecture & data flow
│   ├── supabase_migration.sql        # Database schema with RLS policies
│   └── pitch_and_demo_script.md      # Pitch & demonstration outline
├── DEPLOYMENT.md                     # Production deployment guide (Netlify / Render / Docker)
├── Dockerfile                        # Backend production container
├── docker-compose.yml                # Full-stack local orchestration
├── requirements.txt                  # Python dependencies
└── schema.sql                        # Master Supabase database schema
```

---

## 🚀 Quick start

### Prerequisites
- Python 3.10+
- Node.js 18+ and npm
- A Google Gemini API key
- (Optional) an ElevenLabs API key and Supabase project credentials

Set your keys as environment variables (see [`DEPLOYMENT.md`](DEPLOYMENT.md)). **Never commit real keys or `.env` files.**

### 1. Start the Python backend
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn backend.api:app --reload --port 8000
```
The API runs at `http://localhost:8000` (health check: `/health`).

### 2. Start the Next.js frontend
```bash
cd frontend
npm install
npm run dev
```
The web app runs at `http://localhost:3000`.

### 3. Full stack with Docker Compose
```bash
docker compose up --build
```

---

## 🧪 Evaluation and benchmarks

We check receipt reading, duplicate rejection and financial logic against a 50-receipt synthetic dataset:

```bash
python benchmarks/scripts/batch_audit_50.py
```

| Metric | Result |
|---|---|
| Expense-classification accuracy | [fill in from the script output] |
| Duplicate / tamper detection recall | [fill in from the script output] |

See [`benchmarks/README.md`](benchmarks/README.md) for the methodology.

---

## 🌐 Production deployment

- **Frontend on Netlify:** configured in [`frontend/netlify.toml`](frontend/netlify.toml) with edge redirects.
- **Backend on Render, Railway or Docker:** configured in [`render.yaml`](render.yaml) and [`Dockerfile`](Dockerfile).
- Full setup instructions are in [`DEPLOYMENT.md`](DEPLOYMENT.md).

---

## 🗺️ Roadmap

1. **Pilot** the receipt-upload flow with one or two Gapoktan farmer cooperatives in Karanganyar, Central Java.
2. **Prove** it across a full harvest cycle: receipts logged, cash disbursed, break-even accuracy, and published classification and fraud-detection benchmarks.
3. **Partner** with lenders by packaging the ledger as a credit-scoring data layer for KUR loan officers (for example Bank BRI and Mandiri), and as a data feed for agri buyers.
4. **Scale** beyond chili, corn and rice to other high-value, high-volatility commodities.

## ⚠️ Limitations

- Built during a hackathon as a prototype. [State whether cash rewards in the demo are simulated or real.]
- The KUR report is AI-audited but has not been reviewed or accepted by any lender.
- Break-even results depend on the quality of the receipts and the yield the farmer enters. The crop benchmarks above are standard assumptions, not guarantees for any one farm.
- The 50-receipt benchmark is synthetic and does not replace testing on real farm receipts.
- Market and impact figures in the pitch are team estimates from public sources, not official census counts.

## 🤖 AI use declaration

TaniJaga uses AI as part of the product: Gemini for receipt vision and classification, and ElevenLabs for voice. [Add any AI tools used while building the code and writing the documentation, and what they were used for.]

## 👥 Team

Team TaniJaga: [Name 1], [Name 2], [Name 3], [Name 4]. [Add each person's role.]

## 📄 License

<!-- Choose a license with your teammates and add a LICENSE file. -->
To be added.
