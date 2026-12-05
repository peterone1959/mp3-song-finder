MP3 SONG FINDER

Files:
- index.html: website
- songs.json: catalogue exported from your Excel workbook

To test on Windows:
1. Keep both files in the same folder.
2. Double-click index.html. If the browser blocks loading songs.json, run a local web server instead (instructions below).

Local test using Python (if installed):
1. Open Command Prompt in this folder.
2. Run: python -m http.server 8000
3. Open: http://localhost:8000

To publish with GitHub Pages:
1. Create a NEW GitHub repository for this app (keep it separate from Karaoke Song Finder).
2. Upload index.html and songs.json to the repository root.
3. In Settings > Pages, choose Deploy from a branch, select main and /(root), then Save.
4. GitHub will provide the public website address.

Note: The workbook has 7,596 non-empty data rows. The exported catalogue preserves the two spreadsheet columns as text, including values Excel may have auto-formatted. No attempt has been made to guess or repair unusual entries.
