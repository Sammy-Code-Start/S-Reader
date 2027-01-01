# S Reader

A lightweight reader for PDF, EPUB, Word (.docx), Excel/CSV and text files. Runs in the browser, works offline after the first load, and keeps everything on your device.

## Put it on your tablet
1. Create a GitHub repo and upload everything in this folder (keep the `.github` folder).
2. Repo Settings, Pages, Source: **GitHub Actions**. Push to `main` and wait for the green check.
3. Open `https://<your-name>.github.io/<repo>/` in Chrome on the tablet, then menu, **Install app**.
4. Open the app once online so the reading engines (PDF, EPUB, Word, Excel) are cached; after that it works offline.

## Features
Library with covers, collections, search, sort and progress; PDF with pen, highlighter, eraser and zoom; reflowable EPUB/Word/text with theme, font, size, spacing and painted highlights; Excel sheets; bookmarks; notes with Markdown export; voice notes; YouTube ambience; in-book search; contents; page-turn sound and vibration; backup and restore of marks; and a converter and merger (PDF, Word, EPUB, text, HTML, Excel, CSV, page images).

## Google Drive import (optional)
Easiest: tap **Add files** and pick from Google Drive in the Android file picker. For an in-app Drive browser: in Google Cloud Console create a project, enable the Google Drive API, create an OAuth client ID (Web application), add your GitHub Pages address under Authorized JavaScript origins, add your Google account as a test user, then paste the client ID in the app under Books, More, Import from Google Drive. The app only requests read-only access.

## NotebookLM (optional)
Each book has a sparkle icon (and the Page panel has one while reading) that sends the book to a new notebook through Google's Gemini Notebook API (public preview, personal Google accounts only). Setup: enable the Gemini Notebook API in your Google Cloud project, add the scope `https://www.googleapis.com/auth/notebook` on the Data access page, use the same Web-application OAuth client ID as for Drive import (your GitHub Pages address as an authorized origin, you as a test user), and open notebook.google.com once with that account. Ask questions inside NotebookLM: the API cannot return answers to apps yet.

## Selected text to PDF
Install the app, then on Android select text on any web page or in any app, tap Share (in the selection toolbar's overflow menu or the browser's share sheet) and choose S Reader. Edit the title and text if you like, then tap Add PDF to library or Download PDF. Files shared to S Reader (PDF, EPUB, Word, Excel, text) are imported straight into the library. Inside the reader, select text and use the PDF icon in the Page panel. Books, More, Create a PDF from text lets you paste text yourself. Non-Latin scripts such as Hindi are drawn as image pages so they display correctly.
