# 🌍 RDU Readers — Literary Passport 2026

An interactive, single-file web application for **RDU Readers Book Club** members to personalize, customize, and print their **2026 Literary Passport** ("Around the World in Books"). Built with zero-build React 18 (UMD), `html2canvas`, and `jsPDF` for fast loading across desktop and mobile browsers.

**Live App:** [https://dharashah29.github.io/RDU-readers-passport/](https://dharashah29.github.io/RDU-readers-passport/)

---

## ✨ What's New & Features

* **Member Personalization & Portrait Upload:**
  * Enter your name to automatically populate the gold-foil cover ("Issued to"), Page 2 credentials, and signature line.
  * Upload a **Passport Portrait** directly onto Page 2 with automatic vintage sepia styling.
* **Interactive Entry Stamps (Attendance Toggle):**
  * Click any stamp on Pages 3–4—or use the monthly pills in the control bar—to toggle months you didn't attend into *"Awaiting Entry"* placeholders (and restore them anytime).
  * Automatically recalculates your **Countries Visited** progress bar and Reading Log on Page 5.
* **5-Star Book Ratings & Auto-Favorite:**
  * Rate each book directly on Page 5 (`★☆☆☆☆` to `★★★★★`).
  * Your highest-rated book automatically populates the **"2026 Favorite"** field on Page 2.
* **Editable Reader's Notes:**
  * Click directly onto the lined journal on Page 6 to write quotes, book club memories, and reflections before exporting to PDF.
* **Print-Ready PDF Exports:**
  * **🖨️ Print Booklet (A4 Fold):** Arranges all 6 pages into imposed 2-up landscape spreads (`[6, 1]`, `[2, 5]`, `[4, 3]`) with center fold/trim marks for double-sided printing.
  * **⬇ Single Pages (A5):** Exports individual A5 portrait pages for digital keepsakes or single-page printing.
* **Mobile-Friendly & Zero-Build:** Rewritten without in-browser Babel compilation so it renders reliably on mobile browsers (iOS/Android) and GitHub Pages.

---

## 📚 2026 RDU Readers Reading Itinerary

| Month | Country | Book | Author |
| :--- | :--- | :--- | :--- |
| **January** | 🇬🇧 United Kingdom | *The Midnight Library* & *Ottolenghi Simple* | Matt Haig & Yotam Ottolenghi |
| **February** | 🇺🇸 United States | *The Correspondent* | Virginia Evans |
| **May** | 🇯🇵 Japan | *The Healing Hippo of Hinode Park* | Michiko Aoyama |
| **June** | 🇮🇹 Italy | *My Brilliant Friend* | Elena Ferrante |
| **July** | 🇹🇷 Turkey | *10 Minutes 38 Seconds in This Strange World* | Elif Shafak |
| **August** | 🇰🇷 South Korea | *Pachinko* | Min Jin Lee |
| **September** | 🇸🇪 Sweden | *A Man Called Ove* | Fredrik Backman |
| **October** | 🇲🇽 Mexico | *Mexican Gothic* | Silvia Moreno-Garcia |
| **November** | 🇮🇳 India | *Heart Lamp* | Banu Mushtaq |
| **December** | 🇮🇪 Ireland | *This Is Happiness* | Niall Williams |

---

## 🖨️ How to Print Your Booklet

1. Enter your name, upload a portrait photo (optional), toggle any missed months, rate your reads, and fill in your Page 6 notes.
2. Click **Print Booklet (A4 Fold)** to download `rdu_passport_booklet_print_<your_name>.pdf`.
3. Print at **100% / Actual Size** in color with **Double-Sided (Duplex)** enabled and set to **Flip on Short Edge**.
4. Stack the printed sheets in order, fold down the center guide marks, and staple along the spine.

---

## 🛠️ Tech Stack

* **Frontend:** React 18 (UMD production builds via CDN — no build step required)
* **Typography:** Google Fonts (`IM Fell English`, `Special Elite`, `Courier Prime`)
* **PDF Rendering:** `html2canvas` (2x Retina capture) + `jsPDF`
* 
