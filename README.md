# MedVision AI

### An Intelligent Chest X-Ray Analysis and Clinical Reporting System

MedVision AI is an **educational college mini project** built with React. It demonstrates how an AI-assisted medical imaging web application works: upload a chest X-ray image, run a simulated analysis, view the result with a confidence score, download a PDF report, and browse past analyses.

> **Disclaimer:** This application is an educational AI demonstration. Its results are not medical diagnoses and must not be used for clinical decisions. All predictions are simulated — no real AI model is used.

---

## Features

- **Home Dashboard** — project overview, statistics, recent activity feed.
- **X-Ray Upload** — drag-and-drop or browse upload (JPG/JPEG/PNG, max 5 MB) with live preview and validation.
- **AI Analysis** — step-by-step processing animation, simulated prediction with confidence percentage and plain-language explanation.
- **Results Dashboard** — full result view with a downloadable PDF report (generated with jsPDF).
- **Patient History** — previous demo records saved in browser localStorage, with view, download, and delete options.
- **About Project** — problem statement, objectives, technologies used, advantages, and future scope.
- Fully responsive design (desktop and mobile).

## Technologies Used

| Technology | Purpose |
|---|---|
| React.js (Vite) | User interface |
| TypeScript | Type-safe JavaScript |
| Tailwind CSS | Styling |
| Lucide React | Icons |
| jsPDF | PDF report generation |
| localStorage | Saving demo records in the browser |

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org) (version 18 or later)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/medvision-ai.git
cd medvision-ai

# 2. Install dependencies
npm install

# 3. Start the development server
npm run dev
```

Open the URL shown in the terminal (usually `http://localhost:5173`) in your browser.

### Building for Production

```bash
npm run build     # creates the dist/ folder
npm run preview   # serves the production build locally
```

## Project Structure

```
medvision-ai/
├── index.html                  # App entry HTML
├── package.json                # Dependencies and scripts
├── tailwind.config.js          # Tailwind theme (colors, fonts, animations)
├── vite.config.ts              # Vite configuration
└── src/
    ├── main.tsx                # React entry point
    ├── App.tsx                 # Page routing and shared state
    ├── types.ts                # Shared TypeScript types
    ├── components/
    │   ├── Navbar.tsx          # Top navigation bar
    │   ├── Footer.tsx          # Footer with disclaimer
    │   ├── StatCard.tsx        # Dashboard statistic card
    │   └── navConfig.ts        # Navigation page definitions
    ├── lib/
    │   ├── simulation.ts       # Simulated AI prediction (swap point for a real model)
    │   ├── storage.ts          # localStorage helpers for records and activity
    │   └── pdf.ts              # PDF report generator
    └── pages/
        ├── HomePage.tsx        # Dashboard
        ├── UploadPage.tsx      # X-ray upload with drag-and-drop
        ├── AnalysisPage.tsx    # Analysis progress and demo result
        ├── ResultsPage.tsx     # Result details + PDF download
        ├── HistoryPage.tsx     # Records table (view/delete)
        └── AboutPage.tsx       # Project documentation page
```

## Connecting a Real AI Model (Future Scope)

The simulated prediction lives in one function: `runSimulation()` in `src/lib/simulation.ts`. To integrate a real TensorFlow.js or ONNX chest X-ray classifier, replace that function so it returns the same shape:

```ts
{ category: string; confidence: number; summary: string }
```

No other part of the app needs to change.

## License

This project is created for educational purposes.
