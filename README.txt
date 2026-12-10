PDF kiosk reader
================

What is in this folder
  index.html   the app (student library, viewer, and teacher tools)
  files.json   the list of documents shown in the library
  pdfs/        where the locked .pdflock files go
  lib/         the PDF engine (pdf.js, Apache 2.0 licence)

Set up
  1. Upload this whole folder to a static web host that serves https
     (Firebase Hosting, GitHub Pages, or similar).
  2. Point the Chromebook kiosk at the address of index.html.

Add a document
  1. On your own computer, open the site with #teacher at the end of the
     address, for example https://your-site.example/#teacher
  2. Enter a title, choose the PDF, set a password, click "Lock and add".
     A .pdflock file downloads. Upload it into the pdfs folder on the host.
  3. Click "Download files.json" and upload it next to index.html,
     replacing the old one.

Never upload the original PDF to the host, only the .pdflock file.
