# Sheet Image Generator — Bulk Personalized Graphics Automation

**Sheet Image Generator** is a full-stack **Next.js 15 & TypeScript** application that automates bulk creation of personalized graphics—such as event certificates, ID cards, passes, and invitations—directly from **Google Sheets** records.

🔗 **Live App:** *(Add your Vercel URL here)*

---

## 🏗️ System Architecture

```mermaid
flowchart LR
    UI[Next.js App Router UI] -->|Sheet URL| Route[Next.js Server API Route]
    Route -->|Extract & Validate Sheet ID| Sheets[Google Sheets API v4]
    Sheets -->|Structured Row Records| Route
    Route -->|Sanitized JSON Payload| UI
    UI -->|Dynamic Canvas / Template Engine| Output[Personalized Bulk Images]
```

---

## 🧠 Engineering Highlights & Trade-offs
* **Zero-Exposure API Security:** Routes all Google Sheets API requests through server-side **Next.js API Routes**, keeping API credentials completely off the client bundle while avoiding the overhead of a standalone backend service.
* **Resilient URL & Schema Validation:** Parses varying Google Sheets URL formats to extract spreadsheet IDs and validates row/header structures before rendering, preventing broken templates on malformed or empty cells.
* **Client-Side Bulk Rendering Pipeline:** Maps validated spreadsheet rows onto customizable templates with live record previews so users can verify alignment and text overflow before generating assets.

---

## ✨ Core Features
* **Direct Google Sheets Integration:** Paste any accessible Google Sheets URL to fetch and parse tabular records automatically.
* **Interactive Record Preview:** Inspect, verify, and manage parsed spreadsheet entries in a responsive table/card view prior to generation.
* **Automated Bulk Generation:** Dynamically populates text fields across templates for certificates, ID badges, invitations, and promotional banners.
* **Serverless Deployment:** Built on Next.js 15 App Router for single-click deployment on Vercel.

---

## 🛠️ Tech Stack
* **Framework:** Next.js 15 (App Router), React, TypeScript
* **Styling:** CSS Modules
* **Backend / API Layer:** Next.js API Routes, Google Sheets API v4
* **Deployment:** Vercel

---

## ⚙️ Local Setup

### 1. Clone the repository
```bash
git clone https://github.com
cd sheet-image-generator
```

### 2. Install dependencies
```bash
npm install
```

### 3. Configure environment variables
Create a `.env.local` file in the root directory:
```env
GOOGLE_SHEETS_API_KEY=your_google_cloud_api_key
```

### 4. Run the development server
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 🗺️ Roadmap
* [ ] One-click `.zip` archive download for batch-generated PNG/PDF files
* [ ] Drag-and-drop custom template upload with visual coordinate mapping
* [ ] QR code and dynamic barcode field injection per row

---

## 👨‍💻 Author
**Priyanshu Kumar Pandey**  
[GitHub](https://github.com) • [LinkedIn](https://linkedin.com)

