PDFTOOLS PRO — STARTER WEBSITE

FILES
- index.html: complete responsive PDF tools website
- privacy.html: starter privacy policy
- terms.html: starter terms of use
- contact.html: contact page with an email placeholder

FEATURES
- JPG / PNG / WEBP to PDF
- Merge PDF files
- PDF to JPG (downloads a ZIP)
- Split PDF by page range
- Rotate PDF pages
- Basic image-based PDF compression

IMPORTANT LIMITATIONS
- PDF-to-JPG and compression render pages in the browser. Large files can use a lot of memory.
- “Compress PDF” rasterizes pages, so text is no longer selectable/searchable and quality may change.
- Password-protected PDFs, unusual PDFs and some image formats may fail.
- Word/Excel/PowerPoint to PDF are not included in this browser-only starter.
- Libraries are loaded from public CDNs, so an internet connection is required.
- Files are processed in the browser; do not describe this as a security guarantee.

PUBLISH FREE WITH GITHUB PAGES
1. Create/sign in to a GitHub account.
2. Create a new public repository named pdftools-pro (or any name).
3. Upload index.html, privacy.html, terms.html and contact.html to the repository root.
4. Open repository Settings > Pages.
5. Under Build and deployment, choose Deploy from a branch.
6. Select branch main and folder /(root), then Save.
7. Wait for GitHub Pages to publish. Your URL will look like https://YOUR-USERNAME.github.io/pdftools-pro/
8. Open the URL and test every tool on desktop and mobile.

BEFORE ADSENSE
1. Replace REPLACE-WITH-YOUR-EMAIL in contact.html with a real monitored email.
2. Review and customize privacy.html and terms.html to match your actual practices and applicable law.
3. Add useful original content and make sure every tool works reliably.
4. Apply to Google AdSense and add the exact AdSense code Google provides only after approval / when instructed in the AdSense account.
5. Do not click your own ads or encourage visitors to click ads. Ad approval and revenue are not guaranteed.
6. If Google provides an ads.txt entry, create a plain text file named ads.txt in the site root and paste the exact line Google supplies.

ADS PLACEHOLDERS
The two “Advertisement space” boxes in index.html are placeholders, not live ads. After AdSense approval, replace each placeholder div with the ad unit code generated in your AdSense account. Do not invent publisher IDs or ad code.

TECHNICAL
The site uses pdf-lib, PDF.js and JSZip from cdnjs CDNs. Check the libraries' current terms and versions before production use.
