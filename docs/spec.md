# Akshar Press MVP: requirements and design

Sources: [intent.md](intent.md) and [TECH_STACK.md](TECH_STACK.md). Status: draft for review. Date: 21 December 2026.

## Concerns

| # | Concern | What this spec does for now | Needed from you |
|---|---|---|---|
| 1 | **Margins are unclear.** Intent gives left 0.8 in and right 1 in, but not whether they swap on facing pages. In a bound book the inside margin is usually the wider one. | Uses left 0.8 and right 1 on every page. Mirroring is a book setting. | Confirm before step 5. Check whether your PageMaker file calls them Left/Right or Inside/Outside. |
| 2 | **Paper grain.** Ordinary US Letter is usually long grain, so the centre fold runs across the grain. Books may not lie flat and the fold may crack. | No app change. | Ask your binder about short-grain Letter paper. |
| 3 | **Handwritten Hindi OCR will be poor.** Free tools are mainly built for printed text. | OCR is a first draft. Side-by-side correction, or type directly. | Send 5 to 10 real samples before step 2 so we can test. |
| 4 | **The app runs locally at first**, but intent asks for a hosted app and customer sign-in. Customers cannot reach a local app. | Steps 1 to 3 run on your computer. Deployment to Render and Supabase happens at the start of step 4. | Confirm this timing. |
| 5 | **Free hosting is limited.** Render's free service sleeps after 15 minutes idle, takes about a minute to wake, and discards local files. Free Supabase has little storage (about 1 GB), pauses idle projects and has no dependable backups. | After deployment, data and files are kept in Supabase, never on Render. Images are compressed and backups are downloaded. | Accept the wait, or budget for a paid plan. |
| 6 | **The layout editor is by far the largest step.** Free placement alone is not enough for a 200-page book: text must also flow from page to page. | Includes linked text boxes. Steps 1 to 4 are usable without it. | Confirm that text flow is required. |
| 7 | **Hindi text in PDFs is easy to get wrong.** Common PDF libraries misplace matras and conjuncts. | Text is shaped with HarfBuzz and drawn as outlines. It prints correctly but cannot be searched or copied from the PDF. | Accept. |
| 8 | **Krutidev conversion can be imperfect** for conjuncts, punctuation and English words. | Converter is tested against your own samples. | Provide samples and the exact Krutidev font you use. |
| 9 | **Review (step 4) comes before the editor (step 5).** | Until step 5, you upload a PDF exported from PageMaker as the proof. | Confirm your PageMaker can export PDF at 5.5 × 8.5 in. |
| 10 | **The brand fonts have no Hindi letters.** | Noto Sans Devanagari on screen, Noto Serif Devanagari in books. | Name another font if you prefer one. |
| 11 | **Printer limits.** The 4004dw prints in black only. Its unprintable edge and duplex paper weights are not confirmed. | Print one test signature before the first real book. | Run the test print. |

## Requirements

### Roles

| Role | Can do |
|---|---|
| Publisher (one) | Everything |
| Customer | See own books' proofs, add comments, approve. Never sees money, internal notes or text versions |

### R1. Tracking

- **Dashboard:** all jobs, newest first, with title, customer, start date, status and balance due. Search, and filter by status.
- **Job page:** title, start date, customer name, email, phone, special requests, status, book settings.
- **Statuses:** Received, Typing, Layout, Customer review, Approved, Printing, At binder, Shipped. You can set any status; each change is dated.
- **Text versions:** the original customer material is never changed. Each save creates a new version. You can view any version and mark one as final.
- **Money:** price, costs (printing, binding, shipping, other), advances and payments. Balance due = price − payments. Profit = price − costs. All amounts are in Indian rupees (₹), for example ₹1,25,000.
- **Customers:** contact details, notes, job history, total billed, total profit, balance due. Sortable by number of jobs and by profit.

### R2. Text intake

- Accept images, scanned PDFs, .docx, .txt and pasted text.
- OCR for images and scans, run in the browser at no cost.
- Editor showing the source image beside the text.
- Store all text as Unicode. Offer a Unicode to Krutidev copy and download until step 5 is in use.

### R3. Print file

Works on an uploaded PDF, and later on one made in the app.

1. Read page count and page sizes. Report any difference from the expected count.
2. Check that two pages fit side by side on the sheet at 100%. Ask before scaling or cropping.
3. Build the signature plan and show it before generating: signatures, blank pages and total sheets.
4. Produce one PDF with each sheet's front followed by its back, and a bookmark at each signature.
5. Verify page positions, sheet size, duplex order and blanks.
6. Show the print settings with the download.

### R4. Customer review

- Customer signs in with phone number and a password you set. You send it over WhatsApp and can reset it. No email or SMS is needed.
- Customer sees the proof page by page, comments on a page, and approves.
- You see comments on the job page and mark them resolved.
- A new proof is a new version. Approval applies to one version and moves the job to Approved.

### R5. Layout editor

- 5.5 × 8.5 in pages with margin guides.
- Text boxes and images placed freely. Linked boxes so text flows across pages.
- Font, size, line spacing, alignment, headers and automatic page numbers.
- Import the final text version. Export PDF, then send it to review or to the print file step.

### Not in the MVP

Customer uploads or text editing, paid OCR or AI, cover design, phone or tablet layouts, dark mode, advertising automation, online payments.

## Design

### Architecture

The stack is set by [TECH_STACK.md](TECH_STACK.md). The frontend gets all its data from the backend's JSON API.

| Part | Choice |
|---|---|
| Frontend | React, TypeScript and Vite on Node.js 24 or later, in `frontend/` |
| Backend | Python 3.12 and FastAPI, managed with uv, in `backend/`; `pyproject.toml` and `uv.lock` at the repo root |
| Database | Local SQLite through SQLAlchemy Core, with no raw SQL |
| Sample data | Loaded when the database is new |
| End-to-end tests | `e2e/` |

**Libraries** (proposed here, using mature ones over custom code):

| Need | Library | Runs in |
|---|---|---|
| Data tables | TanStack Table | Frontend |
| OCR, Hindi and English | Tesseract.js | Browser, so the server stays small |
| Word import | mammoth | Backend |
| PDF preview | pdf.js | Browser |
| PDF page checks, imposition and bookmarks | pypdf | Backend |
| Layout canvas and dragging | react-konva | Browser |
| Hindi shaping and layout PDF export | HarfBuzz (harfbuzzjs) and pdf-lib | Browser, so screen and print match |

**Files.** Source material and PDFs are kept in a local data folder that is not committed to git. The database holds their paths.

**Sign-in.** Steps 1 to 3 have none: the app accepts connections from your computer only.

### Deployment (start of step 4)

- The app is deployed to Render, with the backend serving the built frontend.
- Supabase provides sign-in and the database (Postgres). SQLAlchemy Core keeps the queries portable, and Alembic manages table changes.
- Files move to Supabase Storage. TECH_STACK.md does not name a file store, so this is a proposal.
- Existing local data and files are copied across once.

Free plan terms change. Check them again at deployment.

### Data

| Table | Main fields | Customer access |
|---|---|---|
| customers | name, phone, email, notes, login id (from step 4) | Own name only |
| jobs | customer, title, started, status, requests, expected pages, book settings, final version | None |
| status_history | job, status, date | None |
| sources | job, type, file or pasted text | None |
| text_versions | job, number, text, origin (OCR, import, edit), date | None |
| price, costs, payments | job, type, amount, date | None |
| proofs | job, version, PDF, approved date | Own, read; approve |
| comments | proof, page, text, author, resolved | Own, read and add |
| layouts | job, document (JSON), date | None |

Money is stored as whole paise. From step 4 the backend checks the signed-in user on every request: customer endpoints return only that customer's titles, proofs and comments. The browser never reads the database directly. Tests cover these rules, and file links expire.

### Screens

| Screen | Content |
|---|---|
| Sign in (from step 4) | Phone or email, and password |
| Dashboard | Count of jobs by stage, money due, job table |
| Job | Details at top. Tabs: Text, Proof and comments, Print file, Money |
| Customers | Table with sorting, and a customer page |
| Review (customer) | Proof viewer, comments beside the page, Approve button |
| Layout editor | Page list, canvas, properties panel |

### Print file rules

**Signature plan.** For `n` pages: `full = floor(n / 16)` and `r = n mod 16`. If `r > 0`, the final signature is the smallest of 4, 8, 12 or 16 that holds `r`. A remainder of 13 to 15 therefore gives a full 16. Blanks go after the last original page. Total sheets = padded pages ÷ 4.

**Page order.** For a signature of `S` pages and sheet `i`, counting from 0 at the outside:

| Side | Left | Right |
|---|---|---|
| Front | S − 2i | 1 + 2i |
| Back | 2 + 2i | S − 1 − 2i |

Add the number of pages in earlier signatures to each value.

Example: 100 pages gives six signatures of 16 and one of 4, with no blanks and 25 sheets.

**Print settings shown to you:** US Letter, landscape, two-sided, **flip on short edge**, Actual size (100%), Booklet off, Pages per Sheet off. Nest the sheets of each signature with the first sheet outside, fold, then stack signatures in order.

**Tests:** page counts 1 to 200, checking that reading each folded signature gives pages in order; then one physical test print.

### Commands and testing

Run from the repo root on Mac, Linux or Windows. `frontend/` is an npm workspace.

| Command | Does |
|---|---|
| `npm run dev` | Starts the backend and frontend together |
| `npm test` | Runs all tests and fails if any fails |
| `npm run seed` | Resets the database to the sample data |

| Tests | Tool |
|---|---|
| Frontend units | Vitest |
| Backend units, including signature plan and page order | pytest |
| Whole app in a browser | Playwright Test with the installed Google Chrome |

`npm test` starts the app itself and uses its own database, so your data is never changed. [STATUS.md](STATUS.md) records progress and how to run the app.

### Look and feel

From the Akshar Press brand guide. Light mode, desktop widths (1280 px and up).

| Item | Value |
|---|---|
| Headings and body | Instrument Sans, with Noto Sans Devanagari for Hindi |
| Accent (tagline, quote) | Instrument Serif |
| Numbers, identifiers | JetBrains Mono |
| Page and panels | `#F0F4F5` page, white rounded panels, no outlines |
| Text | Midnight `#073B4C` |
| Main buttons | Sea Green `#06D6A0`, Midnight text |
| Secondary and tertiary buttons | Marigold `#FFC145`, Coral `#F78C6B`, Midnight text |
| Information | Cerulean `#118AB2`, white text |
| Alerts, balance overdue | Raspberry `#EF476F`, white text |

Status badges use Cerulean for Customer review, Sea Green for Approved and Shipped, Marigold for work in progress and Coral for work at the printer or binder. Each badge shows its name, so colour is never the only cue. No one-edge borders and no heavy gradients. Labels are short plain English, and money always shows its currency.

## Build order and done when

| Step | Done when |
|---|---|
| 1. Tracking | A real job can be followed from Received to Shipped with its money, and `npm test` passes |
| 2. Text intake | A customer's photo, Word file and pasted message each become an editable, saved version |
| 3. Print file | A test signature folds into the correct order first time |
| 4. Customer review | The app is online, and a customer signs in, comments and approves, and cannot see anyone else's data |
| 5. Layout editor | A full book is laid out and printed without PageMaker |

## Open questions

- **How long does a book take today?** Answered: 1 week from start to finish. The dashboard's status dates will show how long each new job takes, to compare against this.
- **Which currency?** Answered: Indian rupees (₹).
- The questions in the Concerns table, mainly 1, 4 and 6.
