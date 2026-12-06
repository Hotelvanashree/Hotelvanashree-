# Test report – what was ACTUALLY run vs. only reviewed

Environment: headless Chromium (Playwright) on desktop, site served from a `/Hotelvanashree-/` sub-path on localhost,
phone-sized viewport (390px). 45 automated checks, all passed in the final run. Legacy-format records (including broken ones:
missing arrays, null fields, text totals, impossible dates, bad status) were written into IndexedDB `vanashreeDB` v1 with the
ORIGINAL schema code before the new app was loaded.

## Actually tested (run, result observed)
- Page opens with no JS errors; 3 big home buttons + "इतर पर्याय" present.
- Legacy records list/open/detail without NaN/undefined/Invalid; edit + save of an old order; edit form for a broken record.
- Loading and browsing the app did not modify untouched legacy DB records (byte-for-byte JSON compare); DB version 1, stores orders/menu/meta unchanged.
- New order: mobile "+91 98765-43211" normalised; 2 items; total 820, advance 200, balance 620; HTML in name shown as text (not executed).
- Search by mobile and by name; delete asks confirmation and cancel keeps the record.
- Today's report: counts/totals match independent calculation.
- PDF download A4 (1 page, 210x297mm) and 58mm (1 page, 58x138mm); rasterised and checked for visible content and clipping (two real bugs found and fixed this way).
- Print CSS (browser print-to-PDF): A4 = 1 page; 58mm = 1 page of exactly 58mm width.
- WhatsApp: number pre-filled, invalid number rejected, share called with a real PDF File (navigator.share MOCKED, see below); fallback downloads PDF + opens wa.me/91<number> with manual-attach instructions.
- Backup export; 3 invalid backups (broken JSON, wrong app, unsafe id) rejected with data unchanged; valid restore worked and auto-downloaded a safety backup.
- Service worker activates; core files cached; app reloads OFFLINE; a new order and PDF were created OFFLINE.

## NOT tested (code reviewed only) – please check on the real phone
- Real native share sheet and real WhatsApp (the browser API was mocked; Chrome Android and Safari iOS support file sharing, many desktop browsers do not).
- Any physical printer, including 58mm thermal printers. Browser print is used; I cannot promise every printer/driver honours the 58mm page size. If Marathi prints wrongly, use "PDF डाउनलोड करा" and print the PDF from the printer's own app, or use A4.
- Marathi glyph rendering on real phones (the test machine lacked a Devanagari font, so conjuncts looked slightly off there; phone system fonts should be fine, but verify one bill).
- PWA "Add to Home screen" prompt/installation on a real device, and the "अपडेट करा" bar (update flow is coded, not exercised).
- Safari/iOS behaviour in general.

## Known limits
- PDFs are image-based (so Marathi renders identically everywhere); text in the PDF cannot be selected/copied.
- Advance amount for NEW orders stays the existing fixed ₹200 (cash/UPI options kept). Any other amount can be recorded afterwards under "पैसे मिळाले – नोंदवा".
- The original file contained no hotel address/phone, so none is invented. Add them under बॅकअप / सेटिंग → हॉटेलची माहिती and they appear on the bill.
- "आजचा हिशोब" is by the order's date (as in your original dashboard), plus a separate line for money recorded today.
