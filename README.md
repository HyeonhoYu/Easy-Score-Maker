# Easy Score Maker

Make sheet music the easy way. Tap a piano to write notes, hear every note as you go, and download your score as a PDF or Word file.

Made for preservice teachers and young musicians, with Frog Baby as your guide.

**Live site:** https://hyeonhoyu.github.io/Easy-Score-Maker/

## Features

- Tap piano keys or use the computer keyboard (A to G) to add notes
- Note lengths labeled in beats, plus dots, rests, sharps, flats and naturals
- Tap any note on the sheet to select and change it
- Play your song with a moving highlight and a speed slider
- Treble or bass clef, 7 key signatures, and 4/4, 3/4, 2/4, 6/8 time
- Optional letter names and rainbow note colors for young readers
- Guided Frog Baby tutorial on the first visit
- Download as PDF or Word (.docx)
- Autosaves in the browser

## Tech

A single static page. Notation is drawn with [abcjs](https://www.abcjs.net/), PDF export uses [jsPDF](https://github.com/parallax/jsPDF), and Word export is built with [JSZip](https://stuk.github.io/jszip/). Sound is generated with the Web Audio API.

Sample songs are traditional and public domain.

Created by Hyeonho Henry Yu, Ph.D.
