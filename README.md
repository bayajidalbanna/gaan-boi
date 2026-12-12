# গানের বই (Gaan Boi)

A Bangla songbook builder. Add lyrics with কথা, সুর, কণ্ঠ and a YouTube link, pick a chapter, and the app files each song alphabetically.

- Three indexes: by chapter, by lyricist, and A–Z
- PDF export (A4): cover, three indexes with page numbers, a page for each chapter, one song per page, QR code for each YouTube link
- Backup and restore as JSON

Single file: `index.html`. Inside Claude it saves to the artifact's database; opened anywhere else it saves in the browser (localStorage), and PDF download needs the Claude artifact's downloads feature.
