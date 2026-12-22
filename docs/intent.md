# Intent: the Akshar Press MVP

## Problem

I have a literary book publishing business for which I post advertisement in various Facebook groups, WhatsApp groups and create video ads on a YouTube channel. Customer either sends picture/snapshot/scan of their writings, or text writing in word document, or plain text over WhatsApp. I then transfer or convert the pictures, or text whichever format customer has sent into a computer file into a word document or simple text file. The content sent by customer always has issues (issue number 1) with some characters where I have to fix it by converting text from unicode to Krutidev font. I then transfer the write up into Adobe PageMaker, editing it to format properly into a book typeset/form. In Adobe PageMaker the pages are lined up and numbered in the order of reading from left to right. I then send the Adobe PageMaker format document to the customer for review, and proof-reading. I receive feedback from customer and makes the necessarily changes before fnalizing it in the Adobe PageMaker. I then print the pages for the book on my printer (see printer make and model). Once pages are printed I then send the printed pages to a book binder shop. After books are printed I ship them out to customers.

On the printer, each physical paper sheet carries two pages on the front and two on the back. The pages are to be folded when book binding is done. Each folded set has a 16-page signature, or 16-page section. It’s a printed sheet folded so the pages fall in reading order, ready to be gathered with the other signatures for binding. The final signature will have left over pages.

**Book settings**

- Expected total interior pages, excluding the cover = varies per book (usually under 200)
- Preferred pages per folded signature = 16 (4 sheets)
- Allowed sizes for a shorter final signature = 4, 8 or 12
- Press sheet size = US Letter
- Finished book page size = 5.5 × 8.5 inch (half of US Letter, no scaling or trimming)
- Page Left Border = 0.8 inch
- Page Right Border = 1 inch
- Page Top Border = 0.85 inch
- Page Bottom Border = 0.65 inch
- Binding direction = left-to-right
- Printing layout = two book pages side by side on the front and two on the back, with one center fold per sheet

**Printer Model**

HP LaserJet Pro 4004dw


**Prepare the print file**

The app does these steps for a book's interior PDF, whether it was made in the app or uploaded.

1. Verify the PDF’s actual page count and page dimensions. Tell me if the count differs from my input. Check whether two book pages fit side by side on the selected sheet at 100%. Ask before scaling or cropping if they don’t fit.

2. Use as many full signatures as possible. For the remaining pages, use the smallest permitted final signature that fits. Add any needed blank pages after the last original page. Report the signature plan, where the blanks go, and the total number of physical sheets.

3. Arrange each signature separately so its pages read in order after double-sided printing, nesting the sheets, and folding them. Output each sheet’s front immediately followed by its back. Preserve the original artwork and page numbering.

4. Combine the signatures into **one print PDF** in binding order. Add a PDF bookmark at the start of each signature and verify the page positions, sheet dimensions, duplex sequence, and blank pages.

5. Provide the combined PDF and the exact print settings, including paper size, orientation, scaling, and duplex flip edge. The PDF already has two book pages per side, so specify that the printer’s Booklet and Pages per Sheet settings should be off.


## Proposed outcome

I want to develop and application where I can manage by book publishing workflow from start to finish.

### Users

- **Me (publisher):** the only person who manages jobs, text, layout, money and printing.
- **Customers:** log in to read the page proof of their own book, leave comments and approve it. They do not edit text or upload work; they keep sending it over WhatsApp. A customer sees only their own books, and never costs or profit.

### MVP scope

In the order to be built:

1. **Tracking:** dashboard, publication details, customer page, text versions, money records.
2. **Text intake:** turn pictures and scans into editable Hindi text (a mix of handwritten and printed), using free tools only. I correct the result by hand. Also accept Word documents, plain text files and pasted WhatsApp text.
3. **Print file:** the imposition steps under "Prepare the print file".
4. **Customer review:** customer login, page proof, comments, approval.
5. **Page layout editor:** replaces Adobe PageMaker, with free placement of text boxes and images, automatic page numbering and PDF export.

Books are in Hindi. Any good Hindi font is acceptable, so text stays in Unicode and Krutidev is not required. A Unicode → Krutidev converter is included in step 2, for as long as PageMaker is still in use (until step 5 is done).

### Out of scope for the MVP

- Customers editing text or submitting new work in the app
- Paid OCR or AI services
- Cover design, unless it can be done in the layout editor at no extra effort
- Phone or tablet layouts, dark mode
- Automating advertising (Facebook, WhatsApp, YouTube)
- Online payment collection (payments are only recorded)

### Constraints

- Web app, hosted online, with free hosting. No paid services in the MVP.
- Volume is 1–3 books a month.
- No deadline.
- Handwritten Hindi recognition with free tools is expected to be poor. Typing or heavily correcting handwritten pages is accepted for the MVP.
- Printing is on an HP LaserJet Pro 4004dw; binding is done by an outside shop.

### What success looks like

- **Less time per book:** much less manual work from receiving text to printing.
- **Nothing gets lost:** every job, text version, customer request and review comment is in one place.
- **Fewer errors:** fewer text conversion, proofreading and page-order mistakes. A printed signature folds into the correct page order the first time.
- **Know the money:** I can see which customers are frequent and profitable.

### Open questions

- Are the left and right borders (0.8 and 1 inch) measured on each 5.5 × 8.5 book page, and do they mirror on facing pages (inner and outer), or stay fixed left and right?
- How long does a book take today? This gives a baseline for "less time".
- How will customers log in (email link, or a password I give them), given that many reach me on WhatsApp?

### Application User Interface 

**Dashboard**, the landing page where I can see list of all the publication work in chronological order. Dashboard shows key properties of each publication work - i.e. customer, date work started, current status etc. When clicking each publication work should take me to the Publication Details Page.

**Book Publication Details Page** 
 - At the top display key project details - start date, customer name, email, phone number etc, special request by customer.
 - Store original customer text
 - An area where text can be edited and saved
 - History of all edited version.
 - Store final version
 - Ability to select any version and make it the final version

**Customer Page**: This is a page where I manage all of my customer I deal with, all information about them. It should show me frequent an profitable customers.

**Job statuses**, in order: received, typing, layout, customer review, approved, printing, at binder, shipped.

For each book, record the price charged, the costs (printing, binding, shipping), advances and payments received, and the balance due. Profit is price minus costs.

**Customer review page**: the page proof of the customer's book, with comments and an approve button.

### Look and feel

The look follows Akshar Press's brand guidelines, which take priority over any general design guidance. The MVP is light mode, designed for a laptop or desktop screen.

## Constraints

- The technology in `docs/TECH_STACK.md`.
