# গানের বই (Gaan Boi)

A Bangla songbook builder. Add lyrics with কথা, সুর, কণ্ঠ and a YouTube link, pick a chapter, and the app files each song alphabetically.

- Three indexes: by chapter, by lyricist, and A–Z
- PDF export (A4): cover, chapter index, each chapter starting on a new page, two songs per page with a QR code for each YouTube link, then the lyricist index and A–Z index at the back — all indexes with page numbers
- Backup and restore as JSON

Single file: `index.html`. Inside Claude it saves to the artifact's database; opened anywhere else it saves in the browser (localStorage) (back up regularly).
