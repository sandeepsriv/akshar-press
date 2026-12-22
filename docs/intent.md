# Intent: the Akshar Press MVP

## Problem

I have a literary book publishing business for which I post advertisement in various Facebook groups, WhatsApp groups and create video ads on a YouTube channel. Customer either sends picture/snapshot/scan of their writings, or text writing in word document, or plain text over WhatsApp. I then transfer or convert the pictures, or text whichever format customer has sent into a computer file into a word document or simple text file. The content sent by customer always has issues (issue number 1) with some characters where I have to fix it by converting text from unicode to Krutidev font. I then transfer the write up into Adobe PageMaker, editing it to format properly into a book typeset/form. In Adobe PageMaker the pages are lined up and numbered in the order of reading from left to right. I then send the Adobe PageMaker format document to the customer for review, and proof-reading. I receive feedback from customer and makes the necessarily changes before fnalizing it in the Adobe PageMaker. I then print the pages for the book on my printer (see printer make and model). Once pages are printed I then send the printed pages to a book binder shop. After books are printed I ship them out to customers.

On the printer, each physical paper sheet carries two pages on the front and two on the back. The pages are to be folded when book binding is done. Each folded set has a 16-page signature, or 16-page section. It’s a printed sheet folded so the pages fall in reading order, ready to be gathered with the other signatures for binding. The final signature will have left over pages.

**Book settings**

- Expected total interior pages, excluding the cover = [TOTAL_PAGES]
- Preferred pages per folded signature = [PAGES_PER_SIGNATURE]
- Allowed sizes for a shorter final signature = [4, 8, 12, or “use the full signature size”]
- Press sheet size = US Letter
- Page Left Border = 0.8 inch
- Page Right Border = 1 inch
- Page Top Border = 0.85 inch
- Page Bottom Border = 0.65 inch
- Binding direction = [left-to-right or right-to-left]
- Printing layout = two book pages side by side on the front and two on the back, with one center fold per sheet

**Printer Model**

HP LaserJet Pro 4004dw


**Prepare the print file**

1. Verify the attached PDF’s actual page count and page dimensions. Tell me if the count differs from my input. Check whether two book pages fit side by side on the selected sheet at 100%. Ask before scaling or cropping if they don’t fit.

2. Use as many full signatures as possible. For the remaining pages, use the smallest permitted final signature that fits. Add any needed blank pages after the last original page. Report the signature plan, where the blanks go, and the total number of physical sheets.

3. Arrange each signature separately so its pages read in order after double-sided printing, nesting the sheets, and folding them. Output each sheet’s front immediately followed by its back. Preserve the original artwork and page numbering.

4. Combine the signatures into **one print PDF** in binding order. Add a PDF bookmark at the start of each signature and verify the page positions, sheet dimensions, duplex sequence, and blank pages.

5. Provide the combined PDF and the exact print settings, including paper size, orientation, scaling, and duplex flip edge. The PDF already has two book pages per side, so specify that the printer’s Booklet and Pages per Sheet settings should be off.


## Proposed outcome

I want to develop and application where I can manage by book publishing workflow from start to finish.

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

### Look and feel

The MVP is light mode, designed for a laptop or desktop screen.
