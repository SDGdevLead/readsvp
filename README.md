# ReadSVP

A speed-reading PWA built with Next.js. Displays text one word at a time using the RSVP (Rapid Serial Visual Presentation) technique, with each word aligned at its Optimal Recognition Point (ORP) for comfortable reading at high speeds.

## Features

- Load plain text, EPUB, or PDF files
- Chapter selection for multi-chapter books
- Adjustable reading speed (WPM)
- Play/pause and seek controls
- Keyboard shortcuts for hands-free control
- Installable as a PWA

## Getting Started

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Stack

- Next.js 16 (App Router)
- React 19
- PDF.js for PDF parsing
- JSZip for EPUB parsing
- CSS Modules
