# LifeLine Medical Store — Pharmacy Management System

A simple, hand-coded **frontend-only** Pharmacy Management System website built strictly with **HTML5** and **CSS3** (zero JavaScript, zero TypeScript, zero frameworks, zero backend, and zero code comments inside the website files). Made for first-year web technology coursework covering **CSE326 Units I, II, and III**.

---

## 1. About This Website

**LifeLine Medical Store — Pharmacy Management System** is a light-colored, clean website for a neighborhood pharmacy. It has seven simple parts:

1. **Top Header & Blue Navigation Bar**: Displays the shop name (`LifeLine Medical Store`) with a small SVG medical cross icon, helpline number (`tel:` link), and a sticky blue menu bar (`Home`, `Categories`, `Medicines`, `Bill Form`, `Shops & Map`, `Enquiry`).
2. **Home (`#home`)**: Explains what the website does and shows a photo of the medical store counter alongside a quick button to jump to the medicine list.
3. **Medicine Categories (`#categories`)**: Displays 3 cards (**Fever & Pain**, **Cold, Stomach & Allergy**, and **Antibiotics & First Aid**) with bulleted lists (`<ul>`, `<li>`) of everyday medicines.
4. **Available Medicines (`#medicines`)**: Displays an HTML `<table>` showing medicine code, name, category, price in Rupees (`₹`), stock quantity, and availability status (**In Stock**, **Low Stock**, **Out of Stock**). Below the table is a clickable `<details>` panel (`Admin: Add New Medicine`) where shop staff can fill out a new medicine entry form.
5. **Customer Bill Form (`#billing`)**: Lets counter staff enter Customer Name, Mobile Number, choose a Medicine from a dropdown (`<select>`), enter Quantity (`type="number"`), pick Payment Type (`Cash`, `UPI`, or `Card` radio buttons), and click **Submit Bill** or **Reset**.
6. **Our Shops & Map (`#locations`)**: Lists two branches (**Shop 1 - Main Market** and **Shop 2 - Hospital Gate**) with addresses, timings, clickable phone numbers, and an embedded shop map loaded via `<iframe>` (`public/map.html`).
7. **Medicine Enquiry (`#enquiry`) & Footer**: Lets customers submit their Name, Email (`type="email"`), and Message (`<textarea>`) to ask about medicines, followed by a simple footer with an email link (`mailto:`) and a **Back to Top** link (`#top`).

### How Form Confirmation Works Using Only HTML & CSS
When you fill in all `required` fields and submit any form (`Admin: Add New Medicine`, `Customer Bill Form`, or `Medicine Enquiry`), HTML5 checks that every field is valid and then sets the URL hash to `#med-saved`, `#bill-saved`, or `#enq-saved`. In `style.css`, `.done-msg:target` detects that matching ID and switches `display: none;` to `display: block;` with a smooth fade-in animation (`@keyframes fadeBox`). Clicking `Close` jumps back to the section ID, hiding the message again.

---

## 2. Project Files

| File | Description |
| :--- | :--- |
| `index.html` | Main webpage written in pure HTML5 (structure, text, SVG icon, image, lists, table, forms, iframe, footer). |
| `style.css` | External CSS3 stylesheet (CSS variables, colors, Google Fonts, Flexbox, Grid, table/form styling, transitions, animation, mobile media query). |
| `public/map.html` | Small standalone HTML + SVG map shown inside the `<iframe>` in the Shops & Map section. |
| `public/images/pharmacy-counter.jpg` | Photo of the pharmacy counter displayed in the Home section. |

---

## 3. Syllabus Topics Covered (CSE326 Units I, II, III)

- **Unit I (HTML Fundamentals)**: `<!DOCTYPE html>`, `<html>`, `<head>`, `<meta>`, `<title>`, `<body>`, headings (`<h1>`–`<h3>`), `<p>`, `<strong>`, lists (`<ul>`, `<li>`), hyperlinks (`<a>`, `#id`, `tel:`, `mailto:`), `<img>`, inline `<svg>` (`<rect>`, `<line>`, `<circle>`, `<text>`), `<iframe>`, HTML entities (`&amp;`, `&#8377;`, `&mdash;`), and SEO meta description.
- **Unit II (Semantic HTML & Forms)**: Semantic tags (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<details>`, `<summary>`, `<footer>`), accessible `<label for="...">`, HTML `<table>` (`<caption>`, `<thead>`, `<tbody>`, `<tr>`, `<th>`, `<td>`), `<form>`, `<input>` types (`text`, `tel`, `email`, `number`, `radio`), `<select>`, `<option>`, `<textarea>`, `<button type="submit|reset">`, and HTML5 validation attributes (`required`, `min`, `max`, `placeholder`, `checked`).
- **Unit III (Cascading Style Sheets)**: CSS Variables (`:root`, `var()`), Universal Reset (`*`), Box Model (`box-sizing`, `margin`, `padding`, `border`, `border-radius`), Typography (`Libre Baskerville` + `Lato`), Sticky Positioning (`position: sticky`, `top`, `z-index`), Flexbox (`display: flex`), CSS Grid (`display: grid`, `grid-template-columns`), Pseudo-classes (`:hover`, `:focus`, `:nth-child(even)`, `:target`), Pseudo-element (`::selection`), Attribute Selectors (`input[type="text"]`, etc.), CSS Transitions (`transition`), CSS Animations (`@keyframes`), and Responsive Web Design (`@media (max-width: 700px)`).

---

## 4. Quick Symbol & Word Guide

- `<tag>` / `</tag>` — Opening and closing HTML tags.
- `attr="val"` — HTML attribute and its value inside an opening tag.
- `.name` — CSS **class selector** (matches `class="name"` in HTML).
- `#name` — HTML **bookmark link** (`href="#home"` jumps to `id="home"`).
- `--name` — CSS variable defined in `:root` and called via `var(--name)`.
- `{ ... }` — CSS declaration block holding `property: value;` rules.
- `:` — Pseudo-class prefix (`:hover`, `:focus`, `:target`, `:nth-child`).
- `::` — Pseudo-element prefix (`::selection`).
- `&amp;` — Prints `&`.
- `&#8377;` — Prints the Rupee sign `₹`.
- `&mdash;` — Prints a long dash `—`.

---

## 5. Line-by-Line & Word-by-Word Explanation of `index.html`

### Document Setup & `<head>` (Lines 1–11)

- **Line 1:** `<!DOCTYPE html>` — Declares that this file is an **HTML5** document.
- **Line 2:** `<html lang="en">` — Root HTML element wrapping the whole page; `lang="en"` sets language to English.
- **Line 3:** `<head>` — Opens the head section containing page settings, fonts, and CSS link.
- **Line 4:** `<meta charset="UTF-8">` — Sets character encoding to UTF-8 so all letters and symbols like `₹` render accurately.
- **Line 5:** `<meta name="viewport" content="width=device-width, initial-scale=1.0">` — Makes layout fit mobile screens at 100% scale (`initial-scale=1.0`).
- **Line 6:** `<title>LifeLine Medical Store - Pharmacy Management System</title>` — Sets the browser tab title.
- **Line 7:** `<meta name="description" content="Pharmacy Management System website to check medicine stock, categories, billing form, shop locations, and customer enquiry.">` — Gives search engines a short page summary (SEO).
- **Line 8:** `<link href="https://fonts.googleapis.com/css2?family=Lato:wght@400;700&family=Libre+Baskerville:wght@700&display=swap" rel="stylesheet">` — Loads two Google Fonts: **Lato** (weights `400` normal and `700` bold for body text) and **Libre Baskerville** (`700` bold serif for headings).
- **Line 9:** `<link rel="stylesheet" href="/style.css">` — Connects the external CSS file `/style.css`.
- **Line 10:** `</head>` — Closes `<head>`.
- **Line 11:** `<body id="top">` — Starts the visible page content; `id="top"` allows `<a href="#top">` to scroll back to the top.

### Header & Sticky Navigation Bar (Lines 12–37)

- **Line 12:** *(Blank line)*
- **Line 13:** `<header>` — Semantic HTML5 top banner section.
- **Line 14:** `<div class="wrapper top-bar">` — Applies `wrapper` (centers max 960px width) and `top-bar` (Flexbox row pushing shop title left and helpline right).
- **Line 15:** `<a href="#top" class="site-title">` — Clickable brand link styled by `.site-title`.
- **Line 16:** `<svg width="24" height="24" viewBox="0 0 24 24">` — Inline 24×24 SVG icon box.
- **Line 17:** `<rect width="24" height="24" rx="4" fill="#1d5b79" />` — Slate-blue square background with `rx="4"` rounded corners.
- **Line 18:** `<rect x="10" y="5" width="4" height="14" fill="#ffffff" />` — Vertical white bar of the medical cross.
- **Line 19:** `<rect x="5" y="10" width="14" height="4" fill="#ffffff" />` — Horizontal white bar of the medical cross.
- **Line 20:** `</svg>` — Closes SVG icon.
- **Line 21:** `<span>LifeLine Medical Store</span>` — Inline text showing the store name next to the cross icon.
- **Line 22:** `</a>` — Closes brand link.
- **Line 23:** `<span class="phone-top">Helpline: <a href="tel:+919876543210">+91 98765 43210</a></span>` — Displays clickable telephone link (`tel:`) on the right side of the header.
- **Line 24:** `</div>` — Closes `.wrapper.top-bar`.
- **Line 25:** `</header>` — Closes `<header>`.
- **Line 26:** *(Blank line)*
- **Line 27:** `<nav>` — Semantic navigation bar (colored slate-blue and `position: sticky` in `style.css`).
- **Line 28:** `<div class="wrapper nav-links">` — Centers the menu links in a Flexbox row.
- **Line 29:** `<a href="#home">Home</a>` — Jumps to `#home`.
- **Line 30:** `<a href="#categories">Categories</a>` — Jumps to `#categories`.
- **Line 31:** `<a href="#medicines">Medicines</a>` — Jumps to `#medicines`.
- **Line 32:** `<a href="#billing">Bill Form</a>` — Jumps to `#billing`.
- **Line 33:** `<a href="#locations">Shops &amp; Map</a>` — Jumps to `#locations` (`&amp;` displays `&`).
- **Line 34:** `<a href="#enquiry">Enquiry</a>` — Jumps to `#enquiry`.
- **Line 35:** `</div>` — Closes `.wrapper.nav-links`.
- **Line 36:** `</nav>` — Closes `<nav>`.
- **Line 37:** *(Blank line)*

### Main Container & Section 1: Home (Lines 38–57)

- **Line 38:** `<main class="wrapper">` — Semantic main content area centered at max 960px width.
- **Line 39:** *(Blank line)*
- **Line 40:** `<section id="home">` — First white bordered section (`Home`).
- **Line 41:** `<div class="home-layout">` — 2-column CSS Grid placing intro text left and photo right.
- **Line 42:** `<div>` — Left column wrapper.
- **Line 43:** `<h1>Pharmacy Management System</h1>` — Main page heading (`<h1>`).
- **Line 44:** `<p>` — Starts intro paragraph.
- **Line 45:** `Welcome to <strong>LifeLine Medical Store</strong>. On this website you can check` — `<strong>` bolds the store name.
- **Line 46:** `which medicines are in stock, view medicine categories, find our shop locations, and` — Continuation text.
- **Line 47:** `send us a message if you need any medicine. Shop staff can also use the bill form and` — Continuation text.
- **Line 48:** `add new medicine form below.` — End of paragraph sentence.
- **Line 49:** `</p>` — Closes paragraph.
- **Line 50:** `<a href="#medicines" class="btn">Check Medicine List</a>` — Anchor link styled as a blue button (`class="btn"`) jumping to `#medicines`.
- **Line 51:** `</div>` — Closes left column.
- **Line 52:** `<div>` — Right column wrapper.
- **Line 53:** `<img src="/images/pharmacy-counter.jpg" alt="LifeLine Medical Store Counter" class="shop-photo">` — Displays the counter image (`src`), accessibility description (`alt`), and CSS styling (`shop-photo`).
- **Line 54:** `</div>` — Closes right column.
- **Line 55:** `</div>` — Closes `.home-layout`.
- **Line 56:** `</section>` — Closes `#home`.
- **Line 57:** *(Blank line)*

### Section 2: Medicine Categories (Lines 58–94)

- **Line 58:** `<section id="categories">` — Starts Categories section.
- **Line 59:** `<h2>Medicine Categories</h2>` — Section heading.
- **Line 60:** `<p>We keep medicines sorted in three main groups so they are easy to find:</p>` — Intro sentence.
- **Line 61:** *(Blank line)*
- **Line 62:** `<div class="cat-grid">` — 3-column CSS Grid container.
- **Line 63:** `<article class="card">` — First category card (`<article>` semantic tag).
- **Line 64:** `<h3>Fever &amp; Pain</h3>` — Card title.
- **Line 65:** `<p>Tablets and sprays for fever, headache, and body ache.</p>` — Card description.
- **Line 66:** `<ul>` — Unordered bulleted list start.
- **Line 67:** `<li>Paracetamol 650mg</li>` — Bullet item 1.
- **Line 68:** `<li>Crocin Advance</li>` — Bullet item 2.
- **Line 69:** `<li>Volini Pain Spray</li>` — Bullet item 3.
- **Line 70:** `</ul>` — Closes list.
- **Line 71:** `</article>` — Closes Card 1.
- **Line 72:** *(Blank line)*
- **Line 73:** `<article class="card">` — Second category card.
- **Line 74:** `<h3>Cold, Stomach &amp; Allergy</h3>` — Card title.
- **Line 75:** `<p>Everyday relief for acidity, cold, cough, and allergies.</p>` — Card description.
- **Line 76:** `<ul>` — List start.
- **Line 77:** `<li>Digene Antacid Gel</li>` — Bullet item 1.
- **Line 78:** `<li>Cetirizine 10mg</li>` — Bullet item 2.
- **Line 79:** `<li>ORS Energy Packet</li>` — Bullet item 3.
- **Line 80:** `</ul>` — Closes list.
- **Line 81:** `</article>` — Closes Card 2.
- **Line 82:** *(Blank line)*
- **Line 83:** `<article class="card">` — Third category card.
- **Line 84:** `<h3>Antibiotics &amp; First Aid</h3>` — Card title.
- **Line 85:** `<p>Prescribed infection tablets and basic wound care items.</p>` — Card description.
- **Line 86:** `<ul>` — List start.
- **Line 87:** `<li>Azithromycin 500mg</li>` — Bullet item 1.
- **Line 88:** `<li>Amoxicillin 500mg</li>` — Bullet item 2.
- **Line 89:** `<li>Betadine &amp; Bandage</li>` — Bullet item 3.
- **Line 90:** `</ul>` — Closes list.
- **Line 91:** `</article>` — Closes Card 3.
- **Line 92:** `</div>` — Closes `.cat-grid`.
- **Line 93:** `</section>` — Closes `#categories`.
- **Line 94:** *(Blank line)*

### Section 3: Available Medicines Table & Admin Add Form (Lines 95–196)

- **Line 95:** `<section id="medicines">` — Starts Available Medicines section.
- **Line 96:** `<h2>Available Medicines</h2>` — Section heading.
- **Line 97:** `<p>Here is our current medicine stock and price list:</p>` — Short description.
- **Line 98:** *(Blank line)*
- **Line 99:** `<div class="table-scroll">` — Enables horizontal scrolling on small phone screens.
- **Line 100:** `<table>` — Opens HTML data table.
- **Line 101:** `<caption>Current Pharmacy Stock Table (Price in Rupees)</caption>` — Table title (`<caption>`).
- **Line 102:** `<thead>` — Table header group.
- **Line 103:** `<tr>` — Header row.
- **Line 104:** `<th>Code</th>` — Column header 1.
- **Line 105:** `<th>Medicine Name</th>` — Column header 2.
- **Line 106:** `<th>Category</th>` — Column header 3.
- **Line 107:** `<th>Price (&#8377;)</th>` — Column header 4 (`&#8377;` = `₹`).
- **Line 108:** `<th>Qty</th>` — Column header 5.
- **Line 109:** `<th>Status</th>` — Column header 6.
- **Line 110:** `</tr>` — Ends header row.
- **Line 111:** `</thead>` — Ends header group.
- **Line 112:** `<tbody>` — Table body data rows.
- **Lines 113–120:** Row 1 (`M01`, `Paracetamol 650mg`, `Fever & Pain`, `2.00`, `150`, `<td class="ok">In Stock</td>` — green status).
- **Lines 121–128:** Row 2 (`M02`, `Crocin Advance`, `Fever & Pain`, `2.50`, `90`, `<td class="ok">In Stock</td>`).
- **Lines 129–136:** Row 3 (`M03`, `Digene Antacid Gel`, `Stomach Care`, `135.00`, `28`, `<td class="ok">In Stock</td>`).
- **Lines 137–144:** Row 4 (`M04`, `Cetirizine 10mg`, `Allergy`, `3.50`, `9`, `<td class="low">Low Stock</td>` — orange status).
- **Lines 145–152:** Row 5 (`M05`, `Azithromycin 500mg`, `Antibiotics`, `24.00`, `40`, `<td class="ok">In Stock</td>`).
- **Lines 153–160:** Row 6 (`M06`, `Betadine 100ml`, `First Aid`, `115.00`, `0`, `<td class="no">Out of Stock</td>` — red status).
- **Line 161:** `</tbody>` — Ends table body.
- **Line 162:** `</table>` — Closes table.
- **Line 163:** `</div>` — Closes `.table-scroll`.
- **Line 164:** *(Blank line)*
- **Line 165:** `<details>` — Collapsible native HTML5 box for admin entry.
- **Line 166:** `<summary>Admin: Add New Medicine</summary>` — Clickable heading that toggles `<details>` open/closed.
- **Line 167:** `<form action="#med-saved" method="get">` — Form that validates fields and navigates to `#med-saved`.
- **Lines 168–171:** `.row` wrapping `<label for="mname">` and `<input type="text" id="mname" name="mname" placeholder="Example: Dolo 650" required>` (required text box).
- **Lines 172–179:** `.row` wrapping `<label for="mcat">` and `<select id="mcat" name="mcat" required>` with 3 `<option>` category items.
- **Lines 180–183:** `.row` wrapping `<label for="mprice">` and `<input type="number" id="mprice" name="mprice" min="1" required>` (number >= 1).
- **Lines 184–187:** `.row` wrapping `<label for="mqty">` and `<input type="number" id="mqty" name="mqty" min="1" required>` (number >= 1).
- **Line 188:** `<button type="submit" class="btn">Save Medicine</button>` — Validates and submits form.
- **Line 189:** `<button type="reset" class="btn btn-clear">Clear</button>` — Clears all inputs in this form.
- **Line 190:** `</form>` — Closes admin form.
- **Line 191:** `<div id="med-saved" class="done-msg">` — Hidden confirmation banner revealed via `:target`.
- **Line 192:** `Medicine entry saved. <a href="#medicines">Close</a>` — Message + close link.
- **Line 193:** `</div>` — Closes `.done-msg`.
- **Line 194:** `</details>` — Closes `<details>`.
- **Line 195:** `</section>` — Closes `#medicines`.
- **Line 196:** *(Blank line)*

### Section 4: Customer Bill Form (Lines 197–241)

- **Line 197:** `<section id="billing">` — Starts Billing section.
- **Line 198:** `<h2>Customer Bill Form</h2>` — Section heading.
- **Line 199:** `<p>Use this form at the counter to note down a customer medicine bill.</p>` — Description.
- **Line 200:** *(Blank line)*
- **Line 201:** `<form action="#bill-saved" method="get">` — Billing form targeting `#bill-saved`.
- **Lines 202–205:** `.row` for Customer Name (`type="text"`, `required`).
- **Lines 206–209:** `.row` for Mobile Number (`type="tel"`, `required`).
- **Lines 210–220:** `.row` for Medicine dropdown (`<select id="bmed" required>` with blank placeholder `<option value="">` + 5 medicine `<option>` choices showing prices with `&#8377;`).
- **Lines 221–224:** `.row` for Quantity (`type="number"`, `min="1"`, `max="50"`, default `value="1"`, `required`).
- **Lines 225–232:** `.row` for Payment Type containing `<div class="radios">` with 3 single-choice radio buttons sharing `name="pay"`: `Cash` (`checked` by default), `UPI`, and `Card`.
- **Line 233:** `<button type="submit" class="btn">Submit Bill</button>` — Submit button.
- **Line 234:** `<button type="reset" class="btn btn-clear">Reset</button>` — Reset button.
- **Line 235:** `</form>` — Closes billing form.
- **Line 236:** *(Blank line)*
- **Lines 237–239:** `<div id="bill-saved" class="done-msg">Bill form submitted successfully. <a href="#billing">Close</a></div>` — Confirmation box revealed by `:target`.
- **Line 240:** `</section>` — Closes `#billing`.
- **Line 241:** *(Blank line)*

### Section 5: Our Shops & Map (Lines 242–264)

- **Line 242:** `<section id="locations">` — Starts Shop Locations section.
- **Line 243:** `<h2>Our Shops &amp; Map</h2>` — Section heading.
- **Line 244:** `<p>You can visit either of our two medical store branches:</p>` — Intro sentence.
- **Line 245:** *(Blank line)*
- **Line 246:** `<div class="shop-grid">` — 2-column CSS Grid for the 2 shops.
- **Lines 247–252:** `.card` for **Shop 1 - Main Market** (`14, Main Market Road, Near Bus Stand`, `Open 24 Hours`, `tel:+919876543210`).
- **Line 253:** *(Blank line)*
- **Lines 254–259:** `.card` for **Shop 2 - Hospital Gate** (`Shop 3, Civil Hospital Road`, `8:00 AM - 10:00 PM`, `tel:+919876543211`).
- **Line 260:** `</div>` — Closes `.shop-grid`.
- **Line 261:** *(Blank line)*
- **Line 262:** `<iframe src="/map.html" title="LifeLine Medical Store Map"></iframe>` — Embeds `public/map.html` inside the page using `<iframe>`.
- **Line 263:** `</section>` — Closes `#locations`.
- **Line 264:** *(Blank line)*

### Section 6: Medicine Enquiry & Footer (Lines 265–302)

- **Line 265:** `<section id="enquiry">` — Starts Enquiry section.
- **Line 266:** `<h2>Medicine Enquiry</h2>` — Section heading.
- **Line 267:** `<p>Need a medicine that is not listed above? Send us a message here.</p>` — Intro text.
- **Line 268:** *(Blank line)*
- **Line 269:** `<form action="#enq-saved" method="get">` — Enquiry form targeting `#enq-saved`.
- **Lines 270–273:** `.row` for Your Name (`type="text"`, `required`).
- **Lines 274–277:** `.row` for Your Email (`type="email"`, validates email format with `@`, `required`).
- **Lines 278–281:** `.row` for Your Message (`<textarea id="emsg" name="emsg" rows="4" required>` — 4-line multi-line message box).
- **Line 282:** `<button type="submit" class="btn">Send Message</button>` — Submit button.
- **Line 283:** `<button type="reset" class="btn btn-clear">Clear</button>` — Clear button.
- **Line 284:** `</form>` — Closes enquiry form.
- **Line 285:** *(Blank line)*
- **Lines 286–288:** `<div id="enq-saved" class="done-msg">Thank you! Your enquiry has been received. <a href="#enquiry">Close</a></div>` — Confirmation box.
- **Line 289:** `</section>` — Closes `#enquiry`.
- **Line 290:** *(Blank line)*
- **Line 291:** `</main>` — Closes `<main>`.
- **Line 292:** *(Blank line)*
- **Line 293:** `<footer>` — Semantic footer at the bottom.
- **Line 294:** `<div class="wrapper">` — Centers footer text.
- **Line 295:** `<p><strong>LifeLine Medical Store</strong> &mdash; Pharmacy Management System</p>` — Store name and long dash (`&mdash;`).
- **Line 296:** `<p>Email: <a href="mailto:lifelinemedical@gmail.com">lifelinemedical@gmail.com</a> | <a href="#top">Back to Top</a></p>` — Clickable `mailto:` email link and `#top` bookmark link.
- **Line 297:** `</div>` — Closes `.wrapper`.
- **Line 298:** `</footer>` — Closes `<footer>`.
- **Line 299:** *(Blank line)*
- **Line 300:** `</body>` — Closes visible page body.
- **Line 301:** `</html>` — Closes HTML document.
- **Line 302:** *(End of file newline)*

---

## 6. Line-by-Line & Word-by-Word Explanation of `style.css`

### CSS Variables & Base Rules (Lines 1–75)

- **Lines 1–10 (`:root`):** Defines reusable CSS color variables for the whole site:
  - `--page-bg: #f5f7fa;` (soft light cool-white background)
  - `--card-bg: #ffffff;` (crisp white section boxes)
  - `--blue: #1d5b79;` (classic medical slate-blue accent)
  - `--blue-dark: #144259;` (darker blue for hover states)
  - `--light-blue: #e7f0f5;` (pale blue for table headers and heading underlines)
  - `--line: #cfd9df;` (light grey-blue border lines)
  - `--dark: #222222;` (main readable text color)
  - `--gray: #555555;` (softer paragraph text color)
- **Lines 12–16 (`*`):** Universal reset — sets `box-sizing: border-box;` (padding/border included inside width), `margin: 0;`, and `padding: 0;`.
- **Lines 18–20 (`html`):** Sets `scroll-behavior: smooth;` so anchor links glide smoothly.
- **Lines 22–28 (`body`):** Applies `'Lato', Arial, sans-serif`, `15px` size, `1.6` line height, `--dark` text color, and `--page-bg` light page background.
- **Lines 30–33 (`::selection`):** Pseudo-element styling highlighted text with a light blue background (`#cfe3ee`) and dark text.
- **Lines 35–39 (`h1, h2, h3`):** Group selector setting `'Libre Baskerville', Georgia, serif` heading font, blue color, and `10px` bottom margin.
- **Lines 41–43 (`h1`):** `font-size: 28px;`.
- **Lines 45–50 (`h2`):** `font-size: 22px;`, `padding-bottom: 6px;`, a `2px solid var(--light-blue)` bottom underline, and `margin-bottom: 14px;`.
- **Lines 52–55 (`h3`):** `font-size: 17px;` and `color: var(--dark);`.
- **Lines 57–60 (`p`):** Gray text color (`var(--gray)`) with `12px` bottom spacing.
- **Lines 62–65 (`a`):** Blue link text with `text-decoration: none;` (removes default underline).
- **Lines 67–69 (`a:hover`):** Pseudo-class adding `text-decoration: underline;` on mouse hover.
- **Lines 71–75 (`.wrapper`):** Centers page content with `max-width: 960px;`, `margin: 0 auto;`, and `padding: 0 18px;`.

### Header, Sticky Blue Navigation & Sections (Lines 77–181)

- **Lines 77–80 (`header`):** White header box with a `1px solid var(--line)` bottom border.
- **Lines 82–87 (`.top-bar`):** Flexbox row (`display: flex; justify-content: space-between; align-items: center;`) with `16px` vertical padding.
- **Lines 89–97 (`.site-title`):** Flex container aligning the SVG icon and text with `gap: 10px;`, `Libre Baskerville`, `21px`, bold, blue.
- **Lines 99–102 (`.phone-top`):** `14px` gray helpline text on the right.
- **Lines 104–109 (`nav`):** Slate-blue background bar (`var(--blue)`) pinned to the top while scrolling via `position: sticky; top: 0; z-index: 10;`.
- **Lines 111–115 (`.nav-links`):** Flexbox container (`flex-wrap: wrap; gap: 6px;`) holding the menu links.
- **Lines 117–122 (`nav a`):** Descendant selector making nav links white (`#ffffff`), padded `11px 15px`, `14px` size, with a `0.2s ease` background-color transition.
- **Lines 124–127 (`nav a:hover`):** Darkens the hovered link background (`var(--blue-dark)`) without underlining.
- **Lines 129–131 (`main`):** Adds `24px` top and `36px` bottom space around all sections.
- **Lines 133–139 (`section`):** Styles every section as a crisp white box (`var(--card-bg)`) with `1px` border, `5px` rounded corners, `24px` padding, and `22px` gap below.
- **Lines 141–146 (`.home-layout`):** 2-column CSS Grid (`1.2fr 1fr`, `24px` gap, vertically centered).
- **Lines 148–154 (`.shop-photo`):** Full-width image, `230px` height, `object-fit: cover;` (clean crop without distortion), border, `4px` radius.
- **Lines 156–166 (`.btn`):** Primary blue button (`inline-block`, `9px 16px` padding, white text, no border, `4px` radius, `pointer` cursor, smooth `0.2s` transition).
- **Lines 168–171 (`.btn:hover`):** Darker blue fill on hover.
- **Lines 173–177 (`.btn-clear`):** Secondary light-grey button (`#e4eaee`) with dark text and `8px` left margin.
- **Lines 179–181 (`.btn-clear:hover`):** Slightly darker grey (`#d2dce2`) on hover.

### Grids, Cards, Table & Status Classes (Lines 183–264)

- **Lines 183–188 (`.cat-grid`):** 3 equal columns (`repeat(3, 1fr)`), `16px` gap, `14px` top margin.
- **Lines 190–195 (`.shop-grid`):** 2 equal columns (`1fr 1fr`), `16px` gap, `14px` top margin.
- **Lines 197–202 (`.card`):** Soft `#fafcfd` card background, `1px` border, `4px` corners, `15px` padding.
- **Lines 204–208 (`.card ul`):** Indents bullet lists by `18px`, `14px` dark text.
- **Lines 210–212 (`.card li`):** `4px` spacing under each bullet point.
- **Lines 214–217 (`.table-scroll`):** `overflow-x: auto;` allows sideways scrolling on small screens.
- **Lines 219–222 (`table`):** `width: 100%;` and `border-collapse: collapse;` (merges double borders into single crisp gridlines).
- **Lines 224–229 (`caption`):** Left-aligned `13px` gray table title above the table.
- **Lines 231–236 (`th, td`):** Gives all cells `10px 12px` padding, `1px` border, left alignment, `14px` font.
- **Lines 238–241 (`th`):** Pale blue background (`var(--light-blue)`) for header row cells.
- **Lines 243–245 (`tbody tr:nth-child(even)`):** Pseudo-class adding light zebra striping (`#f9fbfc`) to every second row.
- **Lines 247–249 (`tbody tr:hover`):** Soft blue highlight (`#eef5f9`) when hovering over a medicine row.
- **Lines 251–254 (`.ok`):** Green bold text (`#2e7d32`) for `In Stock`.
- **Lines 256–259 (`.low`):** Orange-red bold text (`#d84315`) for `Low Stock`.
- **Lines 261–264 (`.no`):** Red bold text (`#c62828`) for `Out of Stock`.

### Details, Forms, Confirmation Box, Iframe, Footer & Mobile Media Query (Lines 266–381)

- **Lines 266–272 (`details`):** Light bordered box (`#fafcfd`, `12px 15px` padding) for the Admin Add Medicine dropdown.
- **Lines 274–278 (`summary`):** Bold blue clickable label with `cursor: pointer;`.
- **Lines 280–282 (`form`):** `14px` top margin.
- **Lines 284–286 (`.row`):** `13px` bottom space between form fields.
- **Lines 288–294 (`label`):** `display: block;` puts each label directly above its input in `14px` bold dark text.
- **Lines 296–309 (`input[type="text"], ...`):** **Attribute selectors** (`input[type="text"]`, `email`, `tel`, `number`) plus `select` and `textarea` — full width (`100%`), `8px 10px` padding, `#b9c7d0` border, `4px` radius, `Lato` `14px`, white background.
- **Lines 311–316 (`input:focus, select:focus, textarea:focus`):** `:focus` pseudo-class removes default browser outline and turns the border blue when typing.
- **Lines 318–322 (`.radios`):** Flexbox row spacing Cash / UPI / Card radio buttons `18px` apart.
- **Lines 324–329 (`.radios label`):** Aligns each radio dot horizontally with its text label in normal weight.
- **Lines 331–340 (`.done-msg`):** Hidden (`display: none;`) pale green confirmation box (`#e8f5e9`) with `fadeBox` `0.3s` animation.
- **Lines 342–344 (`.done-msg:target`):** `:target` pseudo-class switches to `display: block;` when targeted by form submission.
- **Lines 346–349 (`@keyframes fadeBox`):** Animates `opacity` from `0` to `1`.
- **Lines 351–357 (`iframe`):** Full-width map frame, `255px` tall, `1px` border, `4px` radius, `16px` top margin.
- **Lines 359–366 (`footer`):** White bottom footer bar with top border, `20px` padding, centered `14px` gray text.
- **Lines 368–380 (`@media (max-width: 700px)`):** Responsive CSS media query for screens 700px wide or narrower:
  - `.top-bar` stacks vertically (`flex-direction: column`) and centers text.
  - `.home-layout`, `.cat-grid`, and `.shop-grid` switch to 1 single column (`grid-template-columns: 1fr;`).
- **Line 381:** *(End of file newline)*

---

## 7. Line-by-Line & Word-by-Word Explanation of `public/map.html`

- **Line 1:** `<!DOCTYPE html>` — Declares HTML5.
- **Line 2:** `<html lang="en">` — Root HTML tag in English.
- **Line 3:** `<head>` — Starts head section.
- **Line 4:** `<meta charset="UTF-8">` — Sets UTF-8 encoding.
- **Line 5:** `<title>Shop Map</title>` — Document title.
- **Line 6:** `<style>` — Starts **Internal CSS**.
- **Lines 7–11 (`body`):** Removes default margin (`0`), sets `Lato, Arial, sans-serif`, and sets `#eef4f8` pale blue-gray map background.
- **Lines 12–16 (`svg`):** Makes the SVG stretch `100%` wide and `250px` tall as a block element (`display: block;`).
- **Line 17:** `</style>` — Closes internal CSS.
- **Line 18:** `</head>` — Closes head.
- **Line 19:** `<body>` — Starts visible content.
- **Line 20:** `<svg viewBox="0 0 600 250">` — Opens the SVG drawing area with coordinates 600 wide by 250 tall.
- **Line 21:** `<rect width="600" height="250" fill="#eef4f8" />` — Background rectangle.
- **Line 22:** `<line x1="0" y1="125" x2="600" y2="125" stroke="#ffffff" stroke-width="14" />` — Horizontal white main road across the middle (`y = 125`).
- **Line 23:** `<line x1="190" y1="0" x2="190" y2="250" stroke="#ffffff" stroke-width="14" />` — Vertical white road at `x = 190`.
- **Line 24:** `<line x1="420" y1="0" x2="420" y2="250" stroke="#ffffff" stroke-width="10" />` — Second vertical white road at `x = 420`.
- **Line 25:** `<text x="235" y="120" font-size="11" fill="#607d8b">Main Market Road</text>` — Road name label.
- **Line 26:** `<circle cx="190" cy="125" r="8" fill="#1d5b79" />` — Blue dot pin for Shop 1 at `(190, 125)` with radius `8`.
- **Line 27:** `<text x="204" y="102" font-size="13" font-weight="bold" fill="#222222">Shop 1 - Main Market</text>` — Bold label for Shop 1.
- **Line 28:** `<text x="204" y="117" font-size="11" fill="#555555">Near Bus Stand (Open 24 hrs)</text>` — Address and hours for Shop 1.
- **Line 29:** `<circle cx="420" cy="125" r="8" fill="#1d5b79" />` — Blue dot pin for Shop 2 at `(420, 125)`.
- **Line 30:** `<text x="434" y="102" font-size="13" font-weight="bold" fill="#222222">Shop 2 - Hospital Gate</text>` — Bold label for Shop 2.
- **Line 31:** `<text x="434" y="117" font-size="11" fill="#555555">Civil Hospital Rd (8 AM - 10 PM)</text>` — Address and hours for Shop 2.
- **Line 32:** `</svg>` — Closes SVG graphic.
- **Line 33:** `</body>` — Closes body.
- **Line 34:** `</html>` — Closes HTML document.
- **Line 35:** *(End of file newline)*

---

## 8. How to Run Locally

```bash
npm install
npm run dev
```

Open `http://localhost:3000` in your browser (or open `index.html` directly).
