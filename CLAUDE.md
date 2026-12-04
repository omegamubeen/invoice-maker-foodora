# Rules for this repo

- **The generated invoice PDFs are fixed.** There are two layouts, chosen with the "PDF-Vorlage" switch (`S.pdfStyle`):
  - `"muster"` (default, `pdfMuster()`): the partner's template (Musterrechnung, 12/2026), added on the owner's request — "Rechnung", "Rechnung Nr.",
    "Ausstellungsdatum:", "Leistungszeitraum: … bis …", RECHNUNGSAUSSTELLER, RECHNUNGSEMPFÄNGER, "GISA:", Leistung/Menge/Einzelpreis/Betrag,
    "Rechnungsbetrag für Zustellleistungen und Zuschläge", the foodora-Trinkgeld lines, "Gesamtauszahlung laut Abrechnung",
    USt note "Umsatzsteuerhinweis für die Zustellleistungen:" (the sample's "laut Vorlage" removed on the owner's request). No bank details.
    The template's sample markers ("MUSTER, NICHT ZUR ZAHLUNG", "Musterrechnung", footer "Muster zur Abstimmung …") are deliberately left out.
  - `"old"` (`pdfOld()`): the previous layout, unchanged (RECHNUNG, EMPFÄNGER, LEISTUNGSBESCHREIBUNG, …, BANKVERBINDUNG, legal note).
  Never change, add, remove or reword any title or text either function writes. Only the user's own data goes into those slots.
- Import parsers (`parseInvoiceLines` → `parseInvoiceLinesTemplate` for the "muster" layout, its own code path for the "old" layout; `parseFoodoraLines`) rely on those exact PDF texts — if the PDF ever changes, they break.
- Users live in `users.js` (SHA-256 hashes); data is stored per user in the browser.
- Each user may only create invoices for himself: the sender name must contain his `ownName` from `users.js` (enforced on PDF creation, old-invoice import and Foodora autofill).
